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
  MbscPageLoadingEvent,
  MbscResource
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
  timeline: { type: 'day' }
}

const myResources = ref<MbscResource[]>([
  {
    id: 1,
    name: 'Resource A',
    color: '#fdf500'
  },
  {
    id: 2,
    name: 'Resource B',
    color: '#ff0101'
  },
  {
    id: 3,
    name: 'Resource C',
    color: '#01adff'
  },
  {
    id: 4,
    name: 'Resource D',
    color: '#239a21'
  },
  {
    id: 5,
    name: 'Resource E',
    color: '#ff4600'
  }
])

function handlePageLoading(args: MbscPageLoadingEvent) {
  const request = ++lastRequest
  const year = args.month!.getFullYear()
  const month = args.month!.getMonth()
  const day = args.firstDay.getDate()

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
  <MbscEventcalendar
    :view="myView"
    :data="myEvents"
    :resources="myResources"
    @page-loading="handlePageLoading"
  />
  <MbscToast :message="toastMessage" :isOpen="isToastOpen" @close="handleToastClose" />
</template>
