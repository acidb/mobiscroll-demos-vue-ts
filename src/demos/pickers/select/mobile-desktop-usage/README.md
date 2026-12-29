To download and run this example locally, please follow the instructions [in the readme file of the project](https://github.com/acidb/mobiscroll-demos-vue-ts?tab=readme-ov-file#mobiscroll-vue-typescript-demos).

To see this example live, check it out on our [demo page](https://demo.mobiscroll.com/vue/select/mobile-desktop-usage#).

## Demo description

Use the select/combobox for both mobile and desktop or set it up responsively.

The main difference between the two rendering modes is how the picker is laid out. Set the `touchUi` option to `false` and the component shows up suitable for larger screens and pointer interaction while setting it to `true` renders it suitable for touch screens.

Use it on an existing form field, custom input or use it on Mobiscroll form fields. You can also embed it directly into your page.
When linked to an input, the component will be shown when someone clicks on the field, on touch devices also on focus. Alternatively, you can leave the input editable and show the component only on a button click.

- **Handle different screen sizes by setting it up responsively** [Check out the responsive demo →](https://demo.mobiscroll.com/vue/select/responsive#)

## Related demos

- [Check out the responsive demo →](https://demo.mobiscroll.com/vue/select/responsive#)

## Implementation instructions

- `data` is an array of `{ text, value }` objects (e.g. `{ text: 'Atlanta', value: 'atl' }`) that defines the option list. All four selects have the same four cities.
- **Bind to a plain input**: set `inputComponent="input"`, with `class` and `placeholder` in `inputProps`, so the select renders a plain `<input>` instead of its own Mobiscroll input.
- The picker opens when the input is clicked, and on touch devices also when it gets the focus. This is the default, it needs no option.
- **Trigger-button only**: set `showOnClick: false` and `showOnFocus: false` so the input no longer opens the picker on its own, and stays editable. A button next to the input opens it.
- Bind `:isOpen` to a `ref()`. Set it to `true` in the `@click` handler of the button, and back to `false` in `@close`.
- `v-model` binds the value to a `ref('atl')`, so it starts with Atlanta.
- **Mobiscroll input**: leave out `inputComponent`, and the select renders its own Mobiscroll input. Set `inputStyle="box"` and `placeholder` on the select itself.
- **Inline, no input**: set `display: 'inline'` to embed the option list directly on the page with no input and no modal.
- `touchUi` isn't set in the demo, so its default, `'auto'`, applies: the touch-optimized layout with the wheel on touch devices, and the pointer-optimized list with a mouse. Set it to `true` or `false` to use one of them everywhere. Where the picker opens and which buttons it has follow it too.

## What this demo shows

- Shows four single-value selects with four cities: on a standard input, opened from a button, on a Mobiscroll input, and inline.
- **Select inputs** The first example opens the picker when the user clicks a standard input, and on touch devices also when the input gets the focus. The second opens it only from the `Show picker` button next to the input. The third uses a Mobiscroll input as the trigger.
- **Initial value** The input next to the `Show picker` button starts with `Atlanta`. The others start without a value.
- **Editable input** The input next to the `Show picker` button can be edited too. Typing the exact text of an option selects that option when the input loses the focus.
- **Input behavior** In the three input-based examples, the picker opens next to the input with a mouse. On touch devices it opens at the bottom of the screen over a darkened backdrop (in the iOS theme). Clicking outside the picker closes it.
- **Inline select** The fourth example embeds the picker directly in the page without an input by using inline display mode.
- **Picker content** With a mouse, the options are a list. On touch devices they are a wheel: the option in the middle, on a gray band, is the selected one, and the others are muted.
- **Hover state** Hovering over an option of a list highlights it with a blue background.
- **Selection** Selecting an option of a list marks it with a checkmark to indicate the current value. In a popup, it closes the picker too.
- **Footer actions** On touch devices, the input-based pickers have a gray `Cancel` button, which discards the change, and a blue `Set` button, which confirms the selection. With a mouse there are no buttons: a selection goes into the input at once.
- **Input value** In the input-based examples, the input shows the text of the selected option.

## Best for

- **Responsive forms** Use the touch or desktop layout to match the input method and available screen space.
- **Profile and account forms** Let users choose a single predefined value, such as a country, language, or notification preference.
- **Filters and settings** Provide a compact list for selecting one status, category, display mode, or configuration value.
- **Editable text fields** Keep an input editable while opening the predefined options from a separate button.
- **Always-visible choices** Use inline mode when the option list should remain visible without opening a popup.
