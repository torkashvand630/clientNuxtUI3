
<template>
  <div class="sideBarMenu" style="padding: 10px">
    <template v-if="useDashUserStore().user.Role">
      <div class="p-menu-submenu-label" style="">{{ t('adminMenu') }}</div>
      <Menu :model="adminMenu">
        <template #item="{ item, props }">

          <router-link v-if="item.link" v-slot="{ href, navigate }" :to="item.link" custom @click="closeSideBar">
            <a v-ripple :href="href" v-bind="props.action" @click="navigate">
              <span :class="item.icon" />
              <span class="ml-2">{{ t(item.title) }}</span>
            </a>
          </router-link>
          <a v-else v-ripple :href="item.url" :target="item.target" v-bind="props.action">
            <span :class="item.icon" />
            <span class="ml-2">{{ item.caption }}</span>
          </a>
        </template>
      </Menu>
    </template>



    <div class="p-menu-submenu-label mt-8" style="">{{ t('userMenu') }}</div>
    <Menu :model="userMenu">
      <template #item="{ item, props }">

        <router-link   v-slot="{ href, navigate }" :to="item.link" custom @click="closeSideBar">
          <a v-ripple :href="href" v-bind="props.action" @click="navigate">
            <span :class="item.icon" />
            <span class="ml-2">{{ t(item.title) }}</span>
          </a>
        </router-link>

      </template>
    </Menu>

  </div>
</template>

<script setup>
import { ref } from "vue";
import { useRouter } from 'vue-router';
import {IconMic02,IconMic01 , IconMicOff02 ,IconVideo02 } from "@iconify-prerendered/vue-hugeicons";
import {useLocalStore} from "stores/localStore.js";
import {useDashUserStore} from "src/dash/stores/dashUser.js";
import {useDashStore} from "src/dash/stores/dashStore.js";
const router = useRouter();
const t=useLocalStore().get;

function closeSideBar(){
  console.log("ttttttttt")
  useDashStore().Drawer=false
}


const items = ref([
  {
    label: 'Router Link',
    icon: 'pi pi-palette',
    route: '/theming/unstyled',
    dddd: IconVideo02,
  },
  {
    label: 'Programmatic',
    icon: 'pi pi-link',
    dddd: IconVideo02,
    command: () => {
      router.push('/introduction');
    }
  },

]);

const userMenu  = [
  {
    title: 'createNewMeet',
    caption: 'create new meet',
    icon: 'pi pi-plus',
    link: '/dash/CreateMeet',
  },
  {
    title: 'yourMeetList',
    caption: 'MeetListByOwner',
    icon: 'pi pi-th-large',
    link: '/dash/MeetListByOwner',
  },
  {
    title: 'yourActiveMeets',
    caption: 'ActiveMeetsByUser',
    icon: 'pi pi-microsoft',
    link: '/dash/ActiveMeetsByUser',
  },
  {
    title: 'AllParticipants',
    caption: 'Participant list All',
    icon: 'pi pi-users',
    link: '/dash/ParticipantsAllByOwnerID',
  },
  {
    title: 'connections',
    caption: 'Participant list All',
    icon: 'pi pi-user-plus',
    link: '/dash/connectionAllByOwnerID',
  },
  {
    title: 'connectionsOnline',
    caption: 'Participant list All',
    icon: 'pi pi-wifi',
    link: '/dash/connectionOnlineByOwner',
  },
  {
    title: 'recordedFiles',
    caption: 'recordedFiles',
    icon: 'pi pi-youtube',
    link: '/dash/recordFileListByOwner',
  },
  {
    title: 'ChangePassword',
    caption: 'create new meet',
    icon: 'pi pi-unlock',
    link: '/dash/changePassword',
  },
];

const adminMenu  = ref([
  {
    title: 'AllMeet',
    caption: 'All Meet',
    icon: 'pi pi-th-large',
    link: '/dash/MeetListAll',
  },
  {
    title: 'AllActiveMeets',
    caption: 'active meets',
    icon: 'pi pi-microsoft',
    link: '/dash/ActiveMeetsAll',
  },
  {
    title: 'AllParticipants',
    caption: 'Participant list All',
    icon: 'pi pi-users',
    link: '/dash/ParticipantsAll',
  },
  {
    title: 'connections',
    caption: 'Participant list All',
    icon: 'pi pi-user-plus',
    link: '/dash/connectionAll',
  },
  {
    title: 'connectionsOnline',
    caption: 'connectionAllOnline',
    icon: 'pi pi-wifi',
    link: '/dash/connectionAllOnline',
  },
  {
    title: 'chat',
    caption: 'Participant Online',
    icon: 'pi pi-comment',
    link: '/dash/ChatListAll',
  },
  {
    title: 'recordedFiles',
    caption: 'recordedFiles',
    icon: 'pi pi-youtube',
    link: '/dash/recordFileListAll',
  },
  {
    title: 'panelUsers',
    caption: 'panel user list',
    icon: 'pi pi-face-smile',
    link: '/dash/PanelUsers',
  },
]);


</script>
<style>
.sideBarMenu .p-menu{
  border: none;
  background-color: transparent!important;
}
</style>
