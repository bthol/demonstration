<script setup lang="ts">
import { ref, reactive, onMounted } from 'vue'
import Header from '../../components/Header.vue'
import Footer from '../../components/Footer.vue'
import PageTitle from '../../components/PageTitle.vue'
import ContentSection from '../../components/ContentSection.vue'
import SectionOutline from '../../components/SectionOutline.vue'
import SectionLinks from '../../components/SectionLinks.vue'
import ProjectLinks from '../../components/ProjectLinks.vue'
import Table from '../../components/Table.vue'
import Image from '../../components/Image.vue'

// store refs
const titleRef = ref('ConductR');
const fileName = ref('ConductR.png');

// specifications tabular data
const downloadLink: URL = new URL('https://github.com/bthol/Conductr/releases');
const duplicateLink: URL = new URL('https://github.com/bthol/Conductr/releases'); // security check resource
const tabular: Array<Array<any>> = [
  ['Type', 'Synth'],
  ['OS', 'Windowws 11'],
  ['RAM', '250 MB'],
  ['Sample Rate', '44.1 KHz'],
];

// declare new sets for section titles and content
let sectionList: Set<string> | Array<string> = new Set();
let contentList: Set<string> | Array<string> = new Set();
// populate set with subtitles

sectionList.add('About');
contentList.add("ConductR is a standalone desktop application for audio software synthesis running on Windows 11 operating system. It is designed around the role of a conductor in an orchestra and the uses of electrically conductive material, conceptually styled in the range between classical and electronic musical theory while offering an optional inlet into the avant-garde with fine-grained tonal control and fully built-in FX and custom level meters. The controls feature three separate and highly expressive sequencers styled as wires in a circuit, which sequence events for three sets of periodic oscilators styled as sections in an orchestra before being routed through an FX chain including freqeuency and amplitude modulation sources, a feedback delay for spatialization and a three pass parametric equalizer to balance the spectral distribution of the output.//The app makes use of the web audio and web worker APIs in a node environment to sythesize and process audio. Where the web audio API provides a general framework for audio generation, playback, and routing between processors, the web worker API enables the employment of dedicated custom DSP scripts and the high-performance multi-threaded audio processing that results. ConductR is designed to perform its underlying mechanisms with seamless mathematical precision, so the synthist can concern themselves only over the exposition of novel reimaginings.");

sectionList.add('Preset Management');
contentList.add("Presets are located in the path: user > AppData > Roaming > ConductR > presets//There is a different directory for each kind of preset (all, circuit, conductor, fx, orchestra). The open preset process requires that the names of these directories be unaltered, as the names will determine how the preset data is loaded into the program. Custom directories are thereby discouraged. If a preset file of one kind ends up in a directory of a different kind, the preset may improperly load the data into the program, which may result in loss of state, so it is best to avoid this by using the default file structure for preset data. As presets of different kinds are saved, the directories for those kinds will be automatically created, so the user can focus on simply saving and loading presets, rather than managing files and directories.");

sectionList.add('Installation');
contentList.add('1.) Use download link in specifications table to download 3X 100 MB volumes of zip files.//2.) Use 7-zip software to extract directory from volumes.//3.) Navigate within directory to the path: ConductR-winx64-squirrel-installer > x64//4.) Run setup file located at that path: ConductRsetup.exe//4.) App will install (using the non-configurable windows.squirrel installer), create a desktop shortcut, and startup the application.');

sectionList.add('Uninstallation');
contentList.add('1.) You must use the windows add or remove programs system setting page to search for installed apps.//2.) Use the search bar on that page to search for ConductR//3.) Select options for the ConductR application listing.//4.) Select uninstall from the options menu.//5.) User data, logs, and local storage will need to be removed manually by deleting the directory at the path:/user > AppData > Roaming > ConductR');

// sectionList.add('Abtract');
// contentList.add('This is my abstract content placeholder string. Replace this with actual content.');

// sectionList.add('Introduction');
// contentList.add('This is my introduction content placeholder string. Replace this with actual content.');

// sectionList.add('Methods');
// contentList.add('This is my methods content placeholder string. Replace this with actual content.');

// sectionList.add('Results');
// contentList.add('This is my results content placeholder string. Replace this with actual content.');

// sectionList.add('Discussion');
// contentList.add('This is my discussion content placeholder string. Replace this with actual content.');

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
};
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
      
      <Image :fileName="fileName" imgAlt="page-image" imgWidth="50vmin" />
      
      <Table :tabular="tabular" :link="downloadLink" :checkLink="duplicateLink" />
      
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