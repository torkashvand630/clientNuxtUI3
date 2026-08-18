<script setup lang="ts">
import {useLocalStore} from "src/stores/localStore.ts";

const t=useLocalStore().get;
</script>

<template>
  <Button as="a" href="/dash/CreateMeet" severity="secondary"  class="m-7" icon="pi pi-plus"    :label="t('createNewMeet')" raised
           ></Button>
</template>

<style scoped>

</style>
