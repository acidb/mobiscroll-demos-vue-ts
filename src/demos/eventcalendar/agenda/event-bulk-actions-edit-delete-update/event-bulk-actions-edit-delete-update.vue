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
  MbscEventUpdateEvent,
  MbscSelectChangeEvent,
  MbscSelectedEventsChangeEvent
} from '@mobiscroll/vue'
import { onMounted, ref } from 'vue'

setOptions({
  // locale,
  // theme
})

const calRef = ref<typeof MbscEventcalendar>()
const eventsToDelete = ref<MbscCalendarEvent[]>([])
const menuAction = ref('')
const menuAnchor = ref<HTMLElement>()
const menuOpen = ref(false)
const myEvents = ref<MbscCalendarEvent[]>([])
const isConfirmOpen = ref(false)
const isToastOpen = ref(false)
const selectedEvent = ref<MbscCalendarEvent>()
const selectedEvents = ref<MbscCalendarEvent[]>([])
const toastMessage = ref('')

const myView: MbscEventcalendarView = { agenda: { type: 'month' } }

const menuData = [
  { text: 'Update', value: 'update' },
  { text: 'Delete', value: 'delete' }
]

function updateSelectedEvents() {
  const events = selectedEvent.value ? [selectedEvent.value] : selectedEvents.value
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
  selectedEvents.value = []
  toastMessage.value = "All selected events' color changed to orange"
  isToastOpen.value = true
}

function deleteSelectedEvents() {
  const events = selectedEvent.value ? [selectedEvent.value] : selectedEvents.value
  if (events.length > 0) {
    eventsToDelete.value = events
    isConfirmOpen.value = true
  }
}

function selectAllEvents() {
  selectedEvents.value = calRef.value!.instance.getEvents()
  toastMessage.value = 'All events selected from view'
  isToastOpen.value = true
}

function resetSelection() {
  selectedEvents.value = []
  toastMessage.value = 'Selection cleared'
  isToastOpen.value = true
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
    selectedEvents.value = []
    toastMessage.value = 'Deleted'
    isToastOpen.value = true
  }
  isConfirmOpen.value = false
}

function handleEventUpdate(args: MbscEventUpdateEvent) {
  if (args.isDelete) {
    if (!isConfirmOpen.value) {
      deleteSelectedEvents()
    }
    return false
  }
}

function handleEventDelete() {
  if (!isConfirmOpen.value) {
    deleteSelectedEvents()
  }
  return false
}

function handleEventRightClick(args: MbscEventClickEvent) {
  args.domEvent.preventDefault()
  // The days of a repeating event have the same id
  const isSelected = selectedEvents.value.some(
    (e) =>
      e.id === args.event.id && +new Date(e.start as Date) === +new Date(args.event.start as Date)
  )
  // The menu acts on the selected events, or on this event if it is not one of them
  selectedEvent.value = isSelected ? undefined : args.event
  menuAnchor.value = args.domEvent.target
  menuOpen.value = true
}

function handleSelectedEventsChange(args: MbscSelectedEventsChangeEvent) {
  if (args.events) {
    selectedEvents.value = args.events
  }
}

function handleMenuChange(args: MbscSelectChangeEvent) {
  menuAction.value = args.value
  if (args.value === 'update') {
    updateSelectedEvents()
  } else if (args.value === 'delete') {
    deleteSelectedEvents()
  }
}

function handleMenuClose() {
  menuAction.value = ''
  menuOpen.value = false
  selectedEvent.value = undefined
}

function handleDeleteKey(ev: KeyboardEvent) {
  if (
    !isConfirmOpen.value &&
    (ev.code === 'Delete' || ev.code === 'Backspace' || ev.keyCode === 8 || ev.keyCode === 46)
  ) {
    deleteSelectedEvents()
  }
}

onMounted(() => {
  getJson('https://node.mobiscroll.com/trial/events/?vers=5', (events) => {
    myEvents.value = events
  })
})
</script>

<template>
  <MbscPage cssClass="mds-bulk-actions" @keydown="handleDeleteKey">
    <div class="mbsc-grid mbsc-no-padding">
      <div class="mbsc-row">
        <div class="mds-bulk-actions-calendar mbsc-col-sm-9 mbsc-push-sm-3">
          <MbscEventcalendar
            ref="calRef"
            :data="myEvents"
            :view="myView"
            :selectMultipleEvents="true"
            :selectedEvents="selectedEvents"
            @event-delete="handleEventDelete"
            @event-update="handleEventUpdate"
            @event-right-click="handleEventRightClick"
            @selected-events-change="handleSelectedEventsChange"
          />
          <MbscSelect
            display="anchored"
            :anchor="menuAnchor"
            :data="menuData"
            :isOpen="menuOpen"
            :showInput="false"
            :touchUi="false"
            :value="menuAction"
            @change="handleMenuChange"
            @close="handleMenuClose"
          />
        </div>
        <div class="mbsc-col-sm-3 mbsc-pull-sm-9 mbsc-flex-col">
          <div class="mbsc-button-group-block">
            <MbscButton @click="selectAllEvents">Select all from view</MbscButton>
            <MbscButton @click="resetSelection">Reset selection</MbscButton>
            <MbscButton @click="updateSelectedEvents">Update selected</MbscButton>
          </div>
          <div class="mbsc-form-group-title">Currently selected</div>
          <div class="mds-bulk-actions-event-list mbsc-padding mbsc-flex-1-1">
            <ul>
              <li v-for="(event, index) in selectedEvents" :key="index">{{ event.title }}</li>
            </ul>
          </div>
        </div>
      </div>
    </div>
    <MbscConfirm
      okText="Delete"
      title="Are you sure you want to delete the following events?"
      :isOpen="isConfirmOpen"
      :message="eventsToDelete.map((e) => e.title).join(', ')"
      @close="handleConfirmClose"
    />
    <MbscToast :message="toastMessage" :isOpen="isToastOpen" @close="isToastOpen = false" />
  </MbscPage>
</template>

<style>
.mds-bulk-actions,
.mds-bulk-actions .mbsc-grid,
.mds-bulk-actions .mbsc-row,
.mds-bulk-actions .mbsc-col-sm-9,
.mds-bulk-actions .mbsc-col-sm-3 {
  height: 100%;
}

.mds-bulk-actions-calendar {
  border-left: 1px solid #ccc;
}

.mds-bulk-actions-event-list {
  overflow: auto;
  padding-top: 0;
  padding-bottom: 0;
}
</style>
