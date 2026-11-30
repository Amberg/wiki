<template>
  <!-- One folder's entries in `TreeSidebar`, and the open folders below them, recursively -->
  <ul
    class="tree-sidebar-level"
    :class="{ 'tree-sidebar-children': props.depth > 0 }"
    :role="props.depth > 0 ? `group` : `tree`">
    <li
      v-for="item of level.items"
      :key="item.path"
      role="treeitem"
      :aria-expanded="item.isFolder ? isOpen(item) : undefined">
      <!--
        Two ways in on one row for a page that is a folder too: the title opens the page and the chevron,
        a control of its own, folds the folder. Siblings rather than a button inside the link, which is
        not something a browser or a screen reader can be trusted with -- as `NavSidebar`'s split row.
      -->
      <div
        class="tree-sidebar-node"
        :class="{
          'is-folder': item.isFolder,
          'is-page': item.isPage,
          'is-open': isOpen(item),
          'is-current': isCurrent(item)
        }"
        :style="{ paddingInlineStart: `${props.depth * INDENT}px` }">
        <button
          v-if="item.isFolder"
          type="button"
          class="tree-sidebar-toggle"
          :aria-expanded="isOpen(item)"
          :aria-label="t('common.browse.openFolder', { title: item.title })"
          @click="tree.toggle(item)">
          <w-spinner v-if="tree.state.loading[item.path]" size="12px" />
          <w-icon v-else name="mdi:chevron-right" size="16px" />
        </button>
        <span v-else class="tree-sidebar-toggle-spacer" />
        <!-- -> A real link, so Ctrl-click and middle-click open a tab as on any other link -->
        <router-link
          v-if="item.isPage"
          class="tree-sidebar-label"
          :to="tree.hrefFor(item)"
          :title="item.title"
          :aria-current="isCurrent(item) ? `page` : undefined">
          <w-icon class="tree-sidebar-icon" :name="iconFor(item)" size="16px" />
          <span class="tree-sidebar-text">{{ item.title }}</span>
        </router-link>
        <!-- -> A folder with no page of its own has nothing to open but itself -->
        <button
          v-else
          type="button"
          class="tree-sidebar-label"
          :title="item.title"
          @click="tree.toggle(item)">
          <w-icon class="tree-sidebar-icon" :name="iconFor(item)" size="16px" />
          <span class="tree-sidebar-text">{{ item.title }}</span>
        </button>
      </div>
      <tree-sidebar-level
        v-if="item.isFolder && isOpen(item) && tree.state.levels[item.path]"
        :path="item.path"
        :depth="props.depth + 1" />
    </li>
    <li v-if="level.truncated" class="tree-sidebar-truncated">
      {{ t('common.browse.truncated') }}
    </li>
  </ul>
</template>

<script setup>
import { computed, inject } from 'vue'
import { useI18n } from 'vue-i18n'

// PROPS

const props = defineProps({
  /** The folder this level lists, '' for the site root. */
  path: {
    type: String,
    required: true
  },
  depth: {
    type: Number,
    default: 0
  }
})

// I18N

const { t } = useI18n()

// DATA

/** Pixels per level, on top of the chevron's own square that every row starts with. */
const INDENT = 15

const tree = inject('treeSidebar')

// COMPUTED

const level = computed(() => tree.state.levels[props.path] ?? { items: [], truncated: false })

// METHODS

function isOpen(item) {
  return Boolean(item.isFolder && tree.state.open[item.path])
}

function isCurrent(item) {
  return item.isPage && item.path === tree.currentPath.value
}

/** A folder looks like one, open or closed, even with a page at its path; a page shows its own. */
function iconFor(item) {
  if (item.isFolder) {
    return isOpen(item) ? 'mdi:folder-open-outline' : 'mdi:folder-outline'
  }
  return item.icon || 'mdi:file-document-outline'
}
</script>
