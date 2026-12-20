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

// store refs
const titleRef = ref('ConductR');
const fileName = ref('ConductR.png');

// specifications
const fileDownloads: Array<string> = [
  '/inst/zips/ConductR/ConductR-winx64-squirrel-installer.7z.001',
  '/inst/zips/ConductR/ConductR-winx64-squirrel-installer.7z.002',
  '/inst/zips/ConductR/ConductR-winx64-squirrel-installer.7z.003',
  '/inst/zips/ConductR/ConductR-winx64-squirrel-installer.7z.004',
  '/inst/zips/ConductR/ConductR-winx64-squirrel-installer.7z.005',
  '/inst/zips/ConductR/ConductR-winx64-squirrel-installer.7z.006',
  '/inst/zips/ConductR/ConductR-winx64-squirrel-installer.7z.007',
  '/inst/zips/ConductR/ConductR-winx64-squirrel-installer.7z.008',
  '/inst/zips/ConductR/ConductR-winx64-squirrel-installer.7z.009',
  '/inst/zips/ConductR/ConductR-winx64-squirrel-installer.7z.010',
  '/inst/zips/ConductR/ConductR-winx64-squirrel-installer.7z.011',
  '/inst/zips/ConductR/ConductR-winx64-squirrel-installer.7z.012',
  '/inst/zips/ConductR/ConductR-winx64-squirrel-installer.7z.013',
  '/inst/zips/ConductR/ConductR-winx64-squirrel-installer.7z.014',
  '/inst/zips/ConductR/ConductR-winx64-squirrel-installer.7z.015',
  '/inst/zips/ConductR/ConductR-winx64-squirrel-installer.7z.016',
  '/inst/zips/ConductR/ConductR-winx64-squirrel-installer.7z.017',
  '/inst/zips/ConductR/ConductR-winx64-squirrel-installer.7z.018',
  '/inst/zips/ConductR/ConductR-winx64-squirrel-installer.7z.019',
  '/inst/zips/ConductR/ConductR-winx64-squirrel-installer.7z.020',
  '/inst/zips/ConductR/ConductR-winx64-squirrel-installer.7z.021',
  '/inst/zips/ConductR/ConductR-winx64-squirrel-installer.7z.022',
  '/inst/zips/ConductR/ConductR-winx64-squirrel-installer.7z.023',
  '/inst/zips/ConductR/ConductR-winx64-squirrel-installer.7z.024',
  '/inst/zips/ConductR/ConductR-winx64-squirrel-installer.7z.025',
  '/inst/zips/ConductR/ConductR-winx64-squirrel-installer.7z.026',
  '/inst/zips/ConductR/ConductR-winx64-squirrel-installer.7z.027',
  '/inst/zips/ConductR/ConductR-winx64-squirrel-installer.7z.028',
];
const softwareType: string = 'Synth';
const operatingSystem: string = 'Windows 11';
const extractionSoftware: string = '7-Zip 26.06 x64';
const memoryFootprint: string = '250 MB';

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

// handle batch download
async function fileExists(url: string): Promise<boolean> {
  try {
    const response = await fetch(url, { method: 'HEAD' });
    if (response.ok && response.headers.get('content-type') !== 'text/html') {
      return true; // Returns true if status is 200-299, false for 404/etc.
    } else {
      console.error(`response.ok: ${response.ok}`, `content-type: ${response.headers.get('content-type') !== 'text/html'}`)
      return false;
    }
  } catch (err) {
    console.error(err);
    return false;
  }
};
async function batchDownload(event: Event) {
  const target: HTMLElement | null = event.target as HTMLElement;
  if (target) {target.innerText = 'downloaded'};
  for (let i = 0; i < fileDownloads.length; i++) {
    // validate string
    const file: string | undefined = fileDownloads[i]; // get string from array
    if (!file || !file.startsWith('/inst/zips/')) {continue}; // skip bad strings
    // validate file
    const exists: boolean = await fileExists(file); // test file existence
    if (exists) {
      // download file
      const link: HTMLAnchorElement = document.createElement('a');
      link.href = file;
      link.download = '';
      document.body.appendChild(link);
      link.click();
      document.body.removeChild(link);
    }
  };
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
      
      <div class="center-horizontal">
        <table style="padding: 12px;" cellspacing="1">
          <caption scope="row" colspan="5">Specifications</caption>
          <thead>
            <tr>
              <th scope="col">Link</th>
              <th scope="col">Type</th>
              <th scope="col">OS</th>
              <th scope="col">Extraction</th>
              <th scope="col">RAM</th>
              <th scope="col">Audio Sample Rate</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td scope="col" style="color: var(--color-blue-500); cursor: pointer;" v-on:click="(event)=>{batchDownload(event)}">download</td>
              <td scope="col">{{ softwareType }}</td>
              <td scope="col">{{ operatingSystem }}</td>
              <td scope="col">{{ extractionSoftware }}</td>
              <td scope="col">{{ memoryFootprint }}</td>
              <td scope="col">44.1 KHz</td>
            </tr>
          </tbody>
        </table>
      </div>
      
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
.content-layout {
  display: grid;
  grid-template-columns: 1fr 5fr 1fr;
  min-height: 100vh;
  background-color: var(--solid-color-3);
}
main, aside {
  max-height: 100vh;
  overflow-y: scroll;
  overflow-x: hidden;
}
main {
  background-color: var(--solid-color-2);
  grid-column: 2;
  min-width: 300px;
}
.aside-label {
  margin: 1rem;
}
.aside-left {
  position: absolute;
  left: 0px;
  width: 85vw;
  background-color: var(--solid-color-2);
  box-shadow: 0px 5px 8px 2px rgba(0, 0, 0, 0.2);
}
.center-horizontal {
  display: flex;
  justify-content: center;
}
.slide-open {
  animation: slide-open 240ms cubic-bezier(0.475, 0.170, 0.000, 0.610);
}
@media (min-width: 768px) {
  .aside-left {
    width: 25vw;
  }
}
@keyframes slide-open {
  0% {
    left: -100%;
  }
  100% {
    left: 0%;
  }
}
</style>