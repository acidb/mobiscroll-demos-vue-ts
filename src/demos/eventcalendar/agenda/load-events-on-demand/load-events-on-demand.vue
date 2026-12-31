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
const isToastOpen = ref<boolean>(false)
let lastRequest = 0

const myView: MbscEventcalendarView = {
  agenda: { type: 'month' }
}

function handlePageLoading(args: MbscPageLoadingEvent) {
  const request = ++lastRequest
  const year = args.month!.getFullYear()
  const month = args.month!.getMonth()

  getJson(
    'https://node.mobiscroll.com/trial/monthlyevents/?year=' + year + '&month=' + month + '&vers=5',
    (data: MbscCalendarEvent[]) => {
      // Skip outdated answers: only the last request counts
      if (request !== lastRequest) {
        return
      }

      myEvents.value = data
      isToastOpen.value = true
    }
  )
}
</script>

<template>
  <MbscEventcalendar :view="myView" :data="myEvents" @page-loading="handlePageLoading" />
  <MbscToast message="New events loaded" :isOpen="isToastOpen" @close="isToastOpen = false" />
</template>
