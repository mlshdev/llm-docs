> Snapshot-pinned source payload for Apple SwiftUI snapshot-60aa4980b862; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/swiftui/view/multiseatinvitationsheet(ispresented:originaltransactionid:oncompletion:)

# multiSeatInvitationSheet(isPresented:originalTransactionID:onCompletion:)

**Framework:** StoreKit  
**Kind:** Instance Method  
**Availability:** iOS 27.3+ · iPadOS 27.3+ · Mac Catalyst 27.3+ · macOS 27.3+

Presents the Apple-owned multi-seat invitation sheet, allowing the subscriber to invite others to join their multi-seat subscription.

## Declaration

```swift
@MainActor @preconcurrency func multiSeatInvitationSheet(isPresented: Binding<Bool>, originalTransactionID: UInt64, onCompletion: @escaping @MainActor (Result<Void, any Error>) -> Void = { _ in }) -> some View

```

## Parameters

- `isPresented`: A binding to a Boolean value that determines whether the system displays the sheet. You set the Boolean value to `true` to cause the system to display the sheet. The system sets it back to `false` when the sheet is dismissed or fails to present.
- `originalTransactionID`: The original transaction identifier of the multi-seat subscription being shared.
- `onCompletion`: A closure the system calls after the sheet is dismissed or fails to present. It receives `.success` if the subscriber completes the invitation flow, or `.failure` with `StoreKitError/userCancelled` if the subscriber dismisses the sheet without completing it, or with another error if the sheet can’t be presented.

<a id="discussion"></a>

## Discussion

Use this modifier to let a subscriber invite people to join their multi-seat subscription from within your app. The system presents the sheet when `isPresented` changes to `true`. The system draws the sheet out of process, so setting `isPresented` to `false` doesn’t dismiss a sheet that’s already presented. Your app doesn’t receive details about the invitations the subscriber sends.

To display the sheet using UIKit or AppKit, see `AppStore/presentMultiSeatInvitationSheet(from:originalTransactionID:)`.

The following code example shows a view that displays the invitation sheet when the subscriber taps a button:

```swift
struct InviteMembersView: View {
    let originalTransactionID: UInt64
    @State private var isPresentingInvitationSheet = false

    var body: some View {
        Button("Invite Members") {
            isPresentingInvitationSheet = true
        }
        .multiSeatInvitationSheet(
            isPresented: $isPresentingInvitationSheet,
            originalTransactionID: originalTransactionID
        )
    }
}
```

## See Also

### Interacting with the App Store and Apple Music

- [appStoreOverlay(isPresented:configuration:)](appstoreoverlay%28ispresented_configuration_%29.md): Presents a StoreKit overlay when a given condition is true.
- [manageSubscriptionsSheet(isPresented:)](managesubscriptionssheet%28ispresented_%29.md): Presents the App Store sheet for managing subscriptions.
- [refundRequestSheet(for:isPresented:onDismiss:)](refundrequestsheet%28for_ispresented_ondismiss_%29.md): Display the refund request sheet for the given transaction.
- [offerCodeRedemption(options:isPresented:onCompletion:)](offercoderedemption%28options_ispresented_oncompletion_%29.md): Presents a sheet that enables customers to redeem offer codes that you configure in App Store Connect.
- [musicPicker(isPresented:title:selection:)](musicpicker%28ispresented_title_selection_%29.md): Presents a music picker to select items from the Apple Music catalog and the user’s music library.
- [musicSubscriptionOffer(isPresented:options:onLoadCompletion:)](musicsubscriptionoffer%28ispresented_options_onloadcompletion_%29.md): Initiates the process of presenting a sheet with subscription offers for Apple Music when the `isPresented` binding is `true`.
- [currentEntitlementTask(for:priority:action:)](currententitlementtask%28for_priority_action_%29.md): Declares the view as dependent on the entitlement of an In-App Purchase product, and returns a modified view.
- [inAppPurchaseOptions(\_:)](inapppurchaseoptions%28__%29.md): Add a function to call before initiating a purchase from StoreKit view within this view, providing a set of options for the purchase.
- [manageSubscriptionsSheet(isPresented:subscriptionGroupID:)](managesubscriptionssheet%28ispresented_subscriptiongroupid_%29.md): Presents the App Store sheet for managing subscriptions for a subscription group.
- [multiSeatDataSharingConsentSheet(isPresented:originalTransactionID:onCompletion:)](multiseatdatasharingconsentsheet%28ispresented_originaltransactionid_oncompletion_%29.md): Presents the data sharing consent sheet, where a subscriber decides whether to share account-level data with you.
- [multiSeatInvitationBehavior(\_:)](multiseatinvitationbehavior%28__%29.md): Sets the behavior of the Apple-owned invitation sheet that appears after a customer purchases a multi-seat subscription from a StoreKit view.
- [onInAppPurchaseCompletion(perform:)](oninapppurchasecompletion%28perform_%29.md): Add an action to perform when a purchase initiated from a StoreKit view within this view completes.
- [onInAppPurchaseStart(perform:)](oninapppurchasestart%28perform_%29.md): Add an action to perform when a user triggers the purchase button on a StoreKit view within this view.
- [productIconBorder()](producticonborder%28%29.md): Adds a standard border to an in-app purchase product’s icon .
- [productViewStyle(\_:)](productviewstyle%28__%29.md): Sets the style for In-App Purchase product views within a view.
