To download and run this example locally, please follow the instructions [in the readme file of the project](https://github.com/acidb/mobiscroll-demos-vue-ts?tab=readme-ov-file#mobiscroll-vue-typescript-demos).

To see this example live, check it out on our [demo page](https://demo.mobiscroll.com/vue/popup/event-hooks#).

## Demo description

The popover ships with different hooks for deep customization.
Events are triggered through the lifecycle of the component where you can tie in custom functionality and code.

While users interact with the UI events like `onInit`, `onOpen`, `onPosition` ... will be triggered.

- **For a complete list of events go to the documentation** See available lifecycle events →

## Related demos

- See available lifecycle events →

## Implementation instructions

- The popup has five lifecycle events, and this demo has a handler for each.
- `@init` fires once, when the popup is created. `@open` fires when it starts opening, and `@close` when it starts closing. `@close` doesn't fire when the page itself closes the popup by setting `isOpen` to `false`. `@destroy` fires when the popup is removed.
- `@position` fires each time the popup is positioned: when it opens, when the window is resized, and, while it is anchored, also when the page scrolls.
- Put the content (the logo, the heading, and the text) between the tags of `<MbscPopup>`.
- Wire the events as event listeners: `@init`, `@open`, `@position`, `@close`, and `@destroy`. Each handler receives `(args, inst)`: the data of the event, and the instance of the popup. Only `@init` passes no second argument.
- The data of `@close` has a `source`, which says what closed the popup: `'ok'`, `'cancel'`, `'overlay'` (a click outside), or `'esc'`, for example.
- `display: 'anchored'` together with `anchor` positions the popup next to the button.
- `anchor` is the DOM element of the button. Bind `:anchor` to a `ref()`, and set it to `buttonRef.value.instance.nativeElement` in the `@click` handler of the button, before the popup opens. `buttonRef` is the template ref of the button.
- Opening is declarative: keep the open state in a `ref()`, and bind it to `:isOpen`. The `@click` of the button sets it to `true`. `@close` has to set it back to `false`: the popup doesn't close by itself while `isOpen` is `true`.
- `buttons: ['ok', 'cancel']` shows the two predefined buttons.
- `showOverlay: false` turns off the overlay behind the popup. A click outside still closes it.

## What this demo shows

- This demo shows a popup that opens from a button, with a handler for each of its five lifecycle events.
- **Opening and closing** The `Open popup` button opens the popup. Its `Ok` and `Cancel` buttons, a click outside, and the Esc key close it.
- **Anchored layout** The popup appears next to the button, below it if there is enough space, with an arrow that points at the button.
- **Custom content** The popup contains a logo, the heading `Welcome to our website!`, and a line of text.
- **Button actions** A gray `Cancel` and a blue `Ok` button at the bottom dismiss the popup.
- **Visual separation** A shadow separates the popup from the underlying content. The demo turns the overlay off, so the page isn't darkened.
- **Event handlers** The handlers are empty, as a place for your own code, so nothing is displayed when an event fires.

## Best for

- **Lifecycle event discovery** Understanding which popup lifecycle hooks fire during common user interactions.
