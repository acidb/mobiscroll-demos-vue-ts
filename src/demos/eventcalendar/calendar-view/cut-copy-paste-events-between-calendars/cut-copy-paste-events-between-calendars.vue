<script setup lang="ts">
import {
  MbscEventcalendar,
  MbscPage,
  MbscSegmented,
  MbscSegmentedGroup,
  MbscSelect,
  MbscSnackbar,
  MbscToast,
  setOptions /* localeImport */
} from '@mobiscroll/vue'
import type {
  MbscCalendarEvent,
  MbscCellClickEvent,
  MbscEventcalendarView,
  MbscEventClickEvent,
  MbscEventCreatedEvent,
  MbscEventDeletedEvent,
  MbscEventUpdatedEvent,
  MbscPageLoadingEvent,
  MbscSelectedEventsChangeEvent
} from '@mobiscroll/vue'
import { type Ref, ref } from 'vue'
import { dyndatetime } from '../../../../dyndatetime'

setOptions({
  // locale,
  // theme
})

interface EventChange {
  source: Ref<MbscCalendarEvent[]>
  removed: MbscCalendarEvent[]
  target: Ref<MbscCalendarEvent[]>
  added: MbscCalendarEvent[]
}

const today: Date = new Date()

const defaultMenuData = [
  { text: 'Copy', value: 'c' },
  { text: 'Cut', value: 'x' },
  { text: 'Paste', value: 'v' },
  { text: 'Delete', value: 'delete' }
]

const disabledMenu = [
  { text: 'Copy', value: 'c', disabled: true },
  { text: 'Cut', value: 'x', disabled: true },
  { text: 'Paste', value: 'v' },
  { text: 'Delete', value: 'delete', disabled: true }
]

const firstEvents = ref<MbscCalendarEvent[]>([
  {
    start: dyndatetime('y,m,2,9'),
    end: dyndatetime('y,m,6,18'),
    title: 'Business of Software Conference',
    color: '#ff6d42'
  },
  {
    start: dyndatetime('y,m,10,7'),
    end: dyndatetime('y,m,10,8'),
    title: 'Green box to post office',
    color: '#6e7f29'
  },
  {
    start: dyndatetime('y,m,15,9,30'),
    end: dyndatetime('y,m,15,10,30'),
    title: 'Product team mtg.',
    color: '#f67944'
  },
  {
    start: dyndatetime('y,m,23,11,0'),
    end: dyndatetime('y,m,23,11,45'),
    title: 'Stakeholder mtg.',
    color: '#a144f6'
  },
  {
    start: dyndatetime('y,m,28,13,0'),
    end: dyndatetime('y,m,28,13,45'),
    title: "Lunch @ Butcher's",
    color: '#00aabb'
  }
])

const secondEvents = ref<MbscCalendarEvent[]>([
  {
    start: dyndatetime('y,m,4,8,45'),
    end: dyndatetime('y,m,4,10'),
    title: 'Quick mtg. with Martin',
    color: '#de3d83'
  },
  {
    start: dyndatetime('y,m,8,15,0'),
    end: dyndatetime('y,m,8,16,0'),
    title: 'General orientation',
    color: '#a71111'
  },
  {
    start: dyndatetime('y,m,10,13'),
    end: dyndatetime('y,m,14,21'),
    title: 'Friends binge marathon',
    color: '#7bde83'
  },
  {
    start: dyndatetime('y,m,23,8'),
    end: dyndatetime('y,m,27,9'),
    title: 'Product team mtg.',
    color: '#913aa7'
  }
])

