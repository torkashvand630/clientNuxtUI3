<script setup lang="ts">
import {ref, onMounted, watch} from 'vue';
//import { ProductService } from '@/service/ProductService';
import { useRouter } from 'vue-router';
import { useDashUserStore} from "src/dash/stores/dashUser.ts";
import { api } from 'src/boot/axios';
import appData from 'src/plugins/appData';
import { useLocalStore } from 'src/stores/localStore';
import type {ActiveMeetsResponse, MeetListResponse} from 'src/model/aqiModel_pb.ts';
import appTimer from 'src/components/appTimer/appTimer.ts';
import type {MeetInfo} from "src/model/model_pb.ts";
import {useMeetStore} from "src/dash/stores/meetStore.ts";
import {useBasicToast} from "src/ui/myToast/basicToastStore.ts";

const meetStore = useMeetStore();
const props = defineProps({
  type: String,
  title: String,
});

const local = useLocalStore();
const router = useRouter();
const userStore = useDashUserStore();
const t=local.get;
const loading = ref(false);
const rows = ref([]);

onMounted(() => {

  fetch()

});

const list = ref();
const totalRecords=ref(200)
function fetch( ) {

  const body = {
    Secret: userStore.user.GUID,
    Type: props.type,
    Data: {},
  };

  console.log(body);

  api
      .post('/api', body)
      .then(response => {
        console.log(response);
        loading.value = false;
        let res = response.data as MeetListResponse;
        console.log(res);

        if (res.Status != 'ok') {
          useBasicToast().message.type='warn';
          useBasicToast().message.value=res.Status
          return;
        }

        let data = res.Data;
        if (!data) {
          return;
        }
        if (res.Count == 0) {
          return;
        }

        // @ts-ignore
        rows.value = data;


        // ...and turn of loading indicator
        loading.value = false;
      })
      .catch(function (error) {
        loading.value = false;
        console.log(error);
      });
}

function selectRow(data: any) {
  console.log(data)
  let m =data as MeetInfo// Object.assign(new MeetInfo(), data);
  console.log(m);
  meetStore.set(m);
  console.log(meetStore.current);
  router.push('/dash/meet/'+ m.ID);
}



const dt = ref();
const exportCSV = () => {
  dt.value.exportCSV();
};
</script>

<template>

  <div style="padding: 10px">
    <DataTable  ref="dt"  :value="rows"      resizableColumns    tableStyle="min-width: 50rem" >
      <template #header>
        <div class="tablePageHeder pb-4">
          <div class="p-4 font-light  text-lg">{{ t(props.title?.trim()) }} </div>
          <Button size="small" icon="pi pi-external-link" label="Export" @click="exportCSV($event)" />
        </div>
      </template>
      <Column :header="t('select')" class="w-24 p-0 !text-center">
        <template #body="{ data }">
          <Button size="small" icon="pi pi-pen-to-square" @click="selectRow(data)" severity="secondary" rounded class="m-0"></Button>
        </template>
      </Column>

      <Column field="ID" header="ID" sortable="true" >
      </Column>
      <Column field="Title" :header="t('title')"   sortable="true" ></Column>
      <Column field="OnlineUserCount" :header="t('OnlineUser')"  sortable="true" ></Column>

    </DataTable>

  </div>
</template>

<style scoped>

</style>

