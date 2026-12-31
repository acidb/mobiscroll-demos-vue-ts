To download and run this example locally, please follow the instructions [in the readme file of the project](https://github.com/acidb/mobiscroll-demos-vue-ts?tab=readme-ov-file#mobiscroll-vue-typescript-demos).

To see this example live, check it out on our [demo page](https://demo.mobiscroll.com/vue/agenda/event-content-customization#).

## Demo description

Above the built in look & feel, the events can be customized in two ways:

- **Full event customization** - The agenda handles the listing and ordering of the events, while the full styling falls into your hands. Explore [this example](https://demo.mobiscroll.com/vue/agenda/full-event-customization#) for more details.
- **Content-only customization** *(like in this example)* - When customizing only the content, the calendar handles the event `start` and `end` times, `allDay` and `color` rendering.

You will have to place and provide styling to the `title` field and any other custom fields you are using, like `description`, `location`, `participants`. You can add custom functionality, buttons and other custom components.

Pass the content template to the `agendaEventContent` template. All original event fields along with computed fields like `isMultiDay`, `lastDay` are available inside the template.

## Implementation instructions

- Use `view: { calendar: { type: 'week' }, agenda: { type: 'day' } }`.
- The demo loads its events as JSON from `https://node.mobiscroll.com/trial/custom-events/`.
- Load the events in `onMounted` with `getJson(url, callback)`, and set the `ref()` that is bound to `:data` in the callback.
- The events have a custom `participant` field, an integer from 1 to 3. It is the key in a local lookup with the `name` and the `img` address of each participant: 1 is "Barry L." with the image `m1.png`, 2 is "Hortense T." with `f1.png`, and 3 is "Carl H." with `m2.png`, all under `https://img.mobiscroll.com/demos/`.
- Use the `agendaEventContent` slot for content-only customization (`#agendaEventContent="data"`) — the calendar keeps the default rendering of the times, the all-day text and the color, while the slot controls the inner content.
- It receives a `data` object with `title`, `original` (the full event with the custom fields), and computed fields such as `isMultiDay` and `lastDay` (the word "End" on the day a timed event of several days ends, and empty on all other days and for all-day events). The demo uses `data.title` and `data.original.participant`.
- Render the title, and below it a row (classes `mbsc-flex mbsc-align-items-center`) with the avatar image, the name in an element with the class `mbsc-flex-1-1`, and an "Add participant" button.
- The button is an `MbscButton` with `color="secondary"`. In its `@click` handler, keep `data.title + ' clicked'` in a `ref()`, and open an `MbscToast` with it as the `:message`. Its `:isOpen` is a `ref()` too, which `@close` sets back to `false`.
- With the default `actionableEvents: true`, as in the demo, the whole event is highlighted on hover and has a pointer cursor. Set it to `false` when only the button should look clickable.
- CSS: the row has `padding: 8px 0; font-size: 13px;`, and the avatar `width: 30px; height: 30px; margin-right: 10px;`. The button has `.my-event-btn.mbsc-button { line-height: 20px; }`: in the iOS theme, the button's own styles win over `.my-event-btn` alone, and the button is then so high that it covers the end time. In the iOS and Material themes (`.my-event-btn.mbsc-ios, .my-event-btn.mbsc-material`), it also has `position: absolute; right: 8px; bottom: 8px; margin: 0;`, which puts it below the times.
- Give the `MbscButton` its class with `cssClass`. The `<style>` block of the demo has no `scoped`, but this CSS works with it too: all its rules are for elements of the component's own template.

## What this demo shows

- Shows a mobile-friendly week calendar paired with a daily agenda list in a single view.
- **Header navigation** The month and year label in the top left opens date navigation. The previous and next arrows and the Today button on the right move between weeks and jump back to the current date.
- **Week view** A week calendar is displayed at the top of the view.
- **Week navigation** The week strip can be changed by clicking and dragging left or right.
- **Day cell states** Hovering a day highlights the day number with a gray background. Selecting a day highlights the day number with a blue background. The current date is highlighted by default.
- **Event markers** Days with events show a small dot marker inside the day cell.
- **Agenda list** The area below the calendar lists events for the selected day.
- **Date selection** Selecting a day in the week calendar updates the agenda to show events for that date.
- **Custom event content** Each agenda event displays a colored strip, the event title, and stacked start and end times (all-day events show `All-day`). A participant avatar and name appear below the title, and a gray "Add participant" button appears below the times.
- **Button** Clicking "Add participant" shows a toast at the bottom center of the page with the event title, such as "Product team mtg. clicked".
- **Event selection** Clicking an event selects and highlights it.

## Best for

- **Mobile agendas** Combining compact week navigation with a focused list of events for the selected day.
- **Daily schedules** Showing appointments, tasks, shifts, or bookings one day at a time while keeping nearby dates visible.
- **Personal planning** Letting users move quickly between days and review the events scheduled for each date.
- **Field or service teams** Supporting mobile-friendly daily schedules where users need fast access to the current week and selected day.
- **Booking and appointment apps** Displaying a selected day’s events below a week calendar without switching to a separate screen.
- **Lightweight planning views** Giving users a simple week-at-a-glance control with a detailed agenda below it.