const myView: MbscEventcalendarView = {
  calendar: { labels: 'all' }
}
const menuData = ref(defaultMenuData)
const selectValue = ref<string>('')
const menuAnchor = ref<any>(null)
const activeCalendar = ref<string>('first')
const cutCalendar = ref<string>('first')
const toDate = ref<Date>(today)
const firstToDate = ref<Date>(today)
const secondToDate = ref<Date>(today)
const originDate = ref<Date>(today)
const isMenuOpen = ref<boolean>(false)
const selectedEvents = ref<MbscCalendarEvent[]>([])
const action = ref<string>('')
const snackbarMessage = ref<string>('')
const snackbarButton = {
  action: () => {
    undoChange(snackbarChange)
  },
  text: 'Undo'
}
const isSnackbarOpen = ref<boolean>(false)
const toastMessage = ref<any>(null)
const isToastOpen = ref<boolean>(false)
const dummyElm = ref<any>(null)
const menuElm = ref<any>(null)
const firstSelectedEvents = ref<MbscCalendarEvent[]>([])
const secondSelectedEvents = ref<MbscCalendarEvent[]>([])
let changes: EventChange[] = []
let snackbarChange: EventChange

function monthDiff(d1: Date, d2: Date) {
  return d2.getMonth() - d1.getMonth() + 12 * (d2.getFullYear() - d1.getFullYear())
}

function pasteEvents() {
  const isCut = action.value === 'cut'
  const source = cutCalendar.value === 'first' ? firstEvents : secondEvents
  const target = activeCalendar.value === 'first' ? firstEvents : secondEvents
  const selected = selectedEvents.value
  const isSelected = (ev: MbscCalendarEvent) => selected.some((event) => event.id === ev.id)
  // A cut event can only be pasted while it is still in its calendar
  const events = isCut ? source.value.filter(isSelected) : selected
  if (events.length > 0) {
    const pasted = events.map((event) => {
      const newEvent = Object.assign({}, event)
      const startDate = new Date(event.start as string)
      const endDate = new Date(event.end as string)
      const diff = Math.abs(endDate.getTime() - startDate.getTime())
      const day = startDate.getDate()

      startDate.setMonth(startDate.getMonth() - monthDiff(toDate.value, originDate.value))
      // Use the last day of the month, if it has no such day
      if (startDate.getDate() !== day) {
        startDate.setDate(0)
      }

      newEvent.start = startDate
      newEvent.end = new Date(startDate.getTime() + diff)

      delete newEvent.id

      return newEvent
    })
    const message = 'Event' + (pasted.length === 1 ? '' : 's') + ' pasted'
    const change = { source, removed: isCut ? events : [], target, added: pasted }

    target.value = [...target.value, ...pasted]
    addChange(change)

    if (isCut) {
      source.value = source.value.filter((ev) => !isSelected(ev))
      selectedEvents.value = []
      offerUndo(message, change)
    } else {
      toastMessage.value = message
      isToastOpen.value = true
    }
  }
}

// The selected events that are still in the calendar
function getActiveSelectedEvents() {
  const isFirst = activeCalendar.value === 'first'
  const events = isFirst ? firstEvents.value : secondEvents.value
  const selected = isFirst ? firstSelectedEvents.value : secondSelectedEvents.value
  return events.filter((ev) => selected.some((event) => event.id === ev.id))
}

function removeEvents(deleted: MbscCalendarEvent[]) {
  const events = activeCalendar.value === 'first' ? firstEvents : secondEvents
  const isDeleted = (ev: MbscCalendarEvent) => deleted.some((event) => event.id === ev.id)
  const removed = events.value.filter(isDeleted)
  if (removed.length > 0) {
    const change = { source: events, removed, target: events, added: [] }
    events.value = events.value.filter((ev) => !isDeleted(ev))
    addChange(change)
    offerUndo('Event' + (removed.length === 1 ? '' : 's') + ' deleted', change)
  }
}

function activateAction(type: string) {
  if (selectedEvents.value.length > 0) {
    const act = type == 'copy' ? ' copied' : ' cut'
    originDate.value = toDate.value
    toastMessage.value = 'Event' + (selectedEvents.value.length === 1 ? '' : 's') + act
    isToastOpen.value = true
  }
}

function copyEvents() {
  const events = getActiveSelectedEvents()
  if (events.length > 0) {
    action.value = 'copy'
    // Keep copies, a later move changes the events themselves
    selectedEvents.value = events.map((event) => ({ ...event }))
    activateAction('copy')
  }
}

