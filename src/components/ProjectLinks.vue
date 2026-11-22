<script setup lang="ts">
import { reactive, ref } from 'vue'

const root = `http://localhost:${import.meta.env.VITE_PORT}`; // development
// const root = 'https://demonstration-f118509618ea.herokuapp.com'; // production

const props = defineProps({
  searchTerm: {
    type: String,
    default: "",
    required: false
  },
  searching: {
    type: Boolean,
    default: false,
    required: false
  },
});

const projectsEntry: Array<{name: string, publishDate: Date}> = [
  // project static data
  // date format: yyyy-mm-dd
  {name: 'ConductR', publishDate: new Date('2026-11-15')},
  // synthetic data for testing
  // {name: 'Example1', publishDate: new Date('2026-11-18')},
  // {name: 'Example2', publishDate: new Date('2026-11-19')},
  // {name: 'Filler', publishDate: new Date('2026-10-01')},
  // {name: 'FillerExample', publishDate: new Date('2025-11-11')},
  // {name: 'ExampleFiller', publishDate: new Date('2025-11-11')},
  // {name: 'thisOneToo', publishDate: new Date('2026-11-21')},
  // {name: 'blablabla', publishDate: new Date('2026-11-21')},
  // {name: 'evenifitwas', publishDate: new Date('2026-11-21')},
  
  // new projects here
  
];

interface ProjectInterface {
  name: string,
  url: URL,
  publishDate: Date
};
function formatProjectName(name: string): string {
  return name.toLowerCase().replace(/\s+/g, "");
};
function publishDateFilter(projectArr: Array<ProjectInterface>, recent: boolean = true): Array<ProjectInterface> {
  if (recent) {
    // Decending order: more to less recent
    return projectArr.sort((a, b) => b.publishDate.getTime() - a.publishDate.getTime());
  } else {
    // Ascending order: less to more recent
    return projectArr.sort((a, b) => a.publishDate.getTime() - b.publishDate.getTime());
  }
};
function search(searchTerm: string, projects: Array<ProjectInterface>): Array<ProjectInterface> {
  if (searchTerm.length === 0) { return [] };
  // get project names that include search term
  let close: Array<ProjectInterface> = []; // project names
  let match: Array<number> = []; // smaller numbers are closer matches
  for (let i = 0; i < projects.length; i++) {
    const project: ProjectInterface | undefined = projects[i];
    const projectName: string | undefined = project.name;
    if (projectName !== undefined && projectName.toUpperCase().includes(searchTerm.toUpperCase())) {
      close.push(project);
      match.push(projectName.length - searchTerm.length);
    }
  }
  // sort by smallest to greatest difference of match
  const matchMap: number[][] = match.map((value, index) => [value, index]); // map
  matchMap.sort((a,b) => a[0] - b[0]); // sort by values
  const indexes: number[] = matchMap.map(pair => pair[1]); // extract sorted indexes
  let results: Array<ProjectInterface> = [];
  for (let i = 0; i < indexes.length; i++) {
    const index: number | undefined = indexes[i];
    const project: ProjectInterface | undefined = close[index];
    results.push(project);
  }
  return results;
};
let projects: Array<ProjectInterface> = [];
projectsEntry.forEach((project) => {
  const domain: URL = new URL(`${root}/projects/${formatProjectName(project.name)}`);
  if (domain.protocol === 'http:' || domain.protocol === 'https:') {
    projects.push({
      name: project.name,
      url: domain,
      publishDate: project.publishDate
    });
  }
});
const noResult = ref<Boolean>(false);
let results: Array<ProjectInterface> = [];
if (!props.searching) {
  // order from most to least recent publish date
  results = publishDateFilter(projects);
  // trim to top ten most recent projects
  if (results.length > 10) {
    results.length = 10;
  }
} else {
  // render results of search
  results = search(props.searchTerm, projects);
  if (results.length === 0) {
    noResult.value = true;
  }
}

const list = reactive(results);

</script>

<template>

  <ul class="list-items-layout block-style">
    <div v-if="noResult">No Such Projects</div>
    <li v-for="(project, index) in list" :key="index">
      <a :href="project.url.href" rel="noopener noreferrer">{{ project.name}}</a>
    </li>
  </ul>

</template>

<style scoped>
.list-items-layout {
  display: flex;
  list-style-type: none;
  padding: 1rem;
  padding-top: 0rem;
  margin: 0px;
}
.block-style {
  align-items: flex-start;
  flex-direction: column;
  overflow-y: scroll;
}
a {
  padding: 3px 8px;
  cursor: pointer;
}
a:hover {
  background-color: var(--solid-color-3);
}
</style>
