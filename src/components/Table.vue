<script setup lang="ts">
import type { PropType } from 'vue'

const props = defineProps({
  tabular: {
    type: Array as PropType<any[][]>,
    required: true
  },
  link: {
    type: URL,
    required: true,
  },
  checkLink: {
    type: URL,
    required: true
  }
})

// handle download
async function linkToAssets(event: Event): Promise<void> {
  const target: HTMLElement | null = event.target as HTMLElement;
  if (target && target.classList.contains('element-link-trigger')) {
    if (props.link.href === props.checkLink.href) {
      if (props.link.protocol === 'http:' || props.link.protocol === 'https:') {

        const link: HTMLAnchorElement = document.createElement('a');
        link.rel = 'noopener noreferrer';
        link.target = '_blank';
        link.href = props.link.toString();
        document.body.appendChild(link);
        link.click();
        document.body.removeChild(link);

      } else {
        // user feedback
        target.style.color = 'red';
        target.innerText = 'error';
        console.error('URL protocol error');
      }
  
    } else {
      // user feedback
      target.style.color = 'red';
      target.innerText = 'error';
      console.error(`URL href error`);
    }
      
  };
};
</script>

<template>

  <div class="flex justify-center items-center">
    <table style="padding: 12px;" cellspacing="1">
      <caption scope="row" colspan="2">Specifications</caption>
      <thead>
        <tr>
          <th scope="col">Link</th>
          <th v-for="(col, index) in tabular" scope="col" :key="index">{{ col[0] }}</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td class="element-link-trigger" scope="col" style="color: var(--color-blue-500); cursor: pointer;" v-on:click="(event)=>{linkToAssets(event)}">download</td>
          <td v-for="(col, index) in tabular" scope="col" :key="index">{{ col[1] }}</td>
        </tr>
      </tbody>
    </table>
  </div>

</template>

<style scoped>
.list-items-layout {
  display: flex;
  list-style-type: none;
  padding: 1rem;
  margin: 0px;
}
.block-style {
  align-items: flex-start;
  flex-direction: column;
  height: 100%;
  overflow-y: scroll;
}
.inline-style {
  justify-content: center;
  flex-direction: row;
  flex-wrap: wrap;
  width: 100%;
  overflow-x: scroll;
  margin: 4px 0px;
}
</style>
