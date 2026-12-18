# Banner Schedule

**Gacha Time! 1.0** adds **Stop banner** to the calendar. For a new server, first enable [default sets](Default-Banners). For multi-part events, see [Events and simulation](Events-and-Simulation). The calendar walkthrough below uses the 4.2 controls.

**Gacha Time! 1.0** adds **Stop banner** to the calendar. For a new server, first enable [default sets](Default-Banners). For multi-part events, see [Events and simulation](Events-and-Simulation). The calendar walkthrough below uses the 4.2 controls.

Plan banner lineups on a calendar, control automatic rotation, and save reusable schedules.

**For 4.2.5 and later · Fabric and NeoForge · Minecraft 1.21.1.** The calendar arrived in 4.2; this guide shows the updated move and resize controls. Images and GIFs were captured from the **4.2.6 in-game UI** with demonstration data on 27 November 2026.

![Banner calendar with four parallel tracks](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/schedule42/calendar.png)

## Open the calendar

Open **Banner schedule** from the banner editor toolbar or **Admin Tools**. Use an operator account or a role with **`cobblegacha.banners.rotation`**. See [Permissions and Roles](Permissions-and-Roles) for delegated moderator access.

The left navigation has three sections:

| Section | Use it to |
|---|---|
| **Calendar** | Add, move, resize and review scheduled banners. |
| **Rotation** | Set automatic rotation, the active limit and banner availability. |
| **Presets** | Preview, edit and reuse saved lineups. |

**All displayed schedule times are UTC.** Your computer's local timezone does not change the calendar labels. Permanent banners are managed outside this limited-banner calendar and do not use a place in its active limit.

## Schedule your first banner

1. Open **Rotation → Manage banners** and make sure the banner is **Scheduled** or **Automatic**. Newly created and duplicated banners start as **Draft**.
2. Return to **Calendar**. Choose **Day** or **Week**, then use the date arrows or **Today** to find the time window.
3. Choose **Add banner**. Search by banner name or ID, or scroll the banner grid.
4. Select a banner and choose **Schedule selected**, or drag it directly onto the calendar.
5. Set its start time, duration and track. Adjust the card as needed using the controls below.
6. Choose **Review changes**, check the summary, then **Publish schedule**.

Adding or editing a card changes your local plan. **The server schedule changes only when you publish.**

![Searchable banner browser with artwork and matching filter counts](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/schedule42/banner-browser.png)

The browser shows multiple banners at once. Scroll with the mouse wheel or drag its scrollbar. If you have more than four parallel tracks, scroll the calendar to view the remaining tracks.

## Move and resize cards

| Gesture | Result |
|---|---|
| **Left-click a card** | Open its exact time and duration editor. |
| **Hold left mouse and drag** | Move the card while preserving its duration. Drag vertically to change tracks. |
| **Hold right mouse and drag horizontally** | Shorten or extend the card while keeping its start time and track fixed. |
| **Hold Shift while dragging** | Use finer placement without magnetic edge snapping. |
| **Escape while dragging** | Cancel the gesture and keep the original card. |

### Move and align

The full card follows the proposed position while you drag. Nearby start and end times snap together, and an **Aligned** guide marks the matching edge. This makes it easier to place one banner immediately after another or line up banners on parallel tracks.

![Left-dragging a banner onto another track and aligning it with the end of its neighbour](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/schedule42/move-banner.gif)

*The L marker identifies the held left mouse button. The example stays local until published.*

### Change the length

Right-drag a card to change its end time. Its start and track stay fixed, and the status line previews the proposed duration and times. You can begin the gesture anywhere on the card; you do not need to grab a tiny edge handle.

![Right-dragging first extends a banner and then shortens it without moving its start](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/schedule42/resize-banner.gif)

*The R marker identifies the held right mouse button. Here the banner expands and then contracts while retaining its 02:00 UTC start.*

Day view uses **15-minute** drag steps. Week view uses **one-hour** steps. Shift gives **one-minute** control in Day view and **15-minute** control in Week view. Magnetic snapping can match a neighbouring boundary exactly even when that boundary is between grid steps.

A move between tracks without horizontal movement preserves the original exact start time. Moving never changes the stored duration. A card extending beyond the visible day may be clipped by the viewport; check its end time or switch to Week view to see more of the range.

### Set exact values

Left-click a card to open the focused editor. Enter the start in **`YYYY-MM-DD HH:MM`** format, set the duration in hours, and choose a track. Decimals are supported: `0.5` means 30 minutes. Choose **Save card** to update your plan or **Remove** to remove that future card without deleting the banner definition.

![Exact UTC start, duration and track controls](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/schedule42/card-editor.png)

### Invalid positions and running banners

A red preview explains a conflict before you release. Dropping in an invalid position keeps the original card unchanged. Two cards cannot overlap on the same track; use another track for simultaneous banners, within the active limit.

A manually running banner occupies capacity until its current end time and cannot be moved or resized on this calendar. Hover over cards for their status and exact times. Dragging an automatic forecast converts it into a fixed scheduled card in your local plan.

## Automatic rotation

Open **Rotation** to control how ready automatic banners fill free places between explicit scheduled events.

![Automatic rotation settings and banner availability management](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/schedule42/rotation.png)

