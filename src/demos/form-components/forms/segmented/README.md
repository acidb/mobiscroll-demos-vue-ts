To download and run this example locally, please follow the instructions [in the readme file of the project](https://github.com/acidb/mobiscroll-demos-vue-ts?tab=readme-ov-file#mobiscroll-vue-typescript-demos).

To see this example live, check it out on our [demo page](https://demo.mobiscroll.com/vue/forms/segmented#).

## Demo description

Use the segmented control to render multiple-choice lists with single or multiple select. Use it as tabs, as a compact multi-choice UI instead of a checklist and even as an alternative to radio buttons or a select.

Break the monotony of event add/edit forms by mixing it in with other inline fields.

- **Interested in add/edit screens for events?** [Check out how the segmented can be used in an event form →](https://demo.mobiscroll.com/vue/eventcalendar/create-read-update-delete-CRUD#)

## Related demos

- [Check out how the segmented can be used in an event form →](https://demo.mobiscroll.com/vue/eventcalendar/create-read-update-delete-CRUD#)

## Implementation instructions

- Build five form groups: elements with the `mbsc-form-group` class, each with a title in an element with the `mbsc-form-group-title` class and one segmented control under it.
- Put the form groups inside an `MbscPage` component: it gives them and their titles the look of the theme.
- Group the segments with `MbscSegmentedGroup` and give each group its own `name` (`range`, `days`, `app`, `settings`, `org`); a segment is an `MbscSegmented`: `<MbscSegmentedGroup name="range"><MbscSegmented value="day">Day</MbscSegmented> ... </MbscSegmentedGroup>`.
- `select="multiple"` on the group (`<MbscSegmentedGroup name="days" select="multiple">`) switches it from single-select (radio behavior) to multi-select (checkbox behavior).
- Individual segments carry a `value` to identify the selection: `day`, `week`, `month`, `year`.
- Initial selection is set per segment with `:defaultChecked="true"`: `<MbscSegmented value="year" :defaultChecked="true">Year</MbscSegmented>`. When your code needs the selection, bind it on the group with `v-model` instead: a value for a single-select group, an array of values for a multiple-select one.
- Multiple segments can be selected at once only in a multi-select control. In the week, the second (Monday) and the fifth (Thursday) are selected at the start; the texts of the segments are S, M, T, W, T, F, S. In the disabled control the first segment, "Individual", is selected.
- `icon` renders an icon inside a segment, either before its text or, when the segment has no text, as an icon-only segment. The demo uses `material-star`, `material-explore`, and `material-system-update` with a text, and `fa-mail-reply`, `fa-retweet`, `star3` (selected), and `cogs` alone.
- Markup of the icons: `<MbscSegmented value="featured" icon="material-star" :defaultChecked="true">Featured</MbscSegmented>`, and without a text: `<MbscSegmented value="reply" icon="fa-mail-reply" />`.
- `disabled` set on the group disables all of its segments at once: `<MbscSegmentedGroup name="org" :disabled="true">`.
- The same options apply whether the control is used standalone, as tabs, or mixed inline with other form fields — usage context does not change the available options.

## What this demo shows

- This demo shows segmented controls configured for single and multiple selection from predefined options, in five groups: "Single select", "Multiple select", "Text and icon", "Icon", and "Disabled".
- **Single and multiple selection** "Day", "Week", "Month", and "Year" with one selected segment ("Year" at the start), and the days of a week, where several can be selected (Monday and Thursday at the start).
- **Segment content** Segments containing text, icons, or a combination of both ("Featured", "Explore", and "Updates" with an icon before the text).
- **Compact controls** Icon-only segments for space-efficient selections.
- **Control states** Clear visual feedback for selected and unselected segments, along with a disabled segmented control ("Individual", which is selected, "Team", and "Company").
- **Alternative input patterns** The single-select controls work like tabs, radio button groups, or select controls, the multiple-select one like a compact checklist.

## Best for

- **Short option sets** Letting users choose one item from a small group, such as a display mode, status, or preference.
- **Compact multiple choice** Letting users select several options without the vertical space required by a checklist.
- **View switching** Presenting a small set of tab-like views or modes in a single inline control.
- **Icon-based choices** Providing recognizable choices where horizontal space is limited.
- **Inline forms** Mixing concise choices with other fields in add and edit forms, including event forms.