function cutEvents() {
  const events = getActiveSelectedEvents()
  if (events.length > 0) {
    action.value = 'cut'
    selectedEvents.value = events
    cutCalendar.value = activeCalendar.value
    activateAction('cut')
  }
}

// Remember a change for Undo, and keep the focus in the demo for the next shortcut
function addChange(change: EventChange) {
  changes.push(change)
  dummyElm.value.focus({ preventScroll: true })
}

// Undo the last change, or the one that the snackbar is about
function undoChange(change: EventChange) {
  const index = changes.indexOf(change)
  dummyElm.value.focus({ preventScroll: true })
  if (index !== -1) {
    const { source, removed, target, added } = change
    const isOther = (ev: MbscCalendarEvent) => !added.some((event) => event.id === ev.id)
    target.value = target.value.filter(isOther)
    source.value = [...source.value, ...removed]
    // The added events are gone, forget what happened to them since
    const later = changes.slice(index + 1).filter((ch) => {
      ch.removed = ch.removed.filter(isOther)
      ch.added = ch.added.filter(isOther)
      return ch.removed.length + ch.added.length > 0
    })
    changes = [...changes.slice(0, index), ...later]
    firstSelectedEvents.value = []
    secondSelectedEvents.value = []
    toastMessage.value = 'Event' + ((added.length || removed.length) === 1 ? '' : 's') + ' reverted'
    isToastOpen.value = true
  }
}

function offerUndo(message: string, change: EventChange) {
  snackbarMessage.value = message
  snackbarChange = change
  isSnackbarOpen.value = true
}

function detectAction(key: string) {
  switch (key) {
    case 'delete': // Delete
      removeEvents(getActiveSelectedEvents())
      break
    case 'c': // Copy
      copyEvents()
      break
    case 'x': // Cut
      cutEvents()
      break
    case 'z': // Undo
      undoChange(changes[changes.length - 1])
      break
    case 'v': // Paste
      pasteEvents()
      break
  }
}

function switchCalendar(ev: any) {
  if (ev.target.value === 'first') {
    toDate.value = firstToDate.value
    secondSelectedEvents.value = []
  } else {
    toDate.value = secondToDate.value
    firstSelectedEvents.value = []
  }
}

function handlePageLoading(args: MbscPageLoadingEvent) {
  if (activeCalendar.value === 'first') {
    firstToDate.value = args.month!
  } else {
    secondToDate.value = args.month!
  }
  toDate.value = args.month!
}

function handleCellRightClick(args: MbscCellClickEvent) {
  if (!isMenuOpen.value) {
    args.domEvent.preventDefault()
    menuData.value = disabledMenu
    menuAnchor.value = args.domEvent.target
    isMenuOpen.value = true
  }
}

function handleEventRightClick(args: MbscEventClickEvent) {
  const selected = activeCalendar.value === 'first' ? firstSelectedEvents : secondSelectedEvents
  if (!selected.value.some((event) => event.id === args.event.id)) {
    selected.value = [args.event]
  }
  args.domEvent.preventDefault()
  menuData.value = defaultMenuData
  menuAnchor.value = args.domEvent.target
  isMenuOpen.value = true
}

// Keep the focus in the demo, also after a drop that changes nothing
function handleEventDragEnd() {
  dummyElm.value.focus({ preventScroll: true })
}

function handleEventCreated(args: MbscEventCreatedEvent) {
  const events = activeCalendar.value === 'first' ? firstEvents : secondEvents
  events.value = [...events.value, args.event]
  addChange({ source: events, removed: [], target: events, added: [args.event] })
}

function handleEventUpdated(args: MbscEventUpdatedEvent) {
  const events = activeCalendar.value === 'first' ? firstEvents : secondEvents
  addChange({
    source: events,
    removed: args.eventItems.map((item) => item.oldEvent),
    target: events,
    added: args.eventItems.map((item) => item.event)
  })
}

function handleEventDeleted(args: MbscEventDeletedEvent) {
  removeEvents(args.events!)
}

function handleFirstSelectedEventsChange(args: MbscSelectedEventsChangeEvent) {
  firstSelectedEvents.value = args.events
}

