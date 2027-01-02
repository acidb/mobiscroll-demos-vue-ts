<script setup lang="ts">
import {
  getJson,
  MbscEventcalendar,
  MbscToast,
  setOptions /* localeImport */
} from '@mobiscroll/vue'
import type { MbscCalendarEvent, MbscEventcalendarView, MbscEventClickEvent } from '@mobiscroll/vue'
import { onMounted, ref } from 'vue'

setOptions({
  // locale,
  // theme
})

const myEvents = ref<MbscCalendarEvent[]>([])
const toastMessage = ref<string>('')
const isToastOpen = ref<boolean>(false)

const myView: MbscEventcalendarView = {
  calendar: { labels: true }
}

function handleEventClick(args: MbscEventClickEvent) {
  toastMessage.value = args.event.title || ''
  isToastOpen.value = true
}

function handleToastClose() {
  isToastOpen.value = false
}

onMounted(() => {
  getJson('https://node.mobiscroll.com/trial/events/?vers=5', (events: MbscCalendarEvent[]) => {
    myEvents.value = events
  })
})
</script>

<template>
  <!-- dragOptions -->
  <MbscEventcalendar :view="myView" :data="myEvents" @event-click="handleEventClick">
    <template #calendarEvent="data">
      <div
        v-if="data.isMultiDay"
        class="mds-custom-label mds-custom-label-long"
        :style="{ background: data.original.color }"
      >
        <div class="mds-custom-label-title">{{ data.original.title }}</div>
      </div>
      <div v-else class="mds-custom-label" :style="{ background: data.original.color }">
        <div class="mds-custom-label-time">{{ data.start }}</div>
        <div class="mds-custom-label-title">{{ data.original.title }}</div>
      </div>
    </template>
  </MbscEventcalendar>
  <MbscToast :message="toastMessage" :isOpen="isToastOpen" @close="handleToastClose" />
</template>

<style>
.mds-custom-label {
  display: flex;
  position: absolute;
  inset: 0;
  overflow: hidden;
  border-radius: 4px;
}

.mbsc-calendar-label-hover .mds-custom-label {
  opacity: 0.8;
}

.mds-custom-label-long {
  border: solid rgba(0, 0, 0, 0.55);
  border-width: 0 8px;
  font-weight: 600;
}

.mds-custom-label-time {
  padding: 0 4px;
  color: #fff;
  background: rgba(0, 0, 0, 0.55);
}

.mds-custom-label-title {
  flex: 1;
  padding: 0 5px;
  overflow: hidden;
  text-overflow: ellipsis;
  font-size: 12px;
  color: #000;
  background: rgba(255, 255, 255, 0.55);
}

@media (max-width: 767px) {
  .mds-custom-label-time {
    font-size: 0;
  }
}
</style>
