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
  MbscPageLoadingEvent,
  MbscSelectedEventsChangeEvent
} from '@mobiscroll/vue'
import { ref } from 'vue'
import { dyndatetime } from '../../../../dyndatetime'

setOptions({
  // locale,
  // theme
})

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
const snackbarButton = { action: undoEvents, text: 'Undo' }
const isSnackbarOpen = ref<boolean>(false)
const toastMessage = ref<any>(null)
const isToastOpen = ref<boolean>(false)
const dummyElm = ref<any>(null)
const menuElm = ref<any>(null)
const firstSelectedEvents = ref<MbscCalendarEvent[]>([])
const secondSelectedEvents = ref<MbscCalendarEvent[]>([])
let lastChange: {
  source: typeof firstEvents
  taken: MbscCalendarEvent[]
  target: typeof firstEvents
  pasted: MbscCalendarEvent[]
} | null = null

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

      startDate.setMonth(startDate.getMonth() - monthDiff(toDate.value, originDate.value))

      newEvent.start = startDate
      newEvent.end = new Date(startDate.getTime() + diff)

      delete newEvent.id

      return newEvent
    })
    const message = 'Event' + (pasted.length === 1 ? '' : 's') + ' pasted'

    target.value = [...target.value, ...pasted]
    lastChange = { source, taken: isCut ? events : [], target, pasted }

    if (isCut) {
      source.value = source.value.filter((ev) => !isSelected(ev))
      selectedEvents.value = []
      snackbarMessage.value = message
      isSnackbarOpen.value = true
    } else {
      toastMessage.value = message
      isToastOpen.value = true
    }
    dummyElm.value.focus()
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
  const taken = events.value.filter(isDeleted)
  if (taken.length > 0) {
    events.value = events.value.filter((ev) => !isDeleted(ev))
    lastChange = { source: events, taken, target: events, pasted: [] }
    snackbarMessage.value = 'Event' + (taken.length === 1 ? '' : 's') + ' deleted'
    isSnackbarOpen.value = true
    dummyElm.value.focus()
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
    selectedEvents.value = events
    activateAction('copy')
  }
}

function cutEvents() {
  const events = getActiveSelectedEvents()
  if (events.length > 0) {
    action.value = 'cut'
    lastChange = null
    selectedEvents.value = events
    cutCalendar.value = activeCalendar.value
    activateAction('cut')
  }
}

// Undo the last delete or paste
function undoEvents() {
  if (lastChange) {
    const { source, taken, target, pasted } = lastChange
    target.value = target.value.filter((ev) => !pasted.some((event) => event.id === ev.id))
    source.value = [...source.value, ...taken]
    if (pasted.length > 0) {
      toastMessage.value = 'Event' + (pasted.length === 1 ? '' : 's') + ' reverted'
      isToastOpen.value = true
    }
    lastChange = null
  }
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
      undoEvents()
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

function handleEventCreated(args: MbscEventCreatedEvent) {
  const events = activeCalendar.value === 'first' ? firstEvents : secondEvents
  events.value = [...events.value, args.event]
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
  if (ev.ctrlKey || ev.metaKey) {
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
            @event-created="handleEventCreated"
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
            @event-created="handleEventCreated"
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
