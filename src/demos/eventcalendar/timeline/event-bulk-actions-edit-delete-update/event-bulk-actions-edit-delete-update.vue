<script setup lang="ts">
import {
  formatDate,
  getJson,
  MbscButton,
  MbscConfirm,
  MbscEventcalendar,
  MbscPage,
  MbscSelect,
  MbscToast,
  setOptions /* localeImport */
} from '@mobiscroll/vue'
import type {
  MbscCalendarEvent,
  MbscEventcalendarView,
  MbscEventClickEvent,
  MbscEventCreatedEvent,
  MbscEventUpdateEvent,
  MbscPageLoadingEvent,
  MbscResource,
  MbscSelectedEventsChangeEvent
} from '@mobiscroll/vue'
import { onMounted, ref } from 'vue'

setOptions({
  // locale,
  // theme
})

const myView: MbscEventcalendarView = {
  timeline: {
    type: 'week'
  }
}

const myResources = ref<MbscResource[]>([
  {
    id: 1,
    name: 'Ryan',
    color: '#fdf500'
  },
  {
    id: 2,
    name: 'Kate',
    color: '#ff4600'
  },
  {
    id: 3,
    name: 'John',
    color: '#ff0101'
  },
  {
    id: 4,
    name: 'Mark',
    color: '#239a21'
  },
  {
    id: 5,
    name: 'Sharon',
    color: '#8f1ed6'
  },
  {
    id: 6,
    name: 'Ashley',
    color: '#01adff'
  }
])

const contextMenu = [
  {
    text: 'Update',
    value: 'update'
  },
  {
    text: 'Delete',
    value: 'delete'
  }
]

const myEvents = ref<MbscCalendarEvent[]>([])
const mySelectedEvents = ref<MbscCalendarEvent[]>([])
const selectedEvent = ref<MbscCalendarEvent>()
const eventTitles = ref<string[]>([])
const firstDay = ref<any>(null)
const lastDay = ref<any>(null)
const menuAnchor = ref<any>(null)
const menuOpen = ref<boolean>(false)
const selected = ref<string>('')
const isConfirmOpen = ref<boolean>(false)
const eventsToDelete = ref<MbscCalendarEvent[]>([])
const toastMessage = ref<string>('')
const isToastOpen = ref<boolean>(false)
const calElm = ref<any>()

function getSelectedEventTitles(events: MbscCalendarEvent[]) {
  return events.map((e) => e.title || '')
}

function refreshSelectedEvents(events: MbscCalendarEvent[]) {
  mySelectedEvents.value = events
  eventTitles.value = getSelectedEventTitles(events)
}

function deleteSelectedEvents() {
  const events = selectedEvent.value ? [selectedEvent.value] : mySelectedEvents.value
  if (events.length > 0) {
    eventsToDelete.value = events
    isConfirmOpen.value = true
  }
}

function updateSelectedEvents() {
  const events = selectedEvent.value ? [selectedEvent.value] : mySelectedEvents.value
  if (events.length === 0) {
    return
  }
  const updatedEvents = [...myEvents.value]
  for (const event of events) {
    const index = updatedEvents.findIndex((x) => x.id === event.id)
    if (index === -1) {
      continue
    }
    // Start from the event in the list, not from the selected one
    const updatedEvent = { ...updatedEvents[index] }
    // Handle recurring event occurrence
    if (event.recurring) {
      // Create a new event, with updated color and id
      const newEvent = {
        ...event,
        color: 'orange',
        id: event.id + '_' + formatDate('YYYY-MM-DD', event.start as Date),
        recurring: undefined
      }
      updatedEvents.push(newEvent)
      // Update the original event with a recurring exception
      updatedEvent.recurringException = [
        ...((updatedEvent.recurringException as Date[]) || []),
        event.start as Date
      ]
    } else {
      // Update the event color
      updatedEvent.color = 'orange'
    }
    updatedEvents.splice(index, 1, updatedEvent)
  }
  myEvents.value = updatedEvents
  refreshSelectedEvents([])
  toastMessage.value = "All selected events' color changed to orange"
  isToastOpen.value = true
}

function selectAllEvents() {
  const selectedEvents = calElm.value.instance.getEvents(firstDay.value, lastDay.value)
  refreshSelectedEvents(selectedEvents)
  toastMessage.value = 'All events selected from view'
  isToastOpen.value = true
}

function resetSelection() {
  refreshSelectedEvents([])
  toastMessage.value = 'Selection cleared'
  isToastOpen.value = true
}

function handlePageLoading(args: MbscPageLoadingEvent) {
  setTimeout(() => {
    firstDay.value = args.firstDay
    lastDay.value = args.lastDay
  })
}

function handleSelectedEventsChange(args: MbscSelectedEventsChangeEvent) {
  if (args.events) {
    refreshSelectedEvents(args.events)
  }
}

