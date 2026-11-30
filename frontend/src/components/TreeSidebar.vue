<template>
  <!--
    The sidebar as a page tree, in place of the page's navigation menu while the theme says
    `sidebarMode: tree`. A list of its own rather than `TreeNav`: that one is a folder PICKER -- a
    click selects, rows are not links, and a page and the folder at its path are two nodes there -- and
    a reader's tree wants the opposite on all three counts.
  -->
  <w-scroll-area class="tree-sidebar text-white" :thumb-style="thumbStyle" :bar-style="barStyle">
    <nav ref="body" class="tree-sidebar-body" :aria-label="t('admin.theme.sidebarModeTree')">
      <div v-if="!rootLevel && state.loading['']" class="tree-sidebar-loading">
        <w-spinner size="16px" />
      </div>
      <tree-sidebar-level v-else-if="rootLevel" path="" :depth="0" />
    </nav>
  </w-scroll-area>
</template>

<script setup>
import { computed, nextTick, onBeforeUnmount, onMounted, provide, reactive, ref, watch } from 'vue'
import { useI18n } from 'vue-i18n'

import { debounce } from 'es-toolkit/function'

import { notify } from '@/composables/notify'

import { usePageStore } from '@/stores/page'
import { useSiteStore } from '@/stores/site'

import TreeSidebarLevel from './TreeSidebarLevel.vue'

// STORES

const pageStore = usePageStore()
const siteStore = useSiteStore()

// I18N

const { t } = useI18n()

// REFS

const body = ref(null)

// DATA

// -> The same scrollbar as `NavSidebar`, so switching the mode does not change the sidebar's chrome
const thumbStyle = {
  right: '2px',
  borderRadius: '5px',
  backgroundColor: '#FFF',
  width: '5px',
  opacity: 0.5
}
const barStyle = {
  backgroundColor: '#000',
  width: '9px',
  opacity: 0.1
}

const state = reactive({
  /** The locale the tree is listed in; a level is one locale's, so a change of locale starts over. */
  locale: '',
  /** Levels fetched so far, by folder path ('' is the site root), as `{ items, truncated }`. */
  levels: {},
  /** Folders the reader (or the way to the current page) has opened, by path. */
  open: {},
  /** Folders whose listing is on its way, by path -- what draws the spinner in place of the chevron. */
  loading: {}
})

/*
  -> Bumped whenever the tree starts over (another locale), so that a listing asked for the old one
     cannot land in the new tree. Per path, the latest request is the one that counts: a refresh after
     a write must not be overwritten by a reply to a request sent before it.
*/
let generation = 0
const latestRequest = {}
const pending = {}

// COMPUTED

const rootLevel = computed(() => state.levels[''])

/** The page being read, as a tree path. The home page is served at the root but lives at `home`. */
const currentPath = computed(() => pageStore.path || 'home')

// METHODS

/**
 * Lists one folder through `tree/browse`, the reader's view of the tree: pages they may open and
 * folders holding some, a page and the folder at its path merged into one entry. Nothing is filtered
 * here -- the server already left out what this reader may not see.
 *
 * `quiet` for the levels fetched on the reader's behalf (the way down to the current page, a refresh),
 * where a folder that is not there is an answer rather than an error worth a notification. `force`
 * asks again for a level already held.
 */
function load(path, { quiet = false, force = false } = {}) {
  if (!force && state.levels[path]) {
    return Promise.resolve()
  }
  if (!force && pending[path]) {
    return pending[path]
  }
  const gen = generation
  const request = (latestRequest[path] = (latestRequest[path] ?? 0) + 1)
  const isLatest = () => gen === generation && request === latestRequest[path]
  state.loading[path] = true
  const promise = (async () => {
    try {
      const data = await API_CLIENT.get(`sites/${siteStore.id}/tree/browse`, {
        searchParams: { path, locale: state.locale }
      }).json()
      if (isLatest()) {
        state.levels[path] = { items: data.items ?? [], truncated: Boolean(data.truncated) }
      }
    } catch (err) {
      if (!isLatest()) {
        return
      }
      // -> Gone (moved, deleted, no longer readable): closed, so the row does not hang open on nothing
      delete state.levels[path]
      if (path) {
        state.open[path] = false
      }
      if (!quiet) {
        notify({ type: 'negative', message: t('common.browse.loadFailed'), caption: err.message })
      }
    } finally {
      if (isLatest()) {
        delete state.loading[path]
        delete pending[path]
      }
    }
  })()
  pending[path] = promise
  return promise
}

/** The entry at a path, if the level holding it has been listed. */
function findItem(path) {
  const parent = path.split('/').slice(0, -1).join('/')
  return state.levels[parent]?.items.find((item) => item.path === path) ?? null
}

/**
 * Opens the way down to the page being read. Only ever opens: what the reader opened elsewhere stays
 * as it was, so following a link does not fold the rest of the tree away.
 */
