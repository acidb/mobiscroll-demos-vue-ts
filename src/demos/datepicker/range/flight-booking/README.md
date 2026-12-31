To download and run this example locally, please follow the instructions [in the readme file of the project](https://github.com/acidb/mobiscroll-demos-vue-ts?tab=readme-ov-file#mobiscroll-vue-typescript-demos).

To see this example live, check it out on our [demo page](https://demo.mobiscroll.com/vue/range/flight-booking#).

## Demo description

For a great booking experience a good date picker is essential. The best implementations are contextual and take the intent *(what people want to do)* and context *(where and how are they doing it)* into account. Learn how to use and customize the range picker and see how you can add your flavor that matches with the overall experience of your application.

## Implementation instructions

- Set `select: 'range'` and `controls: ['calendar']` on the datepicker; `min`/`max` bound the selectable window (e.g. `min: <today>`, `max: <today + 6 months>`) to prevent picking past dates.
- The demo doesn't set `display`. With a mouse, the picker opens at its input by default.
- `responsive: { xsmall: { pages: 1 }, medium: { pages: 2 } }` shows two months side by side from 768px, and one month on narrower screens, across all five examples.
- **Also possible, not in this demo:** `rangeStartLabel`/`rangeEndLabel` (e.g. `'Outbound'`/`'Return'`) rename the built-in `Start`/`End` range labels shown above the calendar.
- Single-input mode needs no extra wiring beyond `select: 'range'`; two-input mode sets `startInput`/`endInput` to separate Outbound/Return inputs.
- Pass the template refs of the two inputs: `:startInput="outboundInput"` and `:endInput="returnInput"`, with `<MbscInput ref="outboundInput" />`, `<MbscInput ref="returnInput" />`, and a `ref(null)` for each in the script.
- Unavailable flight dates are disabled via `invalid`, which accepts both single dates and recurring rules (e.g. `{ recurring: { repeat: 'weekly', weekDays: 'TU,TH' } }` alongside an exact `Date`).
- `inRangeInvalid: true` allows a selected range to pass through invalid dates in the middle while still keeping the range's start/end endpoints on valid days; when `inRangeInvalid` is `false` (or omitted), no invalid date may fall anywhere inside the selected range — useful when a booking must be fully contiguous (e.g. hotel stays).
- The third example sets `inRangeInvalid: true`.
- The two inputs, Outbound and Return, stand side by side: an element with `mbsc-grid mbsc-no-padding`, in it one with `mbsc-row`, and in that two columns with the class `mbsc-col-6`, one for each input.
- Toggling one-way vs. round-trip is done by changing the `select` option at runtime between `'range'` and `'date'`, based on the value of two radio buttons (`Round trip` and `One way`); the paired Return input is emptied and disabled in step with it. With `select: 'date'` the picker doesn't update the Return input, so the page has to empty it.
- Bind the `MbscRadioGroup` with `v-model` to a `ref('round')`, and use it in `:select="trip == 'oneway' ? 'date' : 'range'"` and in `:disabled` of the Return input. Pass it to the Return `MbscInput` as `:key` too: a new `key` replaces it with an empty input.
- With `select: 'date'`, the picker shows its own input. Pass it the `label`, `inputStyle`, `labelStyle` and `placeholder` of the Outbound input, and hide the separate Outbound `MbscInput` with `display: none` in this mode.
- The footer buttons can be customized through the `buttons` option. Without it, a picker that opens from an input has a cancel and a set button on touch devices, and none with a mouse.
- The fifth example has a custom action button object between the two predefined ones: `buttons: ['cancel', { text: 'One way only', disabled, handler }, 'set']`. The button is disabled until the first date is selected.
- `@temp-change` fires while the user is still choosing dates. In its handler, take the start of the range picked so far from the event's `value[0]`, and set the `ref` bound to `:buttons` to a new array, with `disabled: !startDate`.
- The custom button's handler sets `[start, null]` as the value, a one-way selection, and closes the picker.
- In the handler, set the `ref` that is bound with `v-model`, and close the picker with the `isOpen` option: `booking.value = [startDate, null]; open.value = false;`.
- Bind `:isOpen` to a `ref(false)`. Set it to `false` in `@close` too, so it follows when the user closes the picker.
- With `isOpen` bound, a click on the input doesn't open the picker by itself. Set the `ref` to `true` in two listeners of the input, one for click and one for keydown with the Enter and Space keys. For Space also call `preventDefault()`, otherwise a space is typed into the input. The listeners go into the object of the `inputProps` option, named as in every Vue props object: `on` and the capitalized name of the event. A `@click` on the `MbscDatepicker` itself doesn't fire.

## What this demo shows

- Shows five flight booking examples for selecting a date range with differently customized range pickers.
- **Single input** The first example uses a single input for selecting the outbound and return dates.
- **Two inputs** The second example uses two separate inputs, one for the Outbound date and another for the Return date.
- **Invalid days** The third example uses two inputs and displays invalid dates for days when no flights are available: every Tuesday and Thursday, and the 25th of the current month. These dates are disabled and cannot be selected.
- **Ranges with invalid days** In the third example, invalid dates can be between the outbound and the return date.
- **One way or round trip** The fourth example uses separate Outbound and Return inputs together with Round trip and One way options. Round trip is selected by default. Switching to One way empties and disables the Return input and allows selecting only the outbound date.
- **Custom button** The fifth example uses a single input and adds a custom `One way only` button to the footer of the range picker, between the `Cancel` and `Set` buttons. This provides an alternative way to book a one-way flight directly from the picker. It is active once the first date is selected.
- **Input behavior** With a mouse, the range picker opens below the input, without a backdrop. Clicking outside the picker closes it.
- **Start and end fields** Clickable `Start` and `End` fields appear above the calendar, except in the one-way mode of the fourth example. The active field has a white background, while the inactive field has a gray background. A clear button appears in the active field when it has a value.
- **Month view** Every example displays two months at the same time, and one month on screens narrower than `768px`. Past dates are disabled, and also the dates more than six months ahead. A fixed weekday header shows abbreviated day names from Sunday through Saturday, with dates arranged in a grid below.
- **Month navigation** Drag the calendar left or right to navigate between months.
- **Day cell states** Hovering over a day highlights its number with a gray background. The first selected day becomes the range start and the second becomes the range end. Selected dates and the dates between them are visually highlighted. The number of the current date is blue.
- **Footer actions** The fifth example has a gray `Cancel` button that discards the changes, and a blue `Set` button that confirms the selected date range. Until a valid range is selected, the `Set` button remains inactive. The other pickers have no buttons with a mouse: selecting the end of the range applies it and closes the picker.
- **Touch devices** All pickers have the `Cancel` and `Set` buttons on touch devices, and open over a darkened backdrop.
- **Input value** The selected date or date range is displayed in the corresponding input using a month, day, and year format, such as `12/30/2026 - 12/31/2026`. A one-way flight shows only the outbound date.

## Best for

- **Airline booking forms** where travelers need to select outbound and return dates for round-trip flights.
- **One-way flight booking** where only a departure date is required and the return date can be disabled or skipped.
- **Flight availability calendars** where dates without available flights need to be disabled and clearly distinguished from selectable dates.
- **Travel search interfaces** that need separate Outbound and Return inputs while keeping the date selection inside a single range picker.
- **Flexible booking experiences** where users can switch between round-trip and one-way travel directly from the date picker.
