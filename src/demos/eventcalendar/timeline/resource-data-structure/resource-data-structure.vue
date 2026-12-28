<script setup lang="ts">
import { MbscEventcalendar, setOptions /* localeImport */ } from '@mobiscroll/vue'
import type { MbscCalendarEvent, MbscEventcalendarView, MbscResource } from '@mobiscroll/vue'
import { ref } from 'vue'
import { dyndatetime } from '../../../../dyndatetime'

setOptions({
  // locale,
  // theme
})

const myResources = ref<MbscResource[]>([
  {
    // Base properties
    id: 'team',
    name: 'Team 1',
    eventCreation: false,
    children: [
      {
        // Base properties
        id: 1,
        name: 'Ryan',
        color: '#e20000',
        // Add any property you'd like
        title: 'UX Designer',
        job: 'Apollo Project'
      },
      {
        // Base properties
        id: 2,
        name: 'Kate',
        color: '#60e81a',
        // Add any property you'd like
        title: 'Product Developer',
        job: 'Yorick Project'
      },
      {
        // Base properties
        id: 3,
        name: 'John',
        color: '#3ba7ff',
        // Add any property you'd like
        title: 'Data Analyst',
        job: 'Titus Project'
      },
      {
        // Base properties
        id: 4,
        name: 'Mark',
        color: '#e25dd2',
        // Add any property you'd like
        title: 'Network Administrator',
        job: 'Yorick Project'
      },
      {
        // Base properties
        id: 5,
        name: 'Sharon',
        color: '#f1e920',
        // Add any property you'd like
        title: 'Data Quality Manager',
        job: 'Apollo Project'
      },
      {
        // Base properties
        id: 6,
        name: 'Emma',
        color: '#1ac38d',
        // Add any property you'd like
        title: 'Product Tactics Agent',
        job: 'Titus Project'
      }
    ]
  }
])

const myData = ref<MbscCalendarEvent[]>([
  {
    start: dyndatetime('y,m,d,15'),
    end: dyndatetime('y,m,d,16'),
    title: 'General orientation',
    resource: 1
  },
  {
    start: dyndatetime('y,m,d,9'),
    end: dyndatetime('y,m,d,10'),
    title: 'Stakeholder mtg.',
    resource: 2
  },
  {
    start: dyndatetime('y,m,d,13,30'),
    end: dyndatetime('y,m,d,14,30'),
    title: "Lunch @ Butcher's",
    resource: 5
  }
])

const myView: MbscEventcalendarView = {
  timeline: { type: 'month' }
}
</script>

<template>
  <!-- dragOptions -->
  <MbscEventcalendar :view="myView" :data="myData" :resources="myResources">
    <template #resource="resource">
      <div>{{ resource.name }}</div>
      <div v-if="!resource.isParent" class="md-resource-data-structure-title">
        {{ resource.title }}
      </div>
    </template>
  </MbscEventcalendar>
</template>

<style>
.md-resource-data-structure-title {
  font-size: 13px;
  opacity: 0.7;
}
</style>
