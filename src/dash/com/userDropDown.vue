<script setup lang="ts">
import {useLocalStore} from "src/stores/localStore.ts";
import {ref} from "vue";
import {useDashUserStore} from "src/dash/stores/dashUser.ts";
import {useRouter} from "vue-router";
const userStore = useDashUserStore();
const t= useLocalStore().get
const menu = ref();
const router = useRouter();


const logout = () => {
  // userStore.user.Status = 'no';
  // LocalStorage.remove('user');
  localStorage.removeItem("user");
  router.push('/dash/login');
};
const toggle = (event : Event) => {

  menu.value.toggle(event);
};
</script>

<template>
  <Button text  severity="secondary" rounded icon="pi pi-ellipsis-v" @click="toggle" aria-haspopup="true"
          aria-controls="overlay_menu"/>
  <Menu ref="menu" id="overlay_menu"   :popup="true" style="margin-top: .3rem" >
    <template #start>
      <div   class="!m-4">
        <div>   {{ t('userName') }} : {{ userStore.user.UserName }}</div>
        <div class="mt-4">
          {{ t('role') }} :
          {{ userStore.user.Role == 1 ? t('admin') : t('user') }}
        </div>
        <divider />
        <Button   severity="warn"  class="m-1" fluid icon="pi pi-sign-out" @click="logout"   :label="t('Logout')" raised></Button>
      </div>
    </template>
  </Menu>
</template>

<style scoped>

</style>
