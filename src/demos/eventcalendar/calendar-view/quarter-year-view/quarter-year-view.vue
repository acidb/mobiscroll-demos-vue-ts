<script setup lang="ts">
import {
  getJson,
  MbscCalendarNav,
  MbscCalendarNext,
  MbscCalendarPrev,
  MbscCalendarToday,
  MbscEventcalendar,
  MbscSegmented,
  MbscSegmentedGroup,
  setOptions /* localeImport */
} from '@mobiscroll/vue'
import type { MbscCalendarEvent, MbscEventcalendarView } from '@mobiscroll/vue'
import { onMounted, ref } from 'vue'

setOptions({
  // locale,
  // theme
})

const myEvents = ref<MbscCalendarEvent[]>([])
const calendarType = ref<string>('quarter')
const calHeight = ref<string>('auto')

const myView = ref<MbscEventcalendarView>({
  calendar: {
    type: 'month',
    size: 3,
    labels: true
  }
})

function changeView() {
  switch (calendarType.value) {
    case 'quarter':
      myView.value = {
        calendar: {
          type: 'month',
          size: 3,
          labels: true
        }
      }
      calHeight.value = 'auto'
      break
    case 'year':
      myView.value = {
        calendar: {
          type: 'year',
          labels: true
        }
      }
      calHeight.value = '100%'
      break
  }
}

onMounted(() => {
  getJson('https://node.mobiscroll.com/trial/events/?vers=5', (events: MbscCalendarEvent[]) => {
    myEvents.value = events
  })
})
</script>

<template>
  <MbscEventcalendar
    :data="myEvents"
    :view="myView"
    :height="calHeight"
    refDate="1970-01-01"
    :dragToCreate="true"
    :dragToMove="true"
    :dragToResize="true"
  >
    <template #header>
      <MbscCalendarNav />
      <div class="quarter-year-header-picker">
        <MbscSegmentedGroup v-model="calendarType" @change="changeView()">
          <MbscSegmented value="quarter">Quarter</MbscSegmented>
          <MbscSegmented value="year">Year</MbscSegmented>
        </MbscSegmentedGroup>
      </div>
      <MbscCalendarPrev />
      <MbscCalendarToday />
      <MbscCalendarNext />
    </template>
  </MbscEventcalendar>
</template>

<style>
.mbsc-calendar .quarter-year-header-picker .mbsc-segmented {
  max-width: 200px;
  margin: 0 auto;
}

.quarter-year-header-picker {
  flex: 1 1 auto;
  min-width: 0;
}
</style>
