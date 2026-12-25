<script setup lang="ts">
import { ref, reactive } from 'vue'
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
  ['OS', 'Windows 11'],
  ['RAM', '250 MB'],
  ['Sample Rate', '44.1 KHz']
];

// declare new sets for section titles and content
let sectionList: Set<string> | Array<string> = new Set();
let contentList: Set<string> | Array<string> = new Set();
// populate set with subtitles

sectionList.add('Overview');
contentList.add("ConductR is a standalone desktop application for audio software synthesis running on Windows 11 operating system. It is designed around the role of a conductor in an orchestra and the uses of electrically conductive material, conceptually styled in the range between classical and electronic musical theory while offering an optional inlet into the avant-garde with fine-grained tonal control and fully built-in FX and custom level meters. The controls feature three separate and highly expressive sequencers styled as wires in a circuit, which sequence events for three sets of periodic oscilators styled as sections in an orchestra before being routed through an FX chain including freqeuency and amplitude modulation sources, a feedback delay for spatialization and a three pass parametric equalizer to balance the spectral distribution of the output.//The app makes use of the web audio and web worker APIs in a node environment to sythesize and process audio. Where the web audio API provides a general framework for audio generation, playback, and routing between processors, the web worker API enables the employment of dedicated custom DSP scripts and the high-performance multi-threaded audio processing that results. ConductR is designed to perform its underlying mechanisms with seamless mathematical precision, so the synthist can concern themselves only over the exposition of novel reimaginings.");

sectionList.add('Installation/Uninstallation');
contentList.add('Installation//Selecting the download link in the specifications table will link to the GitHub Release page for this software. That page will offer a selection of versions and assets within each version from which to download as desired.///Uninstallation//Because this software uses the zero configuration windows.squirrel installer, there is no way to configure an uninstallation file. Therefore, to uninstall the application, it is necessary to use the windows add or remove programs system setting page to search for installed apps, select the ConductR app from the list, and uninstall it through the options menu for that listing. additionally, User data, logs, and local storage will need to be removed manually by deleting the directory at the path:/user > AppData > Roaming > ConductR');

sectionList.add('Preset Management');
contentList.add("Presets root directory path: user > AppData > Roaming > ConductR > presets//A preset is a configuration file for program state. ConductR offers a basic self-generating file structure for app data to save and open presets for different sections of the synth.//Saving presets//Each preset type has its own dedicated save process and save directory. The All preset saves the state of the entire synth and is saved to the all directory. The Circuit preset saves the cicuit section of the synth and is saved to the circuit directory. The Conductor preset saves the state of the conductor section of the synth and is saved to the conductor directory. The FX preset saves the state of the fx section of the synth and is saved to the fx directory. The Orchestra preset saves the state of the orchestra section of the synth and is saved to the orchestra directory. While files can be saved anywhere, the open process relies on the self-generated directories where the save location is defaulted for each save process, so it is reccomended to use the default save location for saving presets.//Opening presets//The open preset process requires that the names of these directories be unaltered, as the names will determine how the preset data is loaded into the program. Custom directories are thereby discouraged. If a preset file of one kind ends up in a directory of a different kind, the preset may improperly load the data into the program, which may result in loss of state, so it is best to avoid this by using the default file structure for preset data. As presets of different kinds are saved, the directories for those kinds will be automatically created, so the user can focus on simply saving and loading presets, rather than managing files and directories.");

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
// const mainContent = ref<HTMLElement | null>(null);
// const asideLeft = ref<HTMLElement | null>(null);
// const asideRight = ref<HTMLElement | null>(null);
// onMounted(() => {
//   if (mainContent.value) {
//     // focus on content
//     mainContent.value.focus();
//   }
// });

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
    
    <main ref="mainContent">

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