<script setup lang="ts">
import {ref, onMounted, watch} from 'vue';
//import { ProductService } from '@/service/ProductService';
import { useRouter } from 'vue-router';
import { useDashUserStore} from "src/dash/stores/dashUser.ts";
import { api } from 'src/boot/axios';
import appData from 'src/plugins/appData';
import { useLocalStore } from 'src/stores/localStore';
import type {  ParticipantListRequest, ParticipantListResponse } from 'src/model/aqiModel_pb.ts';
import appTimer from 'src/components/appTimer/appTimer.ts';
import {useBasicToast} from "src/ui/myToast/basicToastStore.ts";

const props = defineProps({
  Status: String,
  MeetID: Number,
  title: String,
  PanelUserID: String,
});

const local = useLocalStore();
const router = useRouter();
const userStore = useDashUserStore();
const t=local.get;
const loading = ref(false);
const rows = ref([]);
const pagination = ref({
  sortBy: 'InsertDate',
  sortDir: -1,// 'ASC',
  page: 0,
  rowsPerPage: 10,
  rowsNumber: 1,
});
onMounted(() => {

  fetch()

});
const PaginatorRef=ref();
const list = ref();
const totalRecords=ref(200)
function fetch( ) {
  rows.value=[];
  let reqData = {
    Page: pagination.value.page+1,
    Size: pagination.value.rowsPerPage,
    SortBy: pagination.value.sortBy ,
    SortDir: pagination.value.sortDir > 0 ?  'ASC' : 'DESC',
    MeetID: Number(props.MeetID),
    Status: props.Status?.trim(),
    PanelUserID: props.PanelUserID?.trim(),
  } as ParticipantListRequest;
  const body = {
    Secret: userStore.user.GUID,
    Type: 'ParticipantList',
    Data: reqData,
  };

  console.log(body);

  api
      .post('/api', body)
      .then(response => {
        console.log(response);
        loading.value = false;
        let res = response.data as ParticipantListResponse;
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
function copyJoinUrl(obj) {
  console.log(obj)
  let url =window.location.origin + '/room/' + obj.MeetInfoID + '/' + obj.PID
  navigator.clipboard.writeText(url);
  obj.copy="ok"
  setTimeout(()=>{
    obj.copy=""
  }, 2000)
  return;
}
const dt = ref();
const exportCSV = () => {
  dt.value.exportCSV();
};
</script>

<template>

  <div style="padding: 10px">
    <DataTable  ref="dt"  :value="rows" @sort="sort" :sortField="pagination.sortBy" :sortOrder="pagination.sortDir"
                resizableColumns    tableStyle="min-width: 50rem" >
      <template #header>
        <div class="tablePageHeder pb-4">
          <div class="p-4 font-light  text-lg">{{ t(props.title?.trim()) }} </div>
          <Button size="small" icon="pi pi-external-link" label="Export" @click="exportCSV($event)" />
        </div>
      </template>
      <Column :header="t('joinLink')" class="w-24 p-0 !text-center">
        <template #body="{ data }">
          <Button v-if="data.Predefined" size="small" :icon="data.copy==='ok' ? 'pi pi-copy' : 'pi pi-link'"
                  @click="copyJoinUrl(data)" :severity="data.copy==='ok' ? 'Success' : 'secondary'" rounded class="m-0"></Button>
        </template>
      </Column>

      <Column field="ID" header="ID" sortable="true" >
      </Column>
      <Column field="PID" :header="t('privateID')"   sortable="true" ></Column>
      <Column field="UserName" :header="t('name')"  sortable="true" ></Column>
      <Column field="MeetTitle" :header="t('meet_title')"  sortable="true" ></Column>
      <Column field="MeetInfoID" :header="t('meet_id')"  sortable="true" ></Column>

      <Column field="InsertDate" :header="t('InsertDate')" sortable="true"  >
        <template #body="{ data }">
          <span>{{appTimer.convertLocalTime(data.InsertDate , local.current.name )}}</span>
        </template>
      </Column>

      <Column field="JoinRole" :header="t('role')" sortable="true"  >
        <template #body="{ data }">
          <span>{{ data.JoinRole==1 ? t('admin') : t('participant') }}</span>
        </template>
      </Column>

    </DataTable>
    <div class="card">
      <Paginator ref="PaginatorRef" @page="pageClick" :rows="pagination.rowsPerPage" :totalRecords=pagination.rowsNumber
                 :rowsPerPageOptions="[3, 7, 10, 15, 20, 30]"></Paginator>
    </div>
  </div>
</template>

<style scoped>

</style>