| Setting | What it controls |
|---|---|
| **Automatic rotation** | Enable automatic lineups or use explicit schedules without automatic filling. |
| **Active banner limit** | Maximum limited banners active together, including automatic, explicitly scheduled and manually started banners. Range: **1–12**. Permanent banners do not use a place. |
| **Rotation duration** | Hours each automatic lineup stays active. Range: **1–720 hours**. Individual calendar cards retain their own durations. |
| **Upcoming banners** | Number of future automatic banners shown in the Upcoming preview. Range: **0–30**. This does not increase the active limit. |
| **Run when free** | Allow blocked or expired, unstarted schedules to be queued for a free place with their configured duration. |
| **Keep end time** | Keep the original time window. A schedule whose whole window was missed can be skipped. |

Explicit schedules reserve capacity when automatic previews are calculated. Lowering the active limit can stop excess active banners, with automatic banners removed first. Review the change before publishing.

## Banner availability and filters

Choose **Manage banners** to select one or more banners and set their availability together.

![Availability grid with All, Ready and Drafts filters and bulk mode buttons](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/schedule42/availability.png)

| Availability | Behaviour |
|---|---|
| **Draft** | Kept out of rotation and cannot be started or scheduled. Use while preparing a banner. |
| **Scheduled** | Runs when explicitly started or scheduled. It does not automatically fill rotation slots. |
| **Automatic** | Can also fill unused automatic rotation places. |

Availability changes are staged with the rest of your plan and require **Review changes → Publish schedule**.

The filters show live matching counts and work with the search field:

- **All** includes Draft, Scheduled and Automatic banners.
- **Ready** includes Scheduled and Automatic banners.
- **Drafts** includes only Draft banners.

If every banner is ready, **All and Ready correctly show the same list**. Their counts make this visible. A banner can be ready for rotation while still needing valid reward pools; availability does not replace reward validation. See [Banner Reward Pools](Banner-Reward-Pools).

## Save and reuse presets

### Preview a saved lineup

Open **Presets** and select a saved schedule. The right panel previews its cards and parallel tracks before you load it. Scroll inside the preview to see additional tracks if needed.

![Saved schedule library with calendar preview](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/schedule42/preset-preview.png)

Selecting a preset for preview does not replace your working calendar or change the live server schedule.

### Create or edit a preset

Choose **Create preset** and select a starting point:

| Starting point | Contents |
|---|---|
| **Current edits** | The cards and settings in your working calendar. |
| **Capture server lineup** | The server's future scheduled cards and automatic forecast, with the current automatic lineup used when no future cards are available. |
| **Empty schedule** | A fresh lineup to arrange yourself. |

You can also select a saved preset and choose **Edit copy**.

In the dedicated preset editor, add, move, resize or remove cards using the same calendar controls. Arrange the lineup, enter its name, then choose **Save preset**. Add at least one banner before saving.

![Opening Edit copy, rearranging a preset and entering a new name before saving](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/schedule42/edit-preset.gif)

*This example shows the separate preset workspace. Saving a preset stores the reusable lineup without publishing the live schedule.*

Preset names can contain **1–48 characters**. Up to **20 presets** are supported. Saving an existing name replaces that preset; use a different name to keep both. **Cancel** returns to the library and restores the calendar you were working on before entering the preset editor.

Presets retain banner references, relative time gaps, durations, tracks and rotation options. Banner reward definitions and availability choices are not copied. Templates may include Draft banners while you prepare a future event, but those banners must be made ready before publishing them as a live schedule.

### Use a preset

Select a preset and choose **Use this schedule**. Its cards and rotation settings are staged in your calendar, while your current availability choices are kept.

The first card is moved **five minutes into the future**, and subsequent cards keep their relative spacing. Check the resulting UTC times, adjust anything needed, then choose **Review changes → Publish schedule**. Reusing a preset later loads it relative to the new time; it does not retain old calendar dates.

**Delete preset** removes the saved template without changing the running server schedule.

## Review and publish

![Schedule review showing fixed events, active limit and availability changes](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/schedule42/publish-review.png)

The review summarises fixed events, the active limit, automatic rotation and availability changes. **Publish schedule** replaces the server's future schedule with the reviewed plan.

The server checks permissions, availability, future start times, durations, track overlaps and the active limit, including manually running banners. Each saved banner can have **one explicit future card** on a plan. Card durations range from **one minute to 30 days**.

If another administrator or the scheduler changed the server state while you were editing, publishing can be refused with a reload message. **Discard edits → Reload schedule** replaces your local plan with the current server schedule; review it before making new changes.

For a network using shared settings, schedules, rotation settings and presets are included in the **`banners`** sharing category. See [Network Sync and PostgreSQL](Network-Sync-and-SQL).

## Quick answers

**My new banner does not appear in automatic rotation.** Check that it is Automatic, then publish the availability change. New and copied banners start as Draft.

**All and Ready show the same banners.** This is expected when the matching banners contain no Drafts. Ready includes both Scheduled and Automatic.

**I can edit a preset but cannot publish it.** Check for Draft or deleted banners, past start times, overlaps and capacity occupied by manually running banners. Saving a template does not make its banners ready.

**I left the menu open and its start time has passed.** Update the card to a future UTC time, or stage the preset again before publishing.

**I have more tracks than I can see.** Scroll the calendar or drag its vertical scrollbar. The active limit controls the number of tracks.

## About the media

These are actual 4.2.6 Minecraft UI captures with example banners, times and settings, recorded on **27 November 2026**. The GIFs are silent. L/R cursor markers identify the mouse button held during a gesture. Examples demonstrate local editing; no live server schedule was published during recording. Captured values are examples, not recommended server balance settings.

[Banner Editor](Banner-Editor) · [Permissions and Roles](Permissions-and-Roles) · [Feature GIF Gallery](Feature-GIF-Gallery)
