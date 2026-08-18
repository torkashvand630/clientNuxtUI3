<template>
  <div class="m-3">


    <div style="max-width: 500px;width: 95%">
      <div class="pb-8">{{ t('createNewMeet') }}</div>

      <form @submit.prevent="onSubmit">
        <div class="createMeetForm">

          <label for="Title1" class="block text-surface-700 dark:text-surface-300 text-xs font-medium mb-1">{{ t('meetName') }}</label>
          <InputText size="small" id="Title1" type="text"   class="w-full mb-5 " v-model="model.Title" />

          <label for="UserCount1" class="block text-surface-700 dark:text-surface-300 text-xs font-medium mb-1">{{ t('userCount') }}</label>
          <InputNumber size="small" v-model="model.UserCount" inputId="UserCount1" showButtons buttonLayout="horizontal"   mode="decimal"   :min="2" :max="appData.config.maxUserCountInRoom"  fluid>
            <template #incrementbuttonicon>
              <span class="pi pi-plus" />
            </template>
            <template #decrementbuttonicon>
              <span class="pi pi-minus" />
            </template>
          </InputNumber>

          <div>
            <ToggleButton  v-model="model.UserNeedPass" :onLabel="t('userPassNeed')" :offLabel="t('userPassNeed')" onIcon="pi pi-lock"
                           offIcon="pi pi-lock-open" class="mt-7" aria-label="Do you confirm" />

            <div v-if="model.UserNeedPass">
              <label for="password1" class="block text-surface-700 dark:text-surface-300 font-medium text-xs mt-4 mb-1">{{ t('userPass') }}</label>
              <IconField class="mb-1">
                <InputIcon class="pi pi-unlock"/>
                <Password size="small" id="password1" v-model="model.UserPass" :toggleMask="true" class="mb-4" fluid
                          :feedback="false"></Password>
              </IconField>
            </div>
          </div>

          <ToggleButton   v-model="model.AdminNeedPass" :onLabel="t('adminPassNeed')" :offLabel="t('adminPassNeed')" onIcon="pi pi-lock"
                         offIcon="pi pi-lock-open" class="flex mt-7" aria-label="Do you confirm" />

          <div v-if="model.AdminNeedPass">
            <label for="password2" class="block text-surface-700 dark:text-surface-300 font-medium text-xs mt-4 mb-1">{{ t('adminPass') }}</label>
            <IconField class="mb-1">
              <InputIcon class="pi pi-unlock"/>
              <Password size="small" id="password2" v-model="model.AdminPass" :toggleMask="true" class="mb-4" fluid
                        :feedback="false"></Password>
            </IconField>
          </div>

          <div class="mt-10">
            <Button type="submit" size="small"   :label="t('submit')" class="w-full" raised
                    :loading="submitting"></Button>
          </div>
          <div v-if="joinUrl != ''" class="mt-8">
            <p class="mb-2">{{t('copy_participent_join_link')}}</p>
            <InputText size="small" variant="filled"  type="text"   class="w-full mb-5 " v-model="joinUrl" />
            <Button   size="small" :icon="isCopy ? 'pi pi-copy' : 'pi pi-link'" :label="t('copy')"
                      @click="copy" :severity="isCopy ? 'Success' : 'secondary'"   class="m-0"></Button>
          </div>
        </div>

      </form>
    </div>
  </div>
</template>

<script setup lang="ts">
import {useLocalStore} from "src/stores/localStore.ts";
import {ref} from "vue";
import {useDashUserStore} from "src/dash/stores/dashUser.ts";
//import type { ChangePasswordRequest, ChangePasswordResponse } from 'src/model/aqiModel_pb.ts';
import { api } from 'src/boot/axios';
import { UserInfo } from 'src/dash/UserInfo.ts';
import {useBasicToast} from "src/ui/myToast/basicToastStore.ts";
import type { CreateMeetRequest, CreateMeetResponse } from 'src/model/aqiModel_pb';
import appData from 'src/plugins/appData.ts';

const t = useLocalStore().get;

const model = ref({
  UserCount: 12,
  Title: 'sample meet',
  UserNeedPass: false,
  AdminNeedPass: false,
  UserPass: '',
  AdminPass: '',
});
const userStore = useDashUserStore();
const submitting = ref(false);
const joinUrl = ref('');
const isCopy=ref(false);
function copy() {
  navigator.clipboard.writeText(joinUrl.value);
  isCopy.value = true;
  setTimeout(()=>{
    isCopy.value = false;
  },1000)
  return;
  // const clipboardData =
  //   event.clipboardData ||
  //   window.clipboardData ||
  //   event.originalEvent?.clipboardData ||
  //   navigator.clipboard;
  //
  // clipboardData.writeText(joinUrl.value);
}

const onSubmit = () => {
  joinUrl.value = '';
  console.log(model.value);
  let m = model.value;
  if (m.Title.trim() == '') return;

  submitting.value = true;
  let reqData = {
    UserPass: m.UserPass,
    UserNeedPass: m.UserNeedPass,
    AdminNeedPass: m.AdminNeedPass,
    AdminPass: m.AdminPass,
    Title: m.Title,
    OwnerID: userStore.user.ID,
    UserCount: Number(m.UserCount),
  } as CreateMeetRequest;
  console.log(reqData);

  const body = {
    Secret: userStore.user.GUID,
    Type: 'CreateMeet',
    Data: reqData,
  };
  api
      .post('/api', body)
      .then(function (response) {
        submitting.value = false;
        console.log(response);
        let data = response.data as CreateMeetResponse;
        console.log(data);
        switch (data.Status) {
          case 'ok':
            joinUrl.value = window.location.origin + '/room/' + data.ID;

            useBasicToast().message.type='success';
            useBasicToast().message.value=t('createNewMeetMessage')
            break;

          default:
            useBasicToast().message.type='warn';
            useBasicToast().message.value=data.Status;
        }
      })
      .catch(function (error) {
        submitting.value = false;
        useBasicToast().message.type='warn';
        useBasicToast().message.value=error;

      });

}
</script>

<style scoped>
button {
   height: 38px!important;
}
</style>

