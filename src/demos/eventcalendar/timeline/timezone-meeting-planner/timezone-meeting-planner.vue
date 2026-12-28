<script setup lang="ts">
import {
  dayjsTimezone,
  MbscCalendarNav,
  MbscCalendarNext,
  MbscCalendarPrev,
  MbscCalendarToday,
  MbscConfirm,
  MbscEventcalendar,
  MbscToast,
  setOptions /* localeImport */
} from '@mobiscroll/vue'
import type {
  MbscCalendarEvent,
  MbscCalendarInvalid,
  MbscEventcalendarView,
  MbscEventCreatedEvent,
  MbscEventCreateFailedEvent,
  MbscEventDeletedEvent,
  MbscEventUpdatedEvent,
  MbscEventUpdateFailedEvent,
  MbscPageLoadedEvent,
  MbscResource
} from '@mobiscroll/vue'
import dayjs from 'dayjs'
import timezone from 'dayjs/plugin/timezone'
import utc from 'dayjs/plugin/utc'
import { ref } from 'vue'
import { dyndatetime } from '../../../../dyndatetime'

dayjs.extend(utc)
dayjs.extend(timezone)
dayjsTimezone.dayjs = dayjs

setOptions({
  // locale,
  // theme
})

const myEvents = ref<MbscCalendarEvent[]>([
  {
    start: dyndatetime('y,m,d,13'),
    end: dyndatetime('y,m,d,15'),
    title: 'General orientation',
    color: '#76c96a',
    resource: [1, 2, 3, 4, 5, 6]
  }
])

const myResources: MbscResource[] = [
  {
    id: 1,
    name: 'Keila Delores',
    timezone: 'utc',
    city: 'UTC',
    img: 'https://img.mobiscroll.com/demos/f1.png',
    organizer: true
  },
  {
    id: 2,
    name: 'Gene Cortez',
    timezone: 'America/Chicago',
    city: 'Chicago',
    img: 'https://img.mobiscroll.com/demos/m1.png'
  },
  {
    id: 3,
    name: 'Paula Bush',
    timezone: 'America/New_York',
    city: 'New York',
    img: 'https://img.mobiscroll.com/demos/f2.png'
  },
  {
    id: 4,
    name: 'Pete Nichols',
    timezone: 'Europe/London',
    city: 'London',
    img: 'https://img.mobiscroll.com/demos/m2.png'
  },
  {
    id: 5,
    name: 'Jean Pearson',
    timezone: 'Europe/Berlin',
    city: 'Berlin',
    img: 'https://img.mobiscroll.com/demos/m3.png'
  },
  {
    id: 6,
    name: 'Thelma Cain',
    timezone: 'Europe/Bucharest',
    city: 'Bucharest',
    img: 'https://img.mobiscroll.com/demos/f3.png'
  }
]

const timeOffColor = '#ffbaba4d'
const offsets: Record<string, number> = {}

const myInvalid = ref<MbscCalendarInvalid[]>([])

let loadedStart = 0

const myView: MbscEventcalendarView = {
  timeline: {
    type: 'week',
    timeLabelStep: 1440
  }
}

const toastMessage = ref<string>('')
const isToastOpen = ref<boolean>(false)
const isConfirmOpen = ref<boolean>(false)
const confirmCallback = ref<any>(null)

function createUpdateEvent(event: MbscCalendarEvent, isNew: boolean) {
  confirmCallback.value = function (res: any) {
    if (res) {
      if (isNew) {
        myEvents.value = [...myEvents.value, event]
      } else {
        const index = myEvents.value.findIndex((x) => x.id === event.id)
        const newEventList = [...myEvents.value]

        newEventList.splice(index, 1, event)
        myEvents.value = newEventList
      }

      toastMessage.value = isNew ? 'Event created' : 'Event updated'
      isToastOpen.value = true
    }
  }
  isConfirmOpen.value = true
}

// The calendar dates hold the wall-clock time of the display time zone, which is UTC
function getUtcTime(date: Date) {
  return Date.UTC(
    date.getFullYear(),
    date.getMonth(),
    date.getDate(),
    date.getHours(),
    date.getMinutes()
  )
}

