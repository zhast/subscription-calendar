# Subscription Calendar

The SwiftUI renewal calendar from **OpenRenewals 2.0.1 (build 13)**, packaged with a runnable iOS demo. Turn the paper page, tap a date to see its renewals, or tap the amount for a monthly breakdown.

<p align="center">
  <img src="Docs/light.png" width="30%" alt="January 2027 calendar showing $110.47 due">
  <img src="Docs/detail.png" width="30%" alt="Three renewals on January 12 totaling $31.49">
  <img src="Docs/dark.png" width="30%" alt="The same calendar in dark mode">
</p>

Original design by [Maksym Kunytsia](https://x.com/marten_maxxx) — [Subscription Calendar Interaction](https://x.com/marten_maxxx/status/2135395547121176906)

## Run the demo

1. Open [CalendarDemo.xcodeproj](Demo/CalendarDemo.xcodeproj) in Xcode 27.2 or another compatible Xcode with Swift 6.2 or later.
2. Select **CalendarDemo**, choose an iPhone simulator running iOS 18.6 or later and press **⌘R**.
3. Tap **12**, then **Studio tools** to edit the $14 renewal. Tap an empty date to add an entry. Swipe left for February or tap the month title to return to the demo’s reference date.

The project links the local package. The demo uses nine fictional monthly subscriptions, a reference date of December 29, 2026 and an opening month of January 2027. Changes live in memory and reset on relaunch. No account, external service or project generator is required.

## Use the package

Add `https://github.com/zhast/subscription-calendar` in Xcode with the `main` branch and link the **SubscriptionCalendar** library to an iOS target.

```swift
import SubscriptionCalendar
import SwiftUI

struct CalendarScreen: View {
    var body: some View {
        SubscriptionCalendar(sampleData: true)
    }
}
```

Use `SubscriptionCalendar()` for an empty, session-only calendar starting today. Both modes support adding, editing and removing entries. Amounts are in USD. The current month shows renewals from today onward. Other months show the full scheduled amount. A checkmark means a date has passed. The calendar cannot confirm a payment or cancel a subscription.

## Contribute to the app calendar

Start in [Sources/SubscriptionCalendar/Calendar](Sources/SubscriptionCalendar/Calendar). The filenames correspond to the released app. The [source map](Docs/Source.md) identifies shared files and the small integration boundary.

| Change | Start here |
| --- | --- |
| Month layout, spiral binding, page animation | SubscriptionCalendarView.swift, SubscriptionPageCurl.swift |
| Dates, recurrence, totals | Renewal.swift |
| Day card and renewal rows | SharedDayCard.swift, SubscriptionDaySheet.swift, RenewalList.swift |
| Add, edit and remove | RenewalEditor.swift |
| Colors, type and symbols | Palette.swift, Typography.swift, SubscriptionCategory.swift, SubscriptionIcon.swift |

Open a pull request against `main`. Describe how to reproduce the issue and include a test or before-and-after screenshots for visual changes. Keep demo fixtures and session storage outside the shared folder. Maintainers can port a reviewed change to the matching app files and test it there. Merging here does not change the shipped app automatically.

### Tests

From the repository root, run the package tests and the demo UI tests on an installed simulator. Replace the destination name if needed.

```sh
destination='platform=iOS Simulator,name=iPhone 18 Pro'
xcodebuild test -scheme SubscriptionCalendar \
  -destination "$destination" -parallel-testing-enabled NO
xcodebuild test -project Demo/CalendarDemo.xcodeproj -scheme CalendarDemo \
  -destination "$destination" -parallel-testing-enabled NO
```

The package uses iOS frameworks. Run its tests against an iOS simulator. The app tests also run with **⌘U** in the demo project.

[MIT license](LICENSE) · [Source, screenshots and integration notes](Docs/Source.md)