function handleEventRightClick(args: MbscEventClickEvent) {
  args.domEvent.preventDefault()
  // The days of a repeating event have the same id
  const isSelected = mySelectedEvents.value.some(
    (e) =>
      e.id === args.event.id && +new Date(e.start as Date) === +new Date(args.event.start as Date)
  )
  // The menu acts on the selected events, or on this event if it is not one of them
  selectedEvent.value = isSelected ? undefined : args.event
  menuAnchor.value = args.domEvent.target
  setTimeout(() => {
    menuOpen.value = true
  })
}

function handleEventUpdate(args: MbscEventUpdateEvent) {
  if (args.isDelete) {
    if (!isConfirmOpen.value) {
      deleteSelectedEvents()
    }
    return false
  }
}

function handleEventCreated(args: MbscEventCreatedEvent) {
  myEvents.value = [...myEvents.value, ...args.eventItems.map((item) => item.event)]
}

function handleEventDelete() {
  if (!isConfirmOpen.value) {
    deleteSelectedEvents()
  }
  return false
}

function handleSelectChange(args: any) {
  selected.value = args.value
  if (args.value === 'update') {
    updateSelectedEvents()
  } else if (args.value === 'delete') {
    deleteSelectedEvents()
  }
}

function handleMenuClose() {
  selected.value = ''
  menuOpen.value = false
  selectedEvent.value = undefined
}

function handleConfirmClose(result: boolean) {
  if (result) {
    const updatedEvents = [...myEvents.value]
    for (const event of eventsToDelete.value) {
      const index = updatedEvents.findIndex((x) => x.id === event.id)
      if (index === -1) {
        continue
      }
      // Handle recurring event occurrence
      if (event.recurring) {
        // Update the original event with a recurring exception
        const updatedEvent = { ...updatedEvents[index] }
        updatedEvent.recurringException = [
          ...((updatedEvent.recurringException as Date[]) || []),
          event.start as Date
        ]
        updatedEvents.splice(index, 1, updatedEvent)
      } else {
        // Remove the event
        updatedEvents.splice(index, 1)
      }
    }
    myEvents.value = updatedEvents
    refreshSelectedEvents([])
    toastMessage.value = 'Deleted'
    isToastOpen.value = true
  }
  isConfirmOpen.value = false
}

function handleToastClose() {
  isToastOpen.value = false
}

onMounted(() => {
  getJson('https://node.mobiscroll.com/trial/timeline-events/', (events) => {
    myEvents.value = events
  })

  document.querySelector('.md-bulk-operations')!.addEventListener('keydown', (ev: any) => {
    if (!isConfirmOpen.value && (ev.keyCode === 8 || ev.keyCode === 46)) {
      deleteSelectedEvents()
    }
  })
})
</script>

<template>
  <MbscPage className="md-bulk-operations">
    <div class="mbsc-grid mbsc-no-padding">
      <div class="mbsc-row">
        <div class="mbsc-col-sm-9 mbsc-push-sm-3">
          <MbscEventcalendar
            className="md-bulk-operations-border"
            ref="calElm"
            :data="myEvents"
            :resources="myResources"
            :view="myView"
            :clickToCreate="true"
            :selectMultipleEvents="true"
            :selectedEvents="mySelectedEvents"
            @event-created="handleEventCreated"
            @event-delete="handleEventDelete"
            @event-update="handleEventUpdate"
            @page-loading="handlePageLoading"
            @selected-events-change="handleSelectedEventsChange"
            @event-right-click="handleEventRightClick"
          />
          <MbscSelect
            display="anchored"
            :inputProps="{ type: 'hidden' }"
            :touchUi="false"
            :anchor="menuAnchor"
            :data="contextMenu"
            :value="selected"
            :isOpen="menuOpen"
            @change="handleSelectChange"
            @close="handleMenuClose"
          />
        </div>
        <div class="mbsc-col-sm-3 mbsc-pull-sm-9">
          <div class="mbsc-form-group">
            <div class="mbsc-button-group-block">
              <MbscButton @click="selectAllEvents">Select all from view</MbscButton>
              <MbscButton @click="resetSelection">Reset selection</MbscButton>
              <MbscButton @click="updateSelectedEvents">Update selected</MbscButton>
            </div>
          </div>
          <div class="mbsc-form-group-title">Currently selected</div>
          <div class="mbsc-padding md-selected-event-list">
            <ul>
              <li v-for="(title, index) in eventTitles" :key="index">{{ title }}</li>
            </ul>
          </div>
        </div>
      </div>
    </div>
    <MbscConfirm
      title="Are you sure you want to delete the following events?"
      okText="Delete"
      :message="eventsToDelete.map((e) => e.title).join(', ')"
      :isOpen="isConfirmOpen"
      @close="handleConfirmClose"
    />
    <MbscToast :message="toastMessage" :isOpen="isToastOpen" @close="handleToastClose" />
  </MbscPage>
</template>

<style>
.md-bulk-operations-border {
  border-left: 1px solid #ccc;
}

.md-selected-event-list {
  height: 500px;
  overflow: auto;
  padding-top: 0;
  padding-bottom: 0;
}
</style>
