<script setup lang="ts">
import { MbscEventcalendar, MbscToast, setOptions /* localeImport */ } from '@mobiscroll/vue'
import type {
  MbscCalendarColor,
  MbscCalendarEvent,
  MbscCellHoverEvent,
  MbscEventcalendarView,
  MbscEventCreateEvent,
  MbscEventDeleteEvent,
  MbscEventDragEvent,
  MbscEventUpdateEvent,
  MbscNewEventData,
  MbscPageLoadingEvent,
  MbscResource
} from '@mobiscroll/vue'
import { computed, ref } from 'vue'

setOptions({
  // locale,
  // theme
})

interface Shift {
  startHour: number
  endHour: number
  title: string
  color: string
  nextDay?: boolean
}

const morningColor = '#4a8c4d'
const afternoonColor = '#f87c6b'
const nightColor = '#8567AD'

const shifts = {
  morning: { startHour: 6, endHour: 14, title: 'Morning Shift', color: morningColor },
  afternoon: { startHour: 14, endHour: 22, title: 'Afternoon Shift', color: afternoonColor },
  night: { startHour: 22, endHour: 6, nextDay: true, title: 'Night Shift', color: nightColor }
}

const getShiftByHour = (hour: number): Shift => {
  if (hour >= 6 && hour < 14) {
    return shifts.morning
  }
  if (hour >= 14 && hour < 22) {
    return shifts.afternoon
  }
  if (hour >= 22 || hour < 6) {
    return shifts.night
  }
  return shifts.afternoon
}

const calculateStart = (start: Date | string) => {
  const d = new Date(start)
  const originalHour = d.getHours()
  const shift = getShiftByHour(originalHour)
  d.setHours(shift.startHour, 0, 0, 0)
  if (shift.startHour === 22 && originalHour < 6) {
    d.setDate(d.getDate() - 1)
  }
  return d
}

const calculateEnd = (start: Date | string) => {
  const d = new Date(start)
  const startHour = d.getHours()
  const shift = getShiftByHour(d.getHours())
  d.setHours(shift.endHour, 0, 0, 0)
  if (shift.nextDay && startHour === 22) {
    d.setDate(d.getDate() + 1)
  }
  return d
}

const getTitle = (startHours: number) => getShiftByHour(startHours).title

const getColor = (startHours: number) => getShiftByHour(startHours).color

// Crews working the morning, afternoon and night shift, rotating every 3 days
const crewRotations: string[][] = [
  ['A', 'B', 'C'],
  ['C', 'A', 'B'],
  ['B', 'C', 'A']
]

// Returns the midnight of the day column a time belongs to, since the columns run from 06:00 to 06:00
const getShiftDay = (date: Date | string | number) => {
  const day = new Date(date)
  if (day.getHours() < 6) {
    day.setDate(day.getDate() - 1)
  }
  day.setHours(0, 0, 0, 0)
  return day
}

const getMidnight = (date: Date) => {
  const day = new Date(date)
  day.setHours(0, 0, 0, 0)
  return day
}

const generateShifts = (day: Date): MbscCalendarEvent[] => {
  const dayNr = Math.floor(Date.UTC(day.getFullYear(), day.getMonth(), day.getDate()) / 864e5)
  const crews = crewRotations[Math.floor(dayNr / 3) % 3]
  return (['morning', 'afternoon', 'night'] as const).map((key, i) => {
    const start = new Date(day)
    start.setHours(shifts[key].startHour, 0, 0, 0)
    return {
      id: key + '-' + day.toISOString(),
      resource: crews[i],
      title: shifts[key].title,
      start: start,
      end: calculateEnd(start),
      color: shifts[key].color
    }
  })
}

const resources: MbscResource[] = [
  { id: 'A', name: 'Crew A' },
  { id: 'B', name: 'Crew B' },
  { id: 'C', name: 'Crew C' }
]

const view: MbscEventcalendarView = {
  scheduler: {
    type: 'week',
    allDay: false,
    startTime: '06:00',
    endTime: '06:00+1',
    timeCellStep: 120,
    timeLabelStep: 120
  }
}

