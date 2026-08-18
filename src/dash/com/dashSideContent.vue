<script setup lang="ts">
import { ref } from "vue";
import { useToast } from "primevue/usetoast";

const toast = useToast();
const selectedCountry = ref();
const countries = ref([
  { name: 'Australia', code: 'AU' },
  { name: 'Brazil', code: 'BR' },
  { name: 'China', code: 'CN' },
  { name: 'Egypt', code: 'EG' },
  { name: 'France', code: 'FR' },
  { name: 'Germany', code: 'DE' },
  { name: 'India', code: 'IN' },
  { name: 'Japan', code: 'JP' },
  { name: 'Spain', code: 'ES' },
  { name: 'United States', code: 'US' }
]);


const adminMenu = ref([
  {
    title: 'AllMeet',
    caption: 'All Meet',
    icon: 'pi pi-check',
    link: '/dash/MeetListAll',
  },
  {
    title: 'AllActiveMeets',
    caption: 'active meets',
    icon: 'pi pi-check',
    link: '/dash/ActiveMeetsAll',
    command: () => {
      toast.add({ severity: 'success', summary: 'Success', detail: 'File created', life: 3000 });
    }
  },
  {
    title: 'AllParticipants',
    caption: 'Participant list All',
    icon: 'pi pi-check',
    link: '/dash/ParticipantsAll',
    command: () => {
      toast.add({ severity: 'success', summary: 'Success', detail: 'File created', life: 3000 });
    }
  }

]);

</script>

<template>
  <div style="padding: 5px">
<!--    <ul>-->
<!--      <li>-->
<!--        hgghhg hgc 11-->
<!--      </li>-->
<!--      <li>-->
<!--        hgghhg hgc 12-->
<!--      </li>-->
<!--    </ul>-->
    <div >
      admin panel
    </div>

      <Listbox v-model="selectedCountry" :options="adminMenu" optionLabel="caption" class="w-full  " listStyle="max-height:1250px;"  >
        <template #option="slotProps">
          <div class="flex items-center" >
            <i :class="slotProps.option.icon" style="padding-inline-end: 10px"></i>
            <div>{{ slotProps.option.caption }}</div>
          </div>
        </template>
      </Listbox>
    </div>

</template>

<style scoped>
.p-listbox-list-container{
  max-height: 800px!important;
}
.p-listbox{
  border: none;
  background-color: transparent;
}
</style>
