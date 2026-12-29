<script setup lang="ts">
import { MbscDatepicker, MbscPage, setOptions /* localeImport */ } from '@mobiscroll/vue'
import { ref } from 'vue'

setOptions({
  // locale,
  // theme
})

const now = new Date()

const calendarValue = ref(now)
const separatorValue = ref(now)
const monthValue = ref(now)
const monthNameValue = ref(now)
const monthYearValue = ref(now)
const dayValue = ref(now)
const atomValue = ref(now)
const cookieValue = ref(now)
const timeValue = ref(now)
const h12Value = ref(now)
const h24Value = ref(now)
const hmsValue = ref(now)
const dateTimeValue = ref(now)
const dayNameValue = ref(now)
</script>

<template>
  <MbscPage>
    <div class="mbsc-form-group">
      <div class="mbsc-form-group-title">Date</div>
      <MbscDatepicker :controls="['calendar']" label="Default" v-model="calendarValue" />
      <MbscDatepicker
        :controls="['calendar']"
        dateFormat="DD.MM.YYYY"
        label="Separator"
        v-model="separatorValue"
      />
      <MbscDatepicker
        :controls="['calendar']"
        dateFormat="MMMM"
        label="Month only"
        v-model="monthValue"
      />
      <MbscDatepicker
        :controls="['calendar']"
        dateFormat="D MMMM YYYY"
        label="Month name"
        v-model="monthNameValue"
      />
      <MbscDatepicker
        :controls="['calendar']"
        dateFormat="MM/YYYY"
        label="Month/year"
        v-model="monthYearValue"
      />
      <MbscDatepicker
        :controls="['calendar']"
        dateFormat="DDD DD MMM, YYYY"
        label="Day of week"
        v-model="dayValue"
      />
      <MbscDatepicker
        :controls="['calendar']"
        dateFormat="YYYY-MM-DD"
        label="ATOM"
        v-model="atomValue"
      />
      <MbscDatepicker
        :controls="['calendar']"
        dateFormat="DDD, DD MMM YYYY"
        label="COOKIE"
        v-model="cookieValue"
      />
    </div>
    <div class="mbsc-form-group">
      <div class="mbsc-form-group-title">Time</div>
      <MbscDatepicker :controls="['time']" label="Default time" v-model="timeValue" />
      <MbscDatepicker :controls="['time']" timeFormat="hh:mm A" label="12 h" v-model="h12Value" />
      <MbscDatepicker :controls="['time']" timeFormat="HH:mm" label="24 h" v-model="h24Value" />
      <MbscDatepicker
        :controls="['time']"
        timeFormat="HH:mm:ss"
        label="Hour, min, sec"
        v-model="hmsValue"
      />
    </div>
    <div class="mbsc-form-group">
      <div class="mbsc-form-group-title">Date & Time</div>
      <MbscDatepicker
        :controls="['calendar', 'time']"
        label="Date & Time"
        v-model="dateTimeValue"
      />
      <MbscDatepicker
        :controls="['calendar', 'time']"
        dateFormat="DDD D MMM, YYYY"
        timeFormat="H:mm"
        dateWheels="|DDD D MMM, YYYY|"
        label="Day name"
        v-model="dayNameValue"
      />
    </div>
  </MbscPage>
</template>
