<script setup lang="ts">
import {ref, onMounted, watch} from 'vue';
//import { ProductService } from '@/service/ProductService';
import { useRouter } from 'vue-router';
import { useDashUserStore} from "src/dash/stores/dashUser.ts";
import { api } from 'src/boot/axios';
import appData from 'src/plugins/appData';
import { useLocalStore } from 'src/stores/localStore';
import type { ConnectionListRequest, MeetListRequest, MeetListResponse } from 'src/model/aqiModel_pb.ts';
import appTimer from 'src/components/appTimer/appTimer.ts';
import type {MeetInfo} from "src/model/model_pb.ts";
import {useMeetStore} from "src/dash/stores/meetStore.ts";
import {useBasicToast} from "src/ui/myToast/basicToastStore.ts";



const props = defineProps({
  OwnerID: String,
  title: String,
});
console.log(props.OwnerID);
const local = useLocalStore();
const meetStore = useMeetStore();
const router = useRouter();
const userStore = useDashUserStore();
const t=local.get;
const loading = ref(false);
const rows = ref([]);
const pagination = ref({
  sortBy: '',
  sortDir: -1,
  page: 0,
  rowsPerPage: 10,
  rowsNumber: 1,
});
onMounted(() => {

  fetch( )

});
const PaginatorRef=ref();
const list = ref();
const totalRecords=ref(200)

function fetch( ) {

  let reqData = {
    Page: pagination.value.page+1,
    Size: pagination.value.rowsPerPage,
    SortBy: pagination.value.sortBy,
    SortDir: pagination.value.sortDir > 0 ?  'ASC' : 'DESC',
    OwnerID: props.OwnerID?.trim(),
  } as MeetListRequest;
  const body = {
    Secret: userStore.user.GUID,
    Type: 'MeetList',
    Data: reqData,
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
        pagination.value.rowsNumber = res.Count;
        // @ts-ignore
        rows.value = data;
        setTimeout(()=>{

        },1500)
        totalRecords.value = res.Count;

        // ...and turn of loading indicator
        loading.value = false;
      })
      .catch(function (error) {
        loading.value = false;
        console.log(error);
      });
}

function sort(data: any) {
  console.log(data);
  PaginatorRef.value.d_first=0;
  //pagination.value.first = 0;
  pagination.value.page = 0;
  pagination.value.sortBy = data.sortField;
  pagination.value.sortDir =data.sortOrder // "ASC";
  //if(data.sortOrder < 0) pagination.value.sortDir = "DESC";

  fetch()
  //fetch(1, pagination.value.rowsPerPage ,data.sortField,data.sortOrder)
}
// watch(PaginatorRef, (newValue, oldValue) => {
//   console.error(newValue);
//   console.log(newValue);
//   console.log(oldValue);
// });
function pageClick(data: any) {
  console.log(data);
  pagination.value.page = data.page;
  pagination.value.rowsPerPage = data.rows;
  fetch()
}
function copyJoinUrl(obj : any) {
  console.log(obj)
  let url =window.location.origin + '/room/' + obj.MeetInfoID + '/' + obj.PID
  navigator.clipboard.writeText(url);
  obj.copy="ok"
  setTimeout(()=>{
    obj.copy=""
  }, 2000)
  return;
}
function selectRow(data: any) {
  console.log(data)
  let m = data as MeetInfo// Object.assign(new MeetInfo(), data);
  console.log(m);
  meetStore.set(m);
  console.log(meetStore.current);
  router.push('/dash/meet/'+m.ID);
}
const dt = ref();
const exportCSV = () => {
  dt.value.exportCSV();
};
</script>

<template>

  <div style="padding: 10px">
    <DataTable  ref="dt"  :value="rows" @sort="sort" :sortField="pagination.sortBy" :sortOrder="pagination.sortDir"  resizableColumns    tableStyle="min-width: 50rem" >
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

      <Column field="ID" header="ID" sortable=true >
      </Column>
      <Column field="Title" :header="t('title')"   sortable="true" ></Column>
      <Column field="UserCount" :header="t('userCount')"  sortable="true" ></Column>
      <Column field="InsertDate" :header="t('InsertDate')" sortable="true"  >
        <template #body="{ data }">
          <span>{{appTimer.convertLocalTime(data.InsertDate , local.current.name )}}</span>

        </template>
      </Column>
    </DataTable>
    <div class="card">
      <Paginator ref="PaginatorRef" @page="pageClick" :rows="pagination.rowsPerPage" :totalRecords=pagination.rowsNumber :rowsPerPageOptions="[3, 7, 10, 15, 20, 30]"></Paginator>
    </div>
  </div>
</template>

<style scoped>

</style>
