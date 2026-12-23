<script setup lang="ts">
import { MbscEventcalendar, MbscToast, setOptions /* localeImport */ } from '@mobiscroll/vue'
import type {
  MbscCalendarDayData,
  MbscCalendarEvent,
  MbscEventcalendarView,
  MbscNewEventData
} from '@mobiscroll/vue'
import { ref } from 'vue'
import { dyndatetime } from '../../../../dyndatetime'

setOptions({
  // locale,
  // theme
})

const airBnB = 'https://img.mobiscroll.com/demos/air-bnb-icon.png'
const booking = 'https://img.mobiscroll.com/demos/booking-icon.png'
const makeMyTrip = 'https://img.mobiscroll.com/demos/make-my-trip-icon.png'

const myEvents: MbscCalendarEvent[] = [
  {
    start: dyndatetime('y,m,d-18,12'),
    end: dyndatetime('y,m,d-15,12'),
    icon: airBnB,
    title: 'Mary Smith',
    color: '#fffa61'
  },
  {
    start: dyndatetime('y,m,d-7,12'),
    end: dyndatetime('y,m,d-1,12'),
    title: 'James Johnson',
    icon: airBnB,
    color: '#fffa61'
  },
  {
    start: dyndatetime('y,m,d-12,12'),
    end: dyndatetime('y,m,d-9,12'),
    title: 'Patricia Williams',
    icon: airBnB,
    color: '#fffa61'
  },
  {
    start: dyndatetime('y,m,d+3,12'),
    end: dyndatetime('y,m,d+5,12'),
    title: 'Michael Brown',
    icon: airBnB,
    color: '#fffa61'
  },
  {
    start: dyndatetime('y,m,d+10,12'),
    end: dyndatetime('y,m,d+11,12'),
    title: 'Jennifer Jones',
    icon: booking,
    color: '#ff9999'
  },
  {
    start: dyndatetime('y,m,d,12'),
    end: dyndatetime('y,m,d+3,12'),
    title: 'Robert Garcia',
    icon: booking,
    color: '#ff9999'
  },
  {
    start: dyndatetime('y,m,d+19,12'),
    end: dyndatetime('y,m,d+20,12'),
    title: 'Linda Miller',
    icon: booking,
    color: '#ff9999'
  },
  {
    start: dyndatetime('y,m,d+26,12'),
    end: dyndatetime('y,m,d+27,12'),
    title: 'John Davis',
    icon: booking,
    color: '#ff9999'
  },
  {
    start: dyndatetime('y,m,d-15,12'),
    end: dyndatetime('y,m,d-13,12'),
    title: 'Elizabeth Rodriguez',
    icon: makeMyTrip,
    color: '#a0efaa'
  },
  {
    start: dyndatetime('y,m,d+13,12'),
    end: dyndatetime('y,m,d+15,12'),
    title: 'David Martinez',
    icon: makeMyTrip,
    color: '#a0efaa'
  },
  {
    start: dyndatetime('y,m,d+16,12'),
    end: dyndatetime('y,m,d+18,12'),
    title: 'Barbara Wilson',
    icon: makeMyTrip,
    color: '#a0efaa'
  },
  {
    start: dyndatetime('y,m,d-9,12'),
    end: dyndatetime('y,m,d-8,12'),
    title: 'William Anderson',
    icon: makeMyTrip,
    color: '#a0efaa'
  },
  {
    start: dyndatetime('y,m,d+23,12'),
    end: dyndatetime('y,m,d+26,12'),
    title: 'Susan Taylor',
    icon: makeMyTrip,
    color: '#a0efaa'
  },
  {
    start: dyndatetime('y,m,d+6,12'),
    end: dyndatetime('y,m,d+9,12'),
    title: 'Richard Jackson',
    icon: airBnB,
    color: '#fffa61'
  }
]

const myView: MbscEventcalendarView = {
  calendar: {
    type: 'month',
    eventDisplay: 'exact'
  }
}

const isToastOpen = ref(false)

function customDefaultEvent(args: MbscNewEventData) {
  const start = new Date(args.start.setHours(12))
  const end = new Date(
    args.start.getFullYear(),
    args.start.getMonth(),
    args.start.getDate() + 1,
    12
  )
  return {
    title: 'New reservation',
    start,
    end
  }
}