async function reveal() {
  const gen = generation
  const path = currentPath.value
  const segments = path.split('/')
  const ancestors = ['']
  for (let i = 1; i < segments.length; i++) {
    ancestors.push(segments.slice(0, i).join('/'))
  }
  for (const ancestor of ancestors) {
    state.open[ancestor] = true
  }
  await Promise.all(ancestors.map((ancestor) => load(ancestor, { quiet: ancestor !== '' })))
  if (gen !== generation) {
    return
  }
  // -> Into view when the way down ran past the bottom of the sidebar; `nearest` leaves it alone when
  //    the reader just clicked it and it is on screen already
  await nextTick()
  body.value?.querySelector('.is-current')?.scrollIntoView({ block: 'nearest' })
  // -> A page that is a folder too (a section page like `docs`) opens onto its own children, as
  //    Confluence does -- once: a reader who folded it again is not overruled on the next visit
  if (findItem(path)?.isFolder && !(path in state.open)) {
    state.open[path] = true
    load(path, { quiet: true })
  }
}

function reset(locale) {
  generation++
  state.locale = locale
  state.levels = {}
  state.open = {}
  state.loading = {}
  for (const key of Object.keys(pending)) {
    delete pending[key]
  }
}

function toggle(item) {
  if (!item.isFolder) {
    return
  }
  const opening = !state.open[item.path]
  state.open[item.path] = opening
  if (opening) {
    load(item.path)
  }
}

/** Where a page entry leads: its path at the address of the locale the tree is listed in. */
function hrefFor(item) {
  const prefix = siteStore.localeUrlPrefix(state.locale)
  return item.path === 'home' ? prefix || '/' : `${prefix}/${item.path}`
}

provide('treeSidebar', { state, currentPath, toggle, hrefFor })

// WATCHERS

watch(
  () => [pageStore.path, pageStore.locale],
  ([, locale]) => {
    if (locale !== state.locale) {
      reset(locale)
    }
    reveal()
  },
  { immediate: true }
)

/*
  A write this browser made to pages or the tree (`contentChanged`, see `boot/api.js`) -- the same
  signal `NavSidebar` refreshes its menu on. Every level held is asked for again, so a page created,
  moved or deleted shows up where it now is; debounced, because one action is often several writes.
*/
const onContentChanged = debounce(async () => {
  await Promise.all(
    Object.keys(state.levels).map((path) => load(path, { quiet: true, force: true }))
  )
  reveal()
}, 300)

onMounted(() => {
  EVENT_BUS.on('contentChanged', onContentChanged)
})

onBeforeUnmount(() => {
  EVENT_BUS.off('contentChanged', onContentChanged)
  onContentChanged.cancel()
})
</script>

<style lang="scss">
/*
  base styles only, in the sidebar's own colours -- everything is drawn off `currentColor`, so
  a site that recolours the sidebar (the drawer's `bg-sidebar`, the text colour) recolours the tree
  with it. The class names are meant to be overridden from the site's CSS.
*/
.tree-sidebar {
  border-top: 1px solid rgba(255, 255, 255, 0.15);
  // -> Fills what the drawer's column has left, like `.sidebar-nav`; `min-height: 0` lets it scroll
  flex: 1 1 0;
  min-height: 0;

  .sidebar-actions + & {
    border-top: none;
  }
}

.tree-sidebar-body {
  padding: 8px 0 16px;
}

.tree-sidebar-loading {
  display: flex;
  justify-content: center;
  padding: 16px 0;
}

.tree-sidebar-level {
  list-style: none;
  margin: 0;
  padding: 0;
}

.tree-sidebar-node {
  display: flex;
  align-items: center;
  min-height: 30px;
  padding-inline-end: 8px;
  font-size: 0.875rem;
  line-height: 1.25rem;
  border-radius: 4px;
  margin: 0 4px;

  &:hover {
    background-color: color-mix(in srgb, currentColor 8%, transparent);
  }

  &.is-current {
    background-color: color-mix(in srgb, currentColor 16%, transparent);
    font-weight: 600;
  }
}

// -> The chevron's square, or the same width of nothing for a page, so that every title in a level
//    starts at the same place
.tree-sidebar-toggle,
.tree-sidebar-toggle-spacer {
  flex: 0 0 22px;
  width: 22px;
  height: 22px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

.tree-sidebar-toggle {
  border: 0;
  padding: 0;
  background: none;
  color: inherit;
  cursor: pointer;
  border-radius: 4px;
  opacity: 0.7;

  &:hover {
    opacity: 1;
    background-color: color-mix(in srgb, currentColor 12%, transparent);
  }

  .w-icon {
    transition: transform 0.15s;
  }

  // -> Points the way the line runs while closed, down once open
  [dir='rtl'] & .w-icon {
    transform: scaleX(-1);
  }

  .is-open > & .w-icon {
    transform: rotate(90deg);
  }
}

.tree-sidebar-label {
  flex: 1 1 auto;
  min-width: 0;
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 4px 0;
  border: 0;
  background: none;
  color: inherit;
  font: inherit;
  text-align: start;
  text-decoration: none;
  cursor: pointer;
}

.tree-sidebar-icon {
  flex: 0 0 auto;
  opacity: 0.8;
}

.tree-sidebar-text {
  min-width: 0;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.tree-sidebar-truncated {
  font-size: 0.75rem;
  opacity: 0.6;
  padding: 4px 8px;
}
</style>
