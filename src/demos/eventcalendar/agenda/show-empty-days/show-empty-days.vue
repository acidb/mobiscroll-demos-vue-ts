<script setup lang="ts">
import { getJson, MbscEventcalendar, setOptions /* localeImport */ } from '@mobiscroll/vue'
import type { MbscCalendarEvent, MbscEventcalendarView } from '@mobiscroll/vue'
import { onMounted, ref } from 'vue'

setOptions({
  // locale,
  // theme
})

const myEvents = ref<MbscCalendarEvent[]>([])

const myView: MbscEventcalendarView = {
  agenda: {
    type: 'month',
    showEmptyDays: true
  }
}

onMounted(() => {
  getJson('https://node.mobiscroll.com/trial/timeline-events/', (events: MbscCalendarEvent[]) => {
    myEvents.value = events
  })
})
</script>

<template>
  <MbscEventcalendar :data="myEvents" :view="myView" />
</template>
