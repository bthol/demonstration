<script setup lang="ts">
import { ref, reactive, onMounted } from 'vue'
import Header from '../../components/Header.vue'
import Footer from '../../components/Footer.vue'
import PageTitle from '../../components/PageTitle.vue'
import ContentSection from '../../components/ContentSection.vue'
import SectionOutline from '../../components/SectionOutline.vue'
import SectionLinks from '../../components/SectionLinks.vue'
import ProjectLinks from '../../components/ProjectLinks.vue'
import Image from '../../components/Image.vue'

// store page title in ref
const titleRef = ref('Demonstration');
const fileName = ref('Demo.jpg');

// declare new set
let sectionList: Set<string> | Array<string> = new Set();
let contentList: Set<string> | Array<string> = new Set();
// populate set with subtitles
sectionList.add('Purpose');
contentList.add('The purpose of Demonstration is in the name: to demonstrate. It demonstrates project details in a singular extensible website platform serving to keep record of offline projects and as documentation for projects online and off.');

// sectionList.add('');
// contentList.add('');

// convert to array and wrap in reactive
sectionList = reactive(Array.from(sectionList));
contentList = reactive(Array.from(contentList));

// dom refs
const mainContent = ref<HTMLElement | null>(null);
// const asideLeft = ref<HTMLElement | null>(null);
// const asideRight = ref<HTMLElement | null>(null);
onMounted(() => {
  if (mainContent.value) {
    // focus on content
    mainContent.value.focus();
  }
});

// mobile environment test
const navMaxWidth: number = 1000; // pixels
const navBreakPoint = ref<boolean>(window.innerWidth < navMaxWidth);
window.addEventListener('resize', () => {
  if (navBreakPoint.value) {
    if (window.innerWidth < navMaxWidth) {
      navBreakPoint.value = true;
    }
  } else {
    if (window.innerWidth > navMaxWidth) {
      navBreakPoint.value = false;
    }
  }
});

// handle menu events
const showMenu = ref<boolean>(false);
function handleMenu() {
  showMenu.value = !showMenu.value;
}
</script>

<template>
  
  <Header @menuSelected="handleMenu" :showMenu="showMenu" />

  <div class="content-layout">

    <aside v-if="showMenu" ref="asideLeft" class="aside-left text-l" :class="{'slide-open': showMenu}">
      <div class="aside-label font-bold">Projects</div>
      <ProjectLinks />
    </aside>
    
    <main ref="mainContent" class="focus:outline-none">

      <PageTitle :title="titleRef" />
      
      <Image :fileName="fileName" imgAlt="page-image" imgWidth="50vmin"/>
      
      <br>

      <section v-if="navBreakPoint && sectionList.length > 2">
        <div class="sub-title-layout text-xl font-bold">
          <h3>Outline</h3>
        </div>
        <SectionOutline :sectionList="sectionList" />
      </section>

      <ContentSection v-for="(section, index) in sectionList"
        :key="section"
        :subtitle="sectionList[index]"
        :text="contentList[index]"
      />

    </main>
    
    <aside v-if="!navBreakPoint && sectionList.length > 2" ref="asideRight" class="text-l">
      <div class="aside-label font-bold">Navigation</div>
      <SectionLinks :sectionList="sectionList" />
    </aside>

  </div>

  <Footer />

</template>

<style scoped>
</style>