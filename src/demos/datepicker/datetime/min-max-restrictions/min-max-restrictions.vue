<script setup lang="ts">
import { MbscDatepicker, setOptions /* localeImport */ } from '@mobiscroll/vue'
import { dyndatetime } from '../../../../dyndatetime'

setOptions({
  // locale,
  // theme
})

const minDate = dyndatetime('y,m,d-2')
const maxDate = dyndatetime('y,m,d+14')
const minDateTime = dyndatetime('y,m,d-2,12')
const maxDateTime = dyndatetime('y,m,d+14,12')
</script>

<template>
  <MbscDatepicker :controls="['date']" display="inline" :min="minDate" :max="maxDate" />
  <MbscDatepicker :controls="['time']" display="inline" min="10:30" max="19:30" />
  <MbscDatepicker :controls="['timegrid']" display="inline" min="10:30" max="19:30" />
  <MbscDatepicker :controls="['datetime']" display="inline" :min="minDateTime" :max="maxDateTime" />
</template>