const draggedEventStart = ref<Date | null | undefined>(null)
const draggedEventEnd = ref<Date | null | undefined>(null)
const draggedEventResource = ref<string | number | (string | number)[] | null | undefined>(null)
const availableSlotOnHover = ref<MbscCalendarColor | null>(null)
const isToastOpen = ref<boolean>(false)
const toastMessage = ref<string>('')
const myEvents = ref<MbscCalendarEvent[]>([])
const visibleDays = ref<{ firstDay: Date; lastDay: Date } | null>(null)
const generatedDays: Record<string, boolean> = {}

// Collects the crews without a shift on the visible days and highlights their columns in red
const missingShifts = computed(() => {
  const crewsWithoutShift: Record<string, boolean> = {}
  const colors: MbscCalendarColor[] = []
  if (visibleDays.value) {
    const covered: Record<string, boolean> = {}
    myEvents.value.forEach((event) => {
      covered[String(event.resource) + getShiftDay(event.start as Date).toISOString()] = true
    })
    for (
      const day = new Date(visibleDays.value.firstDay);
      day < visibleDays.value.lastDay;
      day.setDate(day.getDate() + 1)
    ) {
      for (const resource of resources) {
        const key = resource.id + day.toISOString()
        if (!covered[key]) {
          const colorStart = new Date(day)
          colorStart.setHours(6, 0, 0, 0)
          const colorEnd = new Date(colorStart)
          colorEnd.setDate(colorEnd.getDate() + 1)
          crewsWithoutShift[key] = true
          colors.push({
            start: colorStart,
            end: colorEnd,
            background: '#ffdbd280',
            resource: resource.id
          })
        }
      }
    }
  }
  return { crewsWithoutShift, colors }
})

const colors = computed(() =>
  availableSlotOnHover.value
    ? [...missingShifts.value.colors, availableSlotOnHover.value]
    : missingShifts.value.colors
)

// Generates the sample shifts for the visible days that were not visited before
const handlePageLoading = (args: MbscPageLoadingEvent) => {
  setTimeout(() => {
    const firstDay = getMidnight(args.firstDay)
    const lastDay = getMidnight(args.lastDay)
    const newShifts: MbscCalendarEvent[] = []
    for (const day = new Date(firstDay); day < lastDay; day.setDate(day.getDate() + 1)) {
      const key = day.toISOString()
      if (!generatedDays[key]) {
        generatedDays[key] = true
        newShifts.push(...generateShifts(day))
      }
    }
    if (newShifts.length) {
      myEvents.value = [...myEvents.value, ...newShifts]
    }
    visibleDays.value = { firstDay, lastDay }
  })
}

const getAvailableSlots = (resourceId: string, dayStart: Date) => {
  const dayEnd = new Date(dayStart)
  dayEnd.setDate(dayEnd.getDate() + 1)
  dayEnd.setHours(6, 0, 0, 0)
  const dayEvents = myEvents.value.filter((e) => {
    const eStart = new Date(e.start! as string | number | Date)
    return eStart >= dayStart && eStart < dayEnd
  })
  const slots = { morning: true, afternoon: true, night: true }
  dayEvents.forEach((e) => {
    if (e.resource === resourceId) {
      slots.morning = slots.afternoon = slots.night = false
    } else {
      const startHour = new Date(e.start! as string | number | Date).getHours()
      if (startHour === 6) {
        slots.morning = false
      } else if (startHour === 14) {
        slots.afternoon = false
      } else if (startHour === 22) {
        slots.night = false
      }
    }
  })
  return slots
}

