<script setup lang="ts">

import ConfigBtn from "src/components/configBtn.vue";
import SelectLang from "src/ui/selectLang.vue";
import {useDashStore} from "src/dash/stores/dashStore.ts";
import UserDropDown from "src/dash/com/userDropDown.vue";
const dashStore=useDashStore()
</script>

<template>
<div class="topbar">
  <div class="topbar-container">

    <Button class="toggleSideBar" text  severity="secondary" rounded icon="pi pi-bars" @click="dashStore.toggleSideBar=!dashStore.toggleSideBar" />
    <Button class="DrawerBtn" text  severity="secondary" rounded icon="pi pi-bars" @click="dashStore.Drawer=!dashStore.Drawer" />

    <div>
      <config-btn />
      <select-lang/>
    </div>
    <user-drop-down/>
  </div>

</div>
</template>

<style scoped>

</style>