// The time in the resource's time zone, with the offset applied in UTC mode.
// A local date cannot hold the hour that the browser's own daylight saving change skips.
// The offsets are cached, the time zone conversion is slow and the cells are rendered often.
function getLocalTime(time: number, timezone: string) {
  const key = timezone + time

  if (offsets[key] === undefined) {
    offsets[key] = dayjs(time).tz(timezone).utcOffset()
  }
  return dayjs.utc(time).add(offsets[key], 'minute')
}

function getHourText(date: Date, timezone: string) {
  return getLocalTime(getUtcTime(date), timezone).format('h A')
}

// The cell background shows the working, flex and time off hours of the resource.
// Painting them in the cell is much faster than passing them in the colors option.
function getCellColor(date: Date, timezone: string) {
  return getHourColor(getLocalTime(getUtcTime(date), timezone).hour())
}

function getHourColor(hour: number) {
  if (hour < 6 || hour >= 22) {
    return timeOffColor
  }
  if (hour < 8 || hour >= 18) {
    return '#a5ceff4d' // Flex hours
  }
  return '#f7f7bb4d' // Working hours
}

// The time off hours of the displayed range, as invalids.
// They use the same hour colors as the cells, so the time off cells always match the closed hours.
function getTimeOff(resources: MbscResource[], start: number, end: number) {
  const invalid: MbscCalendarInvalid[] = []

  for (const resource of resources) {
    let rangeStart: number | null = null

    // Check every displayed hour in the resource's own time zone
    for (let time = start; time <= end; time += 3600000) {
      const isOff =
        time < end && getHourColor(getLocalTime(time, resource.timezone).hour()) === timeOffColor

      if (isOff && rangeStart === null) {
        rangeStart = time
      } else if (!isOff && rangeStart !== null) {
        invalid.push({
          start: new Date(rangeStart),
          end: new Date(time),
          resource: resource.id
        })
        rangeStart = null
      }
    }
  }
  return invalid
}

function handlePageLoaded(args: MbscPageLoadedEvent) {
  const start = getUtcTime(args.firstDay)
  const end = getUtcTime(args.lastDay)

  // Update only when the displayed week changes, new options would trigger another page load
  if (start !== loadedStart) {
    loadedStart = start
    myInvalid.value = getTimeOff(myResources, start, end)
  }
}

function myDefaultEvent() {
  return { color: '#76c96a', resource: [1, 2, 3, 4, 5, 6] }
}

function handleEventCreated(args: MbscEventCreatedEvent) {
  myEvents.value = [...myEvents.value, args.event]
  toastMessage.value = 'Event created'
  isToastOpen.value = true
}
function handleEventUpdated(args: MbscEventUpdatedEvent) {
  const index = myEvents.value.findIndex((x) => x.id === args.event.id)
  const newEventList = [...myEvents.value]

  newEventList.splice(index, 1, args.event)
  myEvents.value = newEventList
  toastMessage.value = 'Event updated'
  isToastOpen.value = true
}

function handleEventDeleted(args: MbscEventDeletedEvent) {
  myEvents.value = myEvents.value.filter((item) => item.id !== args.event.id)
}

function handleEventCreateFailed(args: MbscEventCreateFailedEvent) {
  createUpdateEvent(args.event, true)
}

function handleEventUpdateFailed(args: MbscEventUpdateFailedEvent) {
  createUpdateEvent(args.event, false)
}

function getTitleTime(data: any) {
  const timezone = data.currentResource.timezone

  return (
    getLocalTime(getUtcTime(data.startDate), timezone).format('hh:mm A') +
    ' - ' +
    getLocalTime(getUtcTime(data.endDate), timezone).format('hh:mm A')
  )
}

function handleToastClose() {
  isToastOpen.value = false
}

function handleConfirmClose(result: boolean) {
  confirmCallback.value(result)
  isConfirmOpen.value = false
}
</script>