const handleCellHoverIn = (args: MbscCellHoverEvent) => {
  const shift = getShiftByHour(new Date(args.date).getHours())
  const dayStart = getShiftDay(args.date)
  dayStart.setHours(6, 0, 0, 0)
  const availableSlots = getAvailableSlots(String(args.resource.id), dayStart)
  const slotKey = Object.keys(availableSlots).find(
    (key) => (availableSlots as any)[key] && (shifts as any)[key].startHour === shift.startHour
  )
  if (slotKey) {
    const startTime = new Date(dayStart)
    startTime.setHours((shifts as any)[slotKey].startHour, 0, 0, 0)
    availableSlotOnHover.value = {
      background: '#c1ffe180',
      cssClass: 'available-slot mbsc-font-icon mbsc-icon-plus',
      start: new Date(+startTime + 1),
      end: new Date(+startTime + 8 * 60 * 60 * 1000 - 1),
      resource: String(args.resource.id)
    }
  } else {
    availableSlotOnHover.value = null
  }
}

const handleCellHoverOut = () => {
  availableSlotOnHover.value = null
}

const handleEventCreate = (args: MbscEventCreateEvent) => {
  const event = { ...args.event, id: Date.now() }
  const dayStart = new Date(event.start! as string | number | Date)
  dayStart.setHours(6, 0, 0, 0)
  const dayEnd = new Date(dayStart)
  dayEnd.setDate(dayEnd.getDate() + 1)
  dayEnd.setHours(6, 0, 0, 0)
  const dayEvents = myEvents.value.filter((e) => {
    const eStart = new Date(e.start! as string | number | Date)
    return eStart >= dayStart && eStart < dayEnd
  })
  const conflict = dayEvents.find(
    (ev) =>
      ev.resource === event.resource ||
      +new Date(ev.start! as string | number | Date) ===
        +new Date(event.start! as string | number | Date)
  )
  if (conflict) {
    toastMessage.value = 'Already assigned'
    isToastOpen.value = true
    return false
  }
  availableSlotOnHover.value = null
  myEvents.value = [...myEvents.value, event]
}

const handleEventDelete = (args: MbscEventDeleteEvent) => {
  myEvents.value = myEvents.value.filter((e) => e.id !== args.event.id)
  toastMessage.value = args.event.title + ' deleted'
  isToastOpen.value = true
}

const handleEventDragStart = (args: MbscEventDragEvent) => {
  draggedEventStart.value = args.event.start
    ? new Date(args.event.start! as string | number | Date)
    : null
  draggedEventEnd.value = args.event.end
    ? new Date(args.event.end! as string | number | Date)
    : null
  draggedEventResource.value = args.event.resource
}

const handleEventUpdateFailed = () => {
  toastMessage.value = 'Already assigned'
  isToastOpen.value = true
}

const handleEventUpdate = (args: MbscEventUpdateEvent) => {
  const event = args.event
  const dayStart = new Date(event.start! as string | number | Date)
  dayStart.setHours(6, 0, 0, 0)
  const dragStartDay = new Date(draggedEventStart.value!)
  dragStartDay.setHours(6, 0, 0, 0)
  if (+dayStart !== +dragStartDay) {
    return false
  }

  const dayEnd = new Date(dayStart)
  dayEnd.setDate(dayEnd.getDate() + 1)
  dayEnd.setHours(6, 0, 0, 0)
  const dayEvents = myEvents.value.filter((e) => {
    const eStart = new Date(e.start! as string | number | Date)
    return eStart >= dayStart && eStart < dayEnd
  })
  const conflicts = dayEvents.filter(
    (ev) =>
      ev.id !== event.id &&
      (ev.resource === event.resource ||
        +new Date(ev.start! as string | number | Date) ===
          +new Date(event.start! as string | number | Date))
  )
  const evStart = new Date(event.start! as string | number | Date)
  event.title = getTitle(evStart.getHours())
  event.color = getColor(evStart.getHours())

  if (conflicts.length) {
    let shouldReturn = false
    conflicts.forEach((sh, i) => {
      if (sh.resource === event.resource) {
        if (+event.start! === +new Date(sh.start! as string | number | Date)) {
          shouldReturn = true
        }
        conflicts[i] = { ...sh, resource: draggedEventResource.value as string }
      } else {
        const start = new Date(draggedEventStart.value!)
        conflicts[i] = {
          ...sh,
          start: draggedEventStart.value as Date,
          end: draggedEventEnd.value as Date,
          title: getTitle(start.getHours()),
          color: getColor(start.getHours())
        }
      }
    })
    if (shouldReturn) {
      return false
    }
    myEvents.value = myEvents.value.map((e) => {
      const updated = [...conflicts, event].find((u) => u.id === e.id)
      return updated || e
    })
  } else {
    if (dayEvents.some((ev) => ev.id === event.id)) {
      myEvents.value = myEvents.value.map((e) => (e.id === event.id ? event : e))
    }
  }

  draggedEventStart.value = null
  draggedEventEnd.value = null
  draggedEventResource.value = null
}

