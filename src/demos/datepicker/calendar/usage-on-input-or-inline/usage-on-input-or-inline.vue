<script setup lang="ts">
import {
  MbscDatepicker,
  MbscPage,
  MbscSegmented,
  MbscSegmentedGroup,
  setOptions /* localeImport */
} from '@mobiscroll/vue'
import { computed, ref } from 'vue'

setOptions({
  // locale,
  // theme
})

const inputProps = {
  placeholder: 'Please select...'
}

const pickerStyle = ref<'standard' | 'outline' | 'box'>('outline')
const inputStyle = computed<'underline' | 'outline' | 'box'>(() =>
  pickerStyle.value === 'standard' ? 'underline' : pickerStyle.value
)
</script>

<template>
  <MbscPage>
    <div class="mbsc-padding">
      <label>
        External input
        <MbscDatepicker :controls="['calendar']" inputComponent="input" :inputProps="inputProps" />
      </label>
    </div>
    <MbscSegmentedGroup v-model="pickerStyle">
      <MbscSegmented value="standard">Standard</MbscSegmented>
      <MbscSegmented value="outline">Outline</MbscSegmented>
      <MbscSegmented value="box">Box</MbscSegmented>
    </MbscSegmentedGroup>
    <div>
      <MbscDatepicker
        :controls="['calendar']"
        label="Calendar"
        labelStyle="stacked"
        :inputStyle="inputStyle"
        placeholder="Please select..."
      />
      <MbscDatepicker :controls="['calendar']" display="inline" :inlineStyle="pickerStyle" />
    </div>
  </MbscPage>
</template>
