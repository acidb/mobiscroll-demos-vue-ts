<script setup lang="ts">
import {
  MbscDatepicker,
  MbscInput,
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

const startInput = ref<any>(null)
const endInput = ref<any>(null)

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
        <MbscDatepicker select="range" inputComponent="input" :inputProps="inputProps" />
      </label>
    </div>
    <MbscSegmentedGroup v-model="pickerStyle">
      <MbscSegmented value="standard">Standard</MbscSegmented>
      <MbscSegmented value="outline">Outline</MbscSegmented>
      <MbscSegmented value="box">Box</MbscSegmented>
    </MbscSegmentedGroup>
    <div>
      <MbscDatepicker
        select="range"
        label="Range"
        labelStyle="stacked"
        :inputStyle="inputStyle"
        placeholder="Please select..."
      />
      <div class="mbsc-grid mbsc-no-padding">
        <div class="mbsc-row">
          <div class="mbsc-col-6">
            <MbscInput
              ref="startInput"
              label="Start"
              labelStyle="stacked"
              :inputStyle="inputStyle"
              placeholder="Please select..."
            />
          </div>
          <div class="mbsc-col-6">
            <MbscInput
              ref="endInput"
              label="End"
              labelStyle="stacked"
              :inputStyle="inputStyle"
              placeholder="Please select..."
            />
          </div>
        </div>
      </div>
      <MbscDatepicker select="range" :startInput="startInput" :endInput="endInput" />
      <MbscDatepicker select="range" display="inline" :inlineStyle="pickerStyle" />
    </div>
  </MbscPage>
</template>