const extendDefaultEvent = (args: MbscNewEventData) => {
  const start = new Date(args.start! as string | number | Date)
  const newStart = calculateStart(start)
  const newEnd = calculateEnd(start)
  const title = getTitle(newStart.getHours())
  const color = getColor(newStart.getHours())
  return {
    title: title,
    start: newStart,
    end: newEnd,
    color: color
  }
}

const handleToastClose = () => {
  isToastOpen.value = false
}

// Workaround for TypeScript error
// eslint-disable-next-line @typescript-eslint/no-unused-vars
const day = new Date()
</script>

<template>
  <div>
    <MbscEventcalendar
      cssClass="mds-24-hour-manufacturing-calendar"
      :data="myEvents"
      :colors="colors"
      :dragToMove="true"
      :dragToCreate="false"
      :clickToCreate="'single'"
      :dragToResize="false"
      :dragTimeStep="480"
      :dragTimeStepBase="'viewStart'"
      :eventDelete="true"
      :eventOverlap="false"
      :extendDefaultEvent="extendDefaultEvent"
      @cellHoverIn="handleCellHoverIn"
      @cellHoverOut="handleCellHoverOut"
      @eventCreate="handleEventCreate"
      @eventDelete="handleEventDelete"
      @eventDragStart="handleEventDragStart"
      @eventUpdateFailed="handleEventUpdateFailed"
      @eventUpdate="handleEventUpdate"
      @page-loading="handlePageLoading"
      :groupBy="'date'"
      :resources="resources"
      :view="view"
    >
      <template #resource="resource, day">
        <div
          :style="
            missingShifts.crewsWithoutShift[resource.id + day.toISOString()]
              ? { color: '#53000080', background: '#ffdbd280', margin: '-0.5em', padding: '0.5em' }
              : {}
          "
        >
          {{ resource.name }}
        </div>
      </template>
    </MbscEventcalendar>
    <MbscToast :isOpen="isToastOpen" :message="toastMessage" @close="handleToastClose" />
  </div>
</template>

<style>
.mds-24-hour-manufacturing-calendar .mbsc-schedule-events {
  left: 0;
  right: 0;
}

.mds-24-hour-manufacturing-calendar .mbsc-schedule-time-wrapper {
  height: 2.5em;
}

.mds-24-hour-manufacturing-calendar .mbsc-schedule-item {
  height: 2.5em;
}

.mds-24-hour-manufacturing-calendar .mbsc-schedule-color.available-slot {
  z-index: auto;
}

.mds-24-hour-manufacturing-calendar .mbsc-schedule-color.available-slot .mbsc-schedule-color-text {
  position: absolute;
  z-index: 1;
  pointer-events: none;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 35px;
  height: 35px;
  border: none;
  border-radius: 50%;
  background: linear-gradient(135deg, #33333380, #00000080);
  box-sizing: border-box;
}

.mds-24-hour-manufacturing-calendar .mbsc-schedule-color.available-slot.mbsc-font-icon:before {
  position: absolute;
  z-index: 2;
  pointer-events: none;
  top: 50%;
  left: 50%;
  color: #e0fff0;
  font-size: 12px;
  opacity: 0.8;
  transform: translate(-50%, -50%);
}
</style>
