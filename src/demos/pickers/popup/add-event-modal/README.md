To download and run this example locally, please follow the instructions [in the readme file of the project](https://github.com/acidb/mobiscroll-demos-vue-ts?tab=readme-ov-file#mobiscroll-vue-typescript-demos).

To see this example live, check it out on our [demo page](https://demo.mobiscroll.com/vue/popup/add-event-modal#).

## Demo description

Use the popup to show a modal with an add/edit form for event creation and/or update.
The popup can be easily set up to be shown right in the middle of the screen, top, bottom or anchored to the newly added event.
Check out the [different display modes](https://demo.mobiscroll.com/vue/popup/mobile-desktop-display#) and play around with the different configurations.

You have full control over what is shown within the popup.
Use  [Mobiscroll form elements](https://demo.mobiscroll.com/vue/forms/#) or any components that you are already using throughout your application.

- **Interested in exploring the event calendar?** [Check out these examples →](https://demo.mobiscroll.com/vue/eventcalendar/#)

## Related demos

- [Check out these examples →](https://demo.mobiscroll.com/vue/eventcalendar/#)

## Implementation instructions

- `MbscPopup` renders arbitrary content as children; the demo places `mbsc-form-group` blocks containing an `MbscInput` (Title), an `MbscTextarea` (Description), an `MbscSwitch` (All-day), two more `MbscInput`s (Starts/Ends) used as `startInput`/`endInput` for the date picker, and an `MbscSegmentedGroup` with two `MbscSegmented` items (Show as busy/Show as free).
- `width: 400`, `contentPadding: false`, `headerText: 'Add new event'`, `display: 'center'`, and `closeOnOverlayClick: false` configure a fixed-width, centered popup with a header title and no default inner padding (so the form controls its own spacing), which stays open when the user clicks outside it, so what was typed isn't lost.
- `buttons` combines a plain `'cancel'` string entry with a custom button object — `{ text: 'Add', keyCode: 'enter', handler, cssClass: 'mbsc-popup-button-primary' }` — so pressing Enter or clicking the button runs `handler` (builds the new event from the form values, adds it to the calendar, closes the popup, and shows a toast) without a separate `set`/`ok` default action. A button with its own `handler` function doesn't close the popup by itself.
- The nested date picker uses `select: 'range'`, `display: 'anchored'`, `touchUi: true`, `showOverlay: false` (the page is already darkened by the popup), and `showRangeLabels: false`; its `controls` toggles between `['calendar']` (all-day) and `['calendar', 'time']` (timed) based on the checked state of the All-day switch.
- Bind `:controls` to `popupEventAllDay ? datePickerControls : datetimePickerControls`, so it is recomputed when the switch changes.
- The date picker is wired to the two `MbscInput`s via `:startInput`/`:endInput`, so picking updates those fields instead of rendering its own text field. Give each `MbscInput` a template ref: `const startInput = ref(null)`, `<MbscInput ref="startInput" />`, and `:startInput="startInput"`.
- Keep each form value in a `ref()`, and bind the form elements and the date picker to them with `v-model`.
- Opening the popup is declarative: bind its `:isOpen` to a `ref()`. The `@click` handler of the trigger button resets the form values (the title to `'New Event'`, the description to an empty string, the dates to `[new Date(), new Date()]`, All-day off, and the status to `'busy'`) and sets this `ref` to `true`. The `@close` of the popup and the `handler` of the custom Add button set it back to `false`.
- The `:data` of the `MbscEventcalendar` (a month view, which is the default) is updated in the `handler` of the Add button, by spreading in the new event object: `[...myEvents, newEvent]`. `:selectedDate` is then set to the new event's `start` so the calendar navigates to it.
- Show the toast with an `MbscToast` component. Its `:message`, "Event added", and `:isOpen` are bound to a `ref()` each, and `@close` sets the second one back to `false`.
- The end is `null` when the user picks a start after the previous end, and sets it without a new end: use the start for both then.
- The new event has `title`, `description`, `allDay`, `start`, `end`, and the busy or free status in `status` (`'busy'` or `'free'`).
- The calendar starts with four events: "Lunch @ Butcher's" on the 8th of the month, 13:00 to 13:45, `#009788`; "Conference" today, 15:00 to 16:00, `#ff9900`; "Site Visit" yesterday, 18:00 to 22:00, `#3f51b5`; "Stakeholder mtg." tomorrow, 10:30 to 11:30, `#f44437`.
- The text of the button above the calendar is "Add event".

## What this demo shows

- Shows a full month calendar which displays events, with a custom `Add new event` button above it.
- **Event creation** Clicking `Add new event` opens a popup in the center of the screen, containing an event form.
- **Event form** The editor includes fields for the title, description, all-day setting, start and end dates, and busy or free status.
- **Date selection** The start and end date inputs open a date picker with range selection. It has a calendar, and time wheels when All-day is off.
- **Save and close behavior** Selecting Cancel or pressing Escape closes the form without adding an event. A click outside the popup keeps it open with what was typed. Selecting Add adds the event to the calendar and shows the message `Event added`.
- **Day cell states** Hovering over a day cell highlights the day number with a gray background. Clicking an empty area of the cell selects the day and highlights the day number with a blue background.

## Best for

- **Appointment scheduling** Collect event details, dates, and availability in a dedicated form.
- **Field service calendars** Capture the job details and times when scheduling work.
- **Team calendars** Use the busy or free status to communicate availability.