// A night is booked when a reservation spans the midnight following the given day
function getWeekSummary(args: MbscCalendarDayData) {
  const events = args.events || []
  const day = new Date(args.startDate!)
  let nights = 0
  let bookedNights = 0
  let checkIns = 0

  while (day <= args.endDate!) {
    const midnight = new Date(day.getFullYear(), day.getMonth(), day.getDate() + 1)
    const isBooked = events.some(
      (ev) => new Date(ev.start as string) < midnight && new Date(ev.end as string) > midnight
    )
    nights++
    bookedNights += isBooked ? 1 : 0
    day.setDate(day.getDate() + 1)
  }

  events.forEach((ev) => {
    const start = new Date(ev.start as string)
    if (start >= args.startDate! && start < day) {
      checkIns++
    }
  })

  const occupancy = nights ? Math.round((bookedNights / nights) * 100) : 0

  return {
    bookedNights,
    checkIns,
    level: occupancy >= 70 ? 'high' : occupancy >= 40 ? 'medium' : 'low',
    nights,
    occupancy
  }
}
</script>

<template>
  <MbscEventcalendar
    cssClass="mds-booking-calendar"
    :view="myView"
    :data="myEvents"
    :clickToCreate="true"
    :dragToCreate="true"
    :dragToMove="true"
    :dragToResize="true"
    :eventOverlap="false"
    :extendDefaultEvent="customDefaultEvent"
    @event-create-failed="isToastOpen = true"
    @event-update-failed="isToastOpen = true"
  >
    <template #calendarEventContent="event">
      <div class="mbsc-flex mds-booking-item mbsc-align-items-center">
        <img
          v-if="event.original.icon"
          class="mds-booking-icon"
          draggable="false"
          :src="event.original.icon"
        />
        <span>{{ event.title }}</span>
      </div>
    </template>
    <template #calendarSidebarEndHeader>
      <div class="mds-booking-summary-header">Occupancy</div>
    </template>
    <template #calendarSidebarEnd="row">
      <div class="mds-booking-summary">
        <div class="mds-booking-summary-value">{{ getWeekSummary(row).occupancy }}%</div>
        <div class="mds-booking-summary-bar">
          <div
            :class="'mds-booking-summary-fill mds-booking-summary-' + getWeekSummary(row).level"
            :style="{ width: getWeekSummary(row).occupancy + '%' }"
          ></div>
        </div>
        <div class="mds-booking-summary-detail">
          {{ getWeekSummary(row).bookedNights }}/{{ getWeekSummary(row).nights }} nights
        </div>
        <div class="mds-booking-summary-detail">
          {{ getWeekSummary(row).checkIns }} check-in{{
            getWeekSummary(row).checkIns === 1 ? '' : 's'
          }}
        </div>
      </div>
    </template>
  </MbscEventcalendar>
  <MbscToast
    message="Reservations cannot overlap"
    :isOpen="isToastOpen"
    @close="isToastOpen = false"
  />
</template>
<style>
.mds-booking-calendar .mbsc-calendar-day .mbsc-calendar-text {
  height: 30px;
  line-height: 30px;
  margin: 0 0.2em 0.2em 0.3em;
}

.mds-booking-item {
  font-size: 16px;
}

.mds-booking-icon {
  margin-right: 8px;
  width: 24px;
  height: 24px;
}

.mds-booking-summary-header {
  font-weight: 600;
  text-align: center;
}

.mds-booking-summary {
  text-align: center;
}

.mds-booking-summary-value {
  font-size: 16px;
  font-weight: 600;
  line-height: 1.2;
}

.mds-booking-summary-bar {
  height: 4px;
  margin: 4px 0 6px 0;
  border-radius: 2px;
  background: rgba(128, 128, 128, 0.2);
  overflow: hidden;
}

.mds-booking-summary-fill {
  height: 100%;
  border-radius: 2px;
}

.mds-booking-summary-high {
  background: #34a853;
}

.mds-booking-summary-medium {
  background: #f9a825;
}

.mds-booking-summary-low {
  background: #e53935;
}

.mds-booking-summary-detail {
  opacity: 0.7;
  line-height: 1.5;
}
</style>
