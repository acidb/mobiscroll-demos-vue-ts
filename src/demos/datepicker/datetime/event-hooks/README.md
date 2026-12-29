To download and run this example locally, please follow the instructions [in the readme file of the project](https://github.com/acidb/mobiscroll-demos-vue-ts?tab=readme-ov-file#mobiscroll-vue-typescript-demos).

To see this example live, check it out on our [demo page](https://demo.mobiscroll.com/vue/datetime/event-hooks#).

## Demo description

The date picker ships with different event hooks for deep customization. Events are triggered through the lifecycle of the component where you can tie in custom functionality and code.

While users interact with the UI events like `change`, `open`, `init` ... will be triggered.

- **For a complete list of events go to the documentation** See available lifecycle events →

## Related demos

- See available lifecycle events →

## Implementation instructions

- Use an input-based datepicker with `controls: ['date']`, which shows the date on wheels.
- No `display` is set: with a mouse the picker opens in a popup next to the input, on touch devices at the bottom of the screen (in the iOS theme).
- Give the picker a stacked label and a box-style input: `label: 'Date'`, `labelStyle: 'stacked'`, `inputStyle: 'box'`, and a `placeholder`.
- Wire the lifecycle hooks as event listeners: `@cancel`, `@change`, `@close`, `@destroy`, `@init`, `@open`, and `@temp-change`. Each handler receives the data of the event, with the instance of the picker in its `inst` property.
- `@init` fires when the picker is created, and `@destroy` when it is removed. `@open` fires when it opens, and `@close` when it closes. `@cancel` fires too when it is closed with the `Cancel` button or by a click outside.
- Note the distinction between `@change` (the value changes) and `@temp-change` (the selection in the picker changes). With a `Set` button, the default on touch devices, `@temp-change` fires at each selection, and `@change` only when `Set` confirms it. With a mouse there is no `Set` button, so both fire at each selection.
- On touch devices `@temp-change` also fires when the picker is created. `@change` doesn't fire then.
- `@page-change`, `@page-loaded`, `@page-loading`, `@cell-click`, `@cell-hover-in`, `@cell-hover-out`, and `@label-click` are not in the list of this demo. They belong to the pages and the days of a calendar: they don't fire with the wheels alone, only when `controls` contains `'calendar'`.
- **Also possible, not in this demo: opening the picker from code.** Set `isOpen: true`. It fires `@open`, the same as a click on the input. Set `isOpen` back to `false` in `@close`. Closing it with `isOpen: false` from code fires neither `@close` nor `@cancel`. While `isOpen` is set, also to `false`, a click on the input doesn't open the picker by itself. A value that is set from code doesn't fire `@change`. A new date fires `@temp-change` instead.
- The selected value appears in the input in the picker's default date format, `MM/DD/YYYY`.

## What this demo shows

- Shows an input-based, wheel-style date picker for selecting a single date, with a handler for its lifecycle events.
- **Event handlers** The handlers are a place for your own code. They are empty, so nothing is displayed when an event fires.
- **Date picker with inputs** This example opens the picker when the user clicks the input. The label of the input is `Date`.
- **Input behavior** The picker opens in a popup next to the input. With a mouse, scrolling a wheel updates the input at once. Clicking outside the popup closes it.
- **Date selection** Separate scrollable wheels let users select the month, day, and year. The selected values appear in a central selection area, with the neighboring values above and below them.
- **Scrolling behavior** Users can scroll vertically through neighboring values to move between dates, including dates in other months or years.
- **Footer actions** On touch devices the picker opens at the bottom of the screen over a darkened backdrop (in the iOS theme). A gray `Cancel` button discards the change, and a blue `Set` button confirms the selected date. With a mouse there are no buttons, because a selection goes into the input at once.
- **Input value** The selected date appears in the input in a month, day, and year format, such as `12/18/2026`.

## Best for

- **Lifecycle event discovery** Understanding which date picker lifecycle hooks fire during common user interactions.