function handleSecondSelectedEventsChange(args: MbscSelectedEventsChangeEvent) {
  secondSelectedEvents.value = args.events
}

function handleSelectChange(args: any) {
  detectAction(args.value)
}

function handleSelectClose() {
  isMenuOpen.value = false
  selectValue.value = ''
}

function handleKeyDown(ev: any) {
  if ((ev.ctrlKey || ev.metaKey) && !ev.shiftKey) {
    detectAction(ev.key)
  }
  if (ev.key === 'Delete') {
    detectAction('delete')
  }
}
</script>

<template>
  <MbscPage @keydown="handleKeyDown($event)">
    <div class="mbsc-flex-col md-copy-cut-paste">
      <div class="mbsc-flex-none">
        <MbscSegmentedGroup v-model="activeCalendar" @change="switchCalendar($event)">
          <MbscSegmented value="first">First calendar</MbscSegmented>
          <MbscSegmented value="second">Second calendar</MbscSegmented>
        </MbscSegmentedGroup>
      </div>
      <div class="mbsc-flex-col mbsc-flex-1-1">
        <div id="demo-copy-cut-paste-first-cont" class="mbsc-flex-1-1 md-copy-cut-paste-cont">
          <MbscEventcalendar
            :data="firstEvents"
            :selectedEvents="firstSelectedEvents"
            :className="activeCalendar === 'second' ? 'md-hide-calendar' : ''"
            :view="myView"
            :clickToCreate="true"
            :dragToCreate="true"
            :dragToMove="true"
            :dragToResize="true"
            :selectMultipleEvents="true"
            @selected-events-change="handleFirstSelectedEventsChange"
            @page-loading="handlePageLoading"
            @cell-right-click="handleCellRightClick"
            @event-right-click="handleEventRightClick"
            @event-drag-end="handleEventDragEnd"
            @event-created="handleEventCreated"
            @event-updated="handleEventUpdated"
            @event-deleted="handleEventDeleted"
          />
        </div>
        <div id="demo-copy-cut-paste-second-cont" class="mbsc-flex-1-1 md-copy-cut-paste-cont">
          <MbscEventcalendar
            :data="secondEvents"
            :selectedEvents="secondSelectedEvents"
            :className="activeCalendar === 'first' ? 'md-hide-calendar' : ''"
            :view="myView"
            :clickToCreate="true"
            :dragToCreate="true"
            :dragToMove="true"
            :dragToResize="true"
            :selectMultipleEvents="true"
            @selected-events-change="handleSecondSelectedEventsChange"
            @page-loading="handlePageLoading"
            @cell-right-click="handleCellRightClick"
            @event-right-click="handleEventRightClick"
            @event-drag-end="handleEventDragEnd"
            @event-created="handleEventCreated"
            @event-updated="handleEventUpdated"
            @event-deleted="handleEventDeleted"
          />
        </div>
        <MbscSelect
          ref="menuElm"
          display="anchored"
          v-model="selectValue"
          :touchUi="false"
          :focusTrap="false"
          :data="menuData"
          :anchor="menuAnchor"
          :buttons="[]"
          :isOpen="isMenuOpen"
          :inputProps="{ type: 'hidden' }"
          @change="handleSelectChange"
          @close="handleSelectClose"
        />
      </div>
    </div>
    <div ref="dummyElm" tabindex="-1"></div>
    <MbscSnackbar
      :message="snackbarMessage"
      :button="snackbarButton"
      :duration="3000"
      :isOpen="isSnackbarOpen"
      @close="isSnackbarOpen = false"
    />
    <MbscToast :message="toastMessage" :isOpen="isToastOpen" @close="isToastOpen = false" />
  </MbscPage>
</template>

<style>
.md-copy-cut-paste .mbsc-segmented {
  width: 300px;
  margin-left: auto;
  margin-right: auto;
}

.md-copy-cut-paste .md-hide-calendar {
  visibility: hidden;
  position: absolute;
  top: 0;
  left: 0;
  bottom: 0;
  right: 0;
}
</style>