<template>
  <MbscEventcalendar
    dataTimezone="utc"
    displayTimezone="utc"
    cssClass="mds-meeting-planner"
    :timezonePlugin="dayjsTimezone"
    :clickToCreate="true"
    :dragToCreate="true"
    :dragToMove="true"
    :dragToResize="true"
    :dragTimeStep="60"
    :view="myView"
    :data="myEvents"
    :resources="myResources"
    :invalid="myInvalid"
    :extendDefaultEvent="myDefaultEvent"
    @page-loaded="handlePageLoaded"
    @event-created="handleEventCreated"
    @event-updated="handleEventUpdated"
    @event-deleted="handleEventDeleted"
    @event-create-failed="handleEventCreateFailed"
    @event-update-failed="handleEventUpdateFailed"
  >
    <template #header>
      <MbscCalendarNav />
      <div class="mds-meeting-planner-header">
        <div class="mds-meeting-planner-zone mds-meeting-planner-work">working hours</div>
        <div class="mds-meeting-planner-zone mds-meeting-planner-flex">flex hours</div>
        <div class="mds-meeting-planner-zone mds-meeting-planner-off">time off</div>
        <MbscCalendarPrev />
        <MbscCalendarToday />
        <MbscCalendarNext />
      </div>
    </template>
    <template #resource="resource">
      <div class="mds-meeting-participant-cont">
        <div class="mds-meeting-participant-name">{{ resource.name }}</div>
        <div>
          <span v-if="resource.organizer">Organizer </span>
          <span class="mds-meeting-participant-offset">{{ resource.city }}</span>
        </div>
        <img class="mds-meeting-participant-avatar" :src="resource.img" />
      </div>
    </template>
    <template #timelineEventContent="event">
      <div class="mds-meeting-planner-title">{{ event.title }}</div>
      <div class="mds-meeting-planner-time">{{ getTitleTime(event) }}</div>
    </template>
    <template #cell="args">
      <div
        class="mds-meeting-planner-time-slot mbsc-flex mbsc-justify-content-center"
        :style="{ background: getCellColor(args.date, args.resource.timezone) }"
      >
        <div class="mds-meeting-planner-hour">
          {{ getHourText(args.date, args.resource.timezone) }}
        </div>
      </div>
    </template>
  </MbscEventcalendar>
  <MbscToast :message="toastMessage" :isOpen="isToastOpen" @close="handleToastClose" />
  <MbscConfirm
    title="Are you sure you want to proceed?"
    message="It looks like someone from the team won't be able to join the meeting."
    okText="Yes"
    cancelText="No"
    :isOpen="isConfirmOpen"
    @close="handleConfirmClose"
  />
</template>

<style>
/* The event content shows the times in the resource's time zone, so the original times are hidden */
.mds-meeting-planner .mbsc-schedule-event-range {
  display: none;
}

/* The iOS and Windows themes tint the event background with transparency, a solid base keeps the hour labels from showing through */
.mds-meeting-planner .mbsc-ios.mbsc-schedule-event-background,
.mds-meeting-planner .mbsc-windows.mbsc-schedule-event-background {
  background: var(--mbsc-eventcalendar-bg-color);
}

.mds-meeting-planner .mbsc-schedule-event-bar {
  z-index: 1;
}

.mds-meeting-planner-time {
  font-weight: normal;
  font-size: 10px;
  opacity: 0.7;
}

.mds-meeting-planner-title,
.mds-meeting-planner-time {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.mds-meeting-planner-header {
  display: flex;
  align-items: center;
  margin-left: auto;
}

.mds-meeting-planner-zone {
  font-size: 12px;
  padding: 3px 6px;
  margin: 0 5px;
  border-radius: 16px;
  color: #888;
}

.mds-meeting-planner-work {
  background: #f7f7bb4d;
}

.mds-meeting-planner-flex {
  background: #a5ceff4d;
}

.mds-meeting-planner-off {
  background: #ffbaba4d;
}

.mds-meeting-participant-cont {
  position: relative;
  padding-left: 50px;
  max-height: 40px;
  line-height: 20px;
}

.mds-meeting-participant-avatar {
  position: absolute;
  max-height: 40px;
  max-width: 40px;
  top: 18px;
  -webkit-transform: translate(-50%, -50%);
  transform: translate(-50%, -50%);
  left: 20px;
}

.mds-meeting-participant-name {
  font-size: 16px;
}

.mds-meeting-participant-offset {
  font-weight: normal;
  font-size: 12px;
  opacity: 0.6;
}

.mds-meeting-planner-time-slot {
  font-size: 12px;
  line-height: 50px;
  height: 100%;
  pointer-events: none;
}

.mds-meeting-planner-hour {
  opacity: 0.7;
}
</style>
