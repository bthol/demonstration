<script setup lang="ts">
// const root = `http://localhost:${import.meta.env.VITE_PORT}`; // development
const root = "https://demonstration-f118509618ea.herokuapp.com/"; // production

import { ref, watch } from 'vue'
import ProjectLinks from './ProjectLinks.vue'
const props = defineProps({
  showMenu: {
    type: Boolean,
    required: false
  },
})
const emit = defineEmits<{
  (e: 'menuSelected', toggled: boolean): void
}>()
// search logic
const searchTerm = ref<string>('');
const showSearch = ref<boolean>(false);
const showSearchResults = ref<boolean>(false);
const searchFieldRef = ref<HTMLInputElement | null>(null);
const searchResultsKey = ref<number>(0);
function toggleSearch() {
  showSearch.value = !showSearch.value;
  showSearchResults.value = false;
  searchTerm.value = '';
};
function handleSearch() {
  // if hidden, reveal
  if (!showSearchResults.value) {
    showSearchResults.value = !showSearchResults.value;
  }
  // force rerender with new search term
  searchResultsKey.value += 1;
};
watch(searchFieldRef, (el) => {
  if (el) {
    el.focus()
  }
})
</script>

<template>
  <header>
    <div class="hamburger-layout">
      <div class="hamburger-container" :class="{ 'open': showMenu }" @click="emit('menuSelected', true)">
        <div></div>
        <div></div>
        <div></div>
      </div>
    </div>

    <div class="website-logo-layout">
      <a :href="root" rel="noopener noreferrer" class="logo-style">
        <img src="../assets/images/Demo.jpg" alt="website-logo"/>
      </a>
    </div>

    <div class="search-layout">
      <div class="search-icon" :class="{ 'searching': showSearch}" @click="toggleSearch"></div>
    </div>

    <div v-if="showSearch" id="search-list">
      <div class="searchbar">
        <input ref="searchFieldRef" v-model.trim.lazy="searchTerm" type="text" placeholder="project name" selected>
        <button type="button" @click="handleSearch">search</button>
      </div>
      <ProjectLinks v-if="showSearchResults" :key="searchResultsKey" :searchTerm="searchTerm" :searching="true" />
    </div>

  </header>
  <div class="header-flare"></div>
</template>

<style scoped>
.website-logo-layout {
  display: flex;
  justify-content: center;
  align-items: center;
}
.logo-style {
  width: 75px;
  margin: 8px;
}
header {
  display: grid;
  grid-template-columns: 1fr 7fr 1fr;
  color: var(--font-color-1);
  background-color: var(--detail-color-1);
}
.header-flare {
  height: 10px;
  background: var(--detail-color-2);
}
.hamburger-layout {
  justify-self: start;
  display: flex;
  justify-content: center;
  align-items: center;
}
.hamburger-container {
  --hamburger-scale: 5;
  margin: 10px;
  cursor: pointer;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}
.hamburger-container > div {
  display: relative;
  transition: transform 100ms ease-out;
  width: calc(5px * var(--hamburger-scale) * 1.4142135623730950488016887242097);
  height: calc(1px * var(--hamburger-scale));
  margin: calc(.5px * var(--hamburger-scale)) 0px;
  background-color: var(--detail-color-2);
}
.open {
  transform: rotate(-90deg);
}
.open.hamburger-container {
  width: calc(5px * var(--hamburger-scale) * 1.4142135623730950488016887242097);
  height: calc(5px * var(--hamburger-scale) * 1.4142135623730950488016887242097);
}
.open.hamburger-container > div:not(:first-child):not(:last-child) {
  opacity: 0;
}
.open.hamburger-container > div:first-child {
  transform: rotate(45deg);
  margin: 0px;
  position: relative;
  top: calc(5px * var(--hamburger-scale) * 1.4142135623730950488016887242097 / 4.5);
  border-radius: 3px;
}
.open.hamburger-container > div:last-child {
  transform: rotate(-45deg);
  margin: 0px;
  position: relative;
  top: calc(5px * var(--hamburger-scale) * 1.4142135623730950488016887242097 / 4.5 * -1);
  border-radius: 3px;
}
.search-layout {
  display: flex;
  justify-content: center;
  align-items: center;
}
.search-icon {
  --search-scale: 2.25;
  display: inline-block;
  position: relative;
  width: calc(16px * var(--search-scale));
  height: calc(16px * var(--search-scale));
  border: calc(2px * var(--search-scale)) solid var(--detail-color-2);
  border-radius: 50%;
  box-sizing: border-box;
  margin-right: 15px;
  cursor: pointer;
}
.search-icon::after {
  content: "";
  position: absolute;
  width: calc(4px * var(--search-scale));
  height: calc(9px * var(--search-scale));
  background-color: var(--detail-color-2);
  bottom: calc(-6px * var(--search-scale));
  right: calc(-4px * var(--search-scale));
  transform: rotate(-45deg);
  border-radius: 1px;
}
.searching {
  animation: inspector 400ms linear alternate 2;
  /* animation: inspector 400ms linear forwards 1; */
  position: relative;
}
@keyframes inspector {
  0% {
    transform: rotate(0deg);
    top: 0px;
    left: 0px;
  }
  30% {
    transform: rotate(-5deg);
    top: -12px;
    left: -12px;
  }
  60% {
    transform: rotate(-15deg);
    top: 12px;
    left: -12px;
  }
  100% {
    transform: rotate(0deg);
    top: 0px;
    left: 0px;
  }
}
/* @keyframes inspector {
  0% {
    transform: rotate(0deg);
    top: 0px;
  }
  25% {
    transform: rotate(-40deg);
    top: 10px;
  }
  50% {
    transform: rotate(30deg);
    top: -10px;
  }
  75% {
    transform: rotate(-40deg);
    top: 0px;
  }
  100% {
    transform: rotate(0deg);
    top: 0px;
  }
} */
#search-list {
  background-color: var(--solid-color-2);
  grid-column: 1/ span 3;
  
}
.searchbar {
  display: grid;
  grid-template-columns: 8fr 1fr;
  box-sizing: border-box;
  margin-bottom: .1rem;
}
.searchbar > input {
  padding-left: 1rem;
  border-top: 5px solid var(--detail-color-2);
  border-bottom: 5px solid var(--detail-color-2);
}
.searchbar > button {
  background-color: var(--solid-color-3);
  border-top: 5px solid var(--detail-color-2);
  border-bottom: 5px solid var(--detail-color-2);
  border-left: 5px solid var(--detail-color-2);
  cursor: pointer;
}
</style>