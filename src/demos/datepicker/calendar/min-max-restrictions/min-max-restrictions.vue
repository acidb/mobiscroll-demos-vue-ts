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
  <MbscDatepicker :controls="['calendar']" display="inline" :min="minDate" :max="maxDate" />
  <MbscDatepicker
    :controls="['calendar', 'time']"
    display="inline"
    :min="minDateTime"
    :max="maxDateTime"
  />
</template>
