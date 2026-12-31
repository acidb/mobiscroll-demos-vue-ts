<script setup lang="ts">
import {
  getJson,
  MbscEventcalendar,
  MbscToast,
  setOptions /* localeImport */
} from '@mobiscroll/vue'
import type {
  MbscCalendarEvent,
  MbscEventcalendarView,
  MbscPageLoadingEvent
} from '@mobiscroll/vue'
import { ref } from 'vue'

setOptions({
  // locale,
  // theme
})

const myEvents = ref<MbscCalendarEvent[]>([])
const toastMessage = ref<string>('')
const isToastOpen = ref<boolean>(false)
let lastRequest = 0

const myView: MbscEventcalendarView = {
  scheduler: { type: 'day' }
}

function handlePageLoading(args: MbscPageLoadingEvent) {
  const request = ++lastRequest
  const year = args.month!.getFullYear()
  const month = args.month!.getMonth()
  const day = args.month!.getDate()

  getJson(
    'https://node.mobiscroll.com/trial/weeklyevents/?year=' +
      year +
      '&month=' +
      month +
      '&day=' +
      day,
    (data: MbscCalendarEvent[]) => {
      // Skip outdated answers: only the last request counts
      if (request !== lastRequest) {
        return
      }

      myEvents.value = data
      toastMessage.value = 'New events loaded'
      isToastOpen.value = true
    }
  )
}

function handleToastClose() {
  isToastOpen.value = false
}
</script>

<template>
  <!-- dragOptions -->
  <MbscEventcalendar :view="myView" :data="myEvents" @page-loading="handlePageLoading" />
  <MbscToast :message="toastMessage" :isOpen="isToastOpen" @close="handleToastClose" />
</template>
