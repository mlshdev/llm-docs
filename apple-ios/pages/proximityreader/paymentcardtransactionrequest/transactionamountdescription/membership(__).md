> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/paymentcardtransactionrequest/transactionamountdescription/membership(_:)

# PaymentCardTransactionRequest.TransactionAmountDescription.membership(\_:)

**Framework:** Proximity Reader  
**Kind:** Case  
**Availability:** iOS 18.0+ · iPadOS 18.0+ · Mac Catalyst 18.0+

Charges the customer the amount shown for each payment cycle. Only allowed for [PaymentCardTransactionRequest.TransactionType.purchase](../transactiontype/purchase.md)

## Declaration

```swift
case membership(PaymentCardTransactionRequest.PaymentCycle)
```
