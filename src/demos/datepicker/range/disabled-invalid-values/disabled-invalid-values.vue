<script setup lang="ts">
import { MbscDatepicker, setOptions /* localeImport */ } from '@mobiscroll/vue'
import { dyndatetime } from '../../../../dyndatetime'

setOptions({
  // locale,
  // theme
})

const myInvalids = [
  dyndatetime('y,m,d-2'),
  dyndatetime('y,m,d+2'),
  {
    recurring: {
      repeat: 'weekly',
      weekDays: 'SA,SU'
    }
  },
  {
    recurring: {
      repeat: 'yearly',
      day: 24,
      month: 12
    }
  },
  {
    recurring: {
      repeat: 'yearly',
      day: 31,
      month: 12
    }
  },
  {
    recurring: {
      repeat: 'monthly',
      day: 1
    }
  },
  {
    recurring: {
      repeat: 'monthly',
      day: -1
    }
  },
  {
    start: dyndatetime('y,m,d-12'),
    end: dyndatetime('y,m,d-6')
  },
  {
    start: dyndatetime('y,m,d+6'),
    end: dyndatetime('y,m,d+12')
  }
]
</script>

<template>
  <MbscDatepicker :controls="['calendar']" :invalid="myInvalids" select="range" display="inline" />
</template>
