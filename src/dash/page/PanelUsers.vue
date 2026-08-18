<script setup lang="ts">
import {ref, onMounted, watch} from 'vue';
//import { ProductService } from '@/service/ProductService';
import { useRouter } from 'vue-router';
import { useDashUserStore} from "src/dash/stores/dashUser.ts";
import { api } from 'src/boot/axios';
import appData from 'src/plugins/appData';
import { useLocalStore } from 'src/stores/localStore';
import type { PanelUserListRequest, PanelUserListResponse } from 'src/model/aqiModel_pb.ts';
import appTimer from 'src/components/appTimer/appTimer.ts';

const props = defineProps({
  Status: String,
  MeetID: Number,
  title: String,
  PanelUserID: String,
});
//console.log(props.OwnerID);
const local = useLocalStore();
const router = useRouter();
const userStore = useDashUserStore();
const t=local.get;
const loading = ref(false);
const rows = ref([]);
const pagination = ref({
  sortBy: '',
  sortDir: -1,// 'ASC',
  page: 0,
  rowsPerPage: 10,
  rowsNumber: 1,
});
onMounted(() => {

  fetch(1,10,"",true)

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
  } as PanelUserListRequest;
  const body = {
    Secret: userStore.user.GUID,
    Type: 'panelUserList',
    Data: reqData,
  };

  console.log(body);

  api
      .post('/api', body)
      .then(response => {
        console.log(response);
        loading.value = false;
        let res = response.data as PanelUserListResponse;
        console.log(res);

        if (res.Status != 'ok') {
          // Notify.create({
          //   type: 'negative',
          //   message: res.Status,
          // });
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
        // pagination.value.page = page;
        //pagination.value.rowsPerPage = rowsPerPage;
        //pagination.value.sortBy = sortBy;
        //pagination.value.descending = descending;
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


      <Column field="ID" header="ID" sortable="true" >
      </Column>
      <Column field="UserName" :header="t('userName')"   sortable="true" ></Column>
      <Column field="GUID" header="GUID"  sortable="true" ></Column>

      <Column field="Role" :header="t('role')" sortable="true"  >
        <template #body="{ data }">
          <span>{{ data.Role==1 ? t('admin') : t('user') }}</span>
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
