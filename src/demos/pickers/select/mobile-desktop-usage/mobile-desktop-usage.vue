<script setup lang="ts">
import { MbscButton, MbscPage, MbscSelect, setOptions /* localeImport */ } from '@mobiscroll/vue'
import { ref } from 'vue'

setOptions({
  // locale,
  // theme
})

const isPickerOpen = ref<boolean>(false)
const mySelectValue = ref<string>('atl')

const myData = [
  {
    text: 'Atlanta',
    value: 'atl'
  },
  {
    text: 'Berlin',
    value: 'ber'
  },
  {
    text: 'Chicago',
    value: 'chi'
  },
  {
    text: 'London',
    value: 'lon'
  }
]

const inputProps = {
  class: 'md-mobile-picker-input',
  placeholder: 'Please Select...'
}

function openPicker() {
  isPickerOpen.value = true
}

function handleClose() {
  isPickerOpen.value = false
}
</script>

<template>
  <MbscPage>
    <div class="mbsc-grid">
      <div class="mbsc-form-group">
        <div class="mbsc-row">
          <div class="mbsc-col-12">
            <div class="mbsc-txt-muted md-mobile-picker-header">
              Use the picker with any inputs & show on focus/click
            </div>
            <MbscSelect :data="myData" inputComponent="input" :inputProps="inputProps" />
          </div>
        </div>
      </div>
      <div class="mbsc-form-group">
        <div class="mbsc-row">
          <div class="mbsc-col-12 mbsc-txt-muted md-mobile-picker-header">
            Disable <code>onClick/onFocus</code> and only show on button
          </div>
          <div class="mbsc-col-8">
            <MbscSelect
              inputComponent="input"
              v-model="mySelectValue"
              :data="myData"
              :inputProps="inputProps"
              :showOnClick="false"
              :showOnFocus="false"
              :isOpen="isPickerOpen"
              @close="handleClose"
            />
          </div>
          <div class="mbsc-col-4">
            <MbscButton
              variant="outline"
              color="primary"
              className="mbsc-button-block md-mobile-picker-button"
              @click="openPicker"
              >Show picker
            </MbscButton>
          </div>
        </div>
      </div>
      <div class="mbsc-form-group">
        <div class="mbsc-row">
          <div class="mbsc-col-12">
            <div class="mbsc-txt-muted md-mobile-picker-header">
              Use the picker with a Mobiscroll input
            </div>
            <MbscSelect
              :data="myData"
              className="md-mobile-picker-box-label"
              inputStyle="box"
              placeholder="Please Select..."
            />
          </div>
        </div>
      </div>
      <div class="mbsc-txt-muted md-mobile-picker-header">Use the picker inline in any page</div>
    </div>
    <div class="md-mobile-picker-inline">
      <MbscSelect :data="myData" display="inline" />
    </div>
  </MbscPage>
</template>

<style>
.md-mobile-picker-header {
  font-size: 14px;
}

.md-mobile-picker-input {
  color: initial;
  width: 100%;
  padding: 10px;
  margin: 6px 0 12px 0;
  border: 1px solid #ccc;
  border-radius: 0;
  font-family: arial, verdana, sans-serif;
  font-size: 14px;
  box-sizing: border-box;
  -webkit-appearance: none;
}

.md-mobile-picker-button.mbsc-button {
  font-size: 13px;
  padding: 0 15px;
  line-height: 36px;
  float: right;
  margin: 6px 0;
}

.mbsc-col-no-padding {
  padding-left: 0;
}

.md-mobile-picker-box-label.mbsc-textfield-wrapper-box,
.md-mobile-picker-box-label .mbsc-textfield-wrapper-box,
.md-mobile-picker-inline {
  margin: 6px 0 12px 0;
}
</style>
