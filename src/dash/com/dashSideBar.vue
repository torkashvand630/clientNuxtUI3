<script setup lang="ts">
import {useDashStore} from "src/dash/stores/dashStore.ts";
import {useLocalStore} from "src/stores/localStore.ts";
import DashSideContent from "src/dash/com/dashSideContent.vue";
import DashSideContent2 from "src/dash/com/dashSideContent2.vue";

const dashStore=useDashStore()
const localStore=useLocalStore()
</script>

<template>
  <Drawer v-model:visible="dashStore.Drawer"    :position="localStore.isRtl ? 'right' : 'left'" style="width: 280px; max-width: 100%">
    <dash-side-content2 />
  </Drawer>
<div v-if="dashStore.toggleSideBar || true" :class="(dashStore.toggleSideBar ? '' : 'dashSideBarW0') +' dashBox dashSideBar'" style="" >
  <dash-side-content2 />
</div>
</template>

<style scoped>

</style>
