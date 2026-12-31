To download and run this example locally, please follow the instructions [in the readme file of the project](https://github.com/acidb/mobiscroll-demos-vue-ts?tab=readme-ov-file#mobiscroll-vue-typescript-demos).

To see this example live, check it out on our [demo page](https://demo.mobiscroll.com/vue/eventcalendar/event-hooks#).

## Demo description

The event calendar ships with different hooks for deep customization. Events are triggered through the lifecycle of the component where you can tie in custom functionality and code.

While users interact with the UI events like `event-click`, `init`, `selected-date-change` ... will be triggered.

- **For a complete list of events go to the documentation** See available lifecycle events &#8594;

## Related demos

- See available lifecycle events &#8594;

## Implementation instructions

- Use `view: { calendar: { labels: true } }`. Enable `dragToCreate: true`, `dragToMove: true`, `dragToResize: true`, and `externalDrop: true`.
- Add an `invalid` entry blocking weekends: `{ recurring: { repeat: 'weekly', weekDays: 'SA,SU' } }`.
- **External draggables** — Above the calendar stand two cards, "External drag 1" (`#ffdab8`) and "External drag 2" (`#ddfcf7`), each with the text "Drag me to calendar" below its title. The drag data of a card is an object with the `title` and the `color` of the event that a drop creates.
- Make a card draggable with the `MbscDraggable` component inside it: `:dragData`, and `:element`, the template ref of the card.
- Style each card: `display: inline-block`, `width: 210px`, `padding: 10px 20px`, `margin: 15px`, `border-radius: 8px` and its color as the background. The title has `font-size: 16px` and `font-weight: 600`, the text `line-height: 25px` and `opacity: 0.7`.
- Load the events as JSON from `https://node.mobiscroll.com/trial/events/?vers=5` with `getJson(url, callback)` in `onMounted`, and put them into the `ref` that `:data` gets.
- **Lifecycle hooks** — Register a handler for each of the hooks below. In the demo they are empty, with a comment that says what belongs there. Grouped by purpose:
- **Cell**: `@cell-click`, `@cell-double-click`, `@cell-right-click`, `@cell-hover-in`, `@cell-hover-out`
- **Event interaction**: `@event-click`, `@event-double-click`, `@event-right-click`, `@event-hover-in`, `@event-hover-out`, `@label-click`
- **Event create/update/delete**: `@event-create`, `@event-created`, `@event-create-failed`, `@event-delete`, `@event-deleted`, `@event-update`, `@event-updated`, `@event-update-failed`
- **Event drag**: `@event-drag-start`, `@event-drag-end`, `@event-drag-enter`, `@event-drag-leave`
- **Page and lifecycle**: `@init`, `@destroy`, `@page-change`, `@page-loaded`, `@page-loading`, `@selected-date-change`
- **Not in this demo**: `@selected-events-change` (multiple event selection)

## What this demo shows

- A desktop month-view event calendar whose code registers handlers for most of the lifecycle hooks.
- **External drag & drop** Two external events are shown above the calendar and can be dragged onto the month grid.
- **Month grid** The calendar displays a full month view with weekends disabled.
- **Event labels** Days with events show colored labels inside the day cells, with different colors distinguishing different events.
- **Overflow handling** The number of visible event labels depends on the available height in each day cell. Additional events are collapsed behind an `X more` link.
- **Popover** Clicking the `X more` link opens a popover that lists all events of that day.
- **Label interaction** Hovering over an event label highlights it. Clicking it selects it, and it stays highlighted.
- **Day cell states** Hovering the cell of a weekday highlights the day number with a gray background, while clicking the empty part of the cell selects the day and highlights the day number with a blue background.
- **Event creation** Users can create events by clicking and dragging across calendar cells.
- **Event interaction** Events can be moved and resized by dragging them.
- **Event deletion** The focused event can be deleted with the Delete or Backspace key.
- **Calendar header** The header shows the current month and year on the left, and blue month navigation arrows with a `Today` button (for jumping back to the current date) between them on the right. 
- **Hooks in the code** The code registers handlers for the hooks of cells, events, dragging and pages. The handlers are empty, so nothing is logged or shown when they run.

## Best for

- **Lifecycle event discovery** Finding the lifecycle hooks of the Event calendar for cells, events, dragging and pages, and seeing how a handler is registered for each of them.
