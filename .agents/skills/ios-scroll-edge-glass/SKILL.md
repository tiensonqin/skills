---
name: ios-scroll-edge-glass
description: Build or fix native iOS SwiftUI screens with Liquid Glass controls over scrolling content. Use for hard-edged header tint, safe-area seams at the status bar or home indicator, missing blur below a floating composer, or scroll-to-bottom and keyboard regressions around translucent bars.
---

# iOS Scroll Edge Glass

Keep scrolling content visible through the blurred area behind floating controls. Reserve enough scroll space for the first and last items to clear those controls at the ends of the scroll range.

## Set up the scroll edges

- Keep the existing navigation and toolbar when its native effect gives the requested result. For custom SwiftUI chrome on iOS 26 and later, attach `safeAreaBar(edge:spacing:content:)` to the vertical scrolling view for each custom bar. The bar reserves scroll space and registers the associated edge effect. Include the status-bar or home-indicator inset in the registered bar when the viewport owns those insets. [Apple safeAreaBar documentation](https://developer.apple.com/documentation/swiftui/view/safeareabar%28edge%3Aalignment%3Aspacing%3Acontent%3A%29-9hwgb)
- Start with the automatic effect. If the header looks like an opaque band, or text stays sharp immediately below a floating composer, try `.scrollEdgeEffectStyle(.soft, for: [.top, .bottom])` and inspect both edges. Use native glass for the floating controls. Keep the area behind them free of extra background colors and opacity ramps when the requested look is the system effect. [Apple scroll-edge guidance](https://developer.apple.com/design/human-interface-guidelines/scroll-views)
- Trace which container owns the safe area. With nested navigation or paging, the vertical scroll view can be ready to underlap the bars while its parent clips it at the status bar or home indicator. Extend the actual clipping viewport as needed. When an outer container supplies hardware insets, capture them before extending the viewport, apply them once to keep controls tappable, and ignore only the relevant `.container` edges so the keyboard can still resize the layout.
- For older releases supported by the app, use `safeAreaInset` with the system material where needed. Keep the deployment target and the layout for other platforms unless the task calls for changing either.

This SwiftUI pattern fits an edge-to-edge viewport that receives its insets from an outer host. Pass in zero for an edge when the host already reserves that space for the bar.

```swift
import SwiftUI

@available(iOS 26.0, *)
func glassHistory<History: View, Header: View, Composer: View>(
    insets: EdgeInsets,
    @ViewBuilder history: () -> History,
    @ViewBuilder header: () -> Header,
    @ViewBuilder composer: () -> Composer
) -> some View {
    history()
        .safeAreaBar(edge: .top, spacing: 0) {
            header().padding(.top, insets.top)
        }
        .safeAreaBar(edge: .bottom, spacing: 0) {
            composer().padding(.bottom, insets.bottom)
        }
        .scrollEdgeEffectStyle(.soft, for: [.top, .bottom])
        .ignoresSafeArea(.container, edges: [.top, .bottom])
}
```

## Keep the end of the conversation reachable

- With a chat that should open at the latest message, use `ScrollPosition(edge: .bottom)` on iOS 18 and later. Follow the bottom edge as content, composer height, or the keyboard changes while the reader is following the latest message. Pause that behavior when the reader scrolls back. Resume when they reach the bottom or use the jump-to-latest control. [Apple ScrollPosition documentation](https://developer.apple.com/documentation/swiftui/scrollposition)
- Base the bottom threshold on the unobstructed reading area. When the reported `visibleRect` includes the bottom inset, subtract `contentInsets.bottom` from `visibleRect.maxY` before comparing it with `contentSize.height`. Verify where the jump control lands relative to the composer. [Apple ScrollGeometry documentation](https://developer.apple.com/documentation/swiftui/scrollgeometry)

## Verify with visible content

- Scroll a long message or list through the top and bottom bars. Check for softened detail behind the title and below the composer, all the way to the home-indicator area. Look for a hard band, a duplicate material layer, or a change in the backdrop at the hardware safe-area bounds.
- Scroll to both ends. Check that the first row can clear the header and the final line and its actions can clear the composer. Repeat at the bottom with the keyboard shown and hidden, including with a multiline input if it is supported.
- Scroll away from the bottom, then resize the viewport or receive a message. Check that the reader stays in place and can jump back. If the app has a paged chat, check that leaving the page dismisses the keyboard when intended and preserves the draft.
- Inspect screenshots while scrolled and at the settled bottom. A screenshot with little or no content behind a bar cannot confirm the blur. Check the target device when available and preserve the system's Reduce Transparency behavior.
