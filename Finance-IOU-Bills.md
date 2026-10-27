# IOU Bills

## Introduction

An **IOU (I Owe You) bill** is used when a service is rendered but the payment is deferred internally — for example, when a staff member receives a service and pays later through salary deduction. IOU bills are tracked separately from patient credit and must be settled or converted to cash.

## Navigation

Main Menu → Financial Transaction Manager → **Float Management** tab

## Issuing an IOU

1. Navigate to `cashier/iou_bill.xhtml`.
2. Select the **recipient** (staff member or internal party).
3. Enter the **amount** and **reason**.
4. Select the associated bill reference if applicable.
5. Click **Save**. An IOU bill is created.
6. Reprint if needed: `cashier/iou_bill_reprint.xhtml`.

## Settling an IOU

When the money for an IOU comes back:

1. Go to **Payment Management** and click **Settle IOUs**. **Available IOUs** lists your open IOUs.
2. Tick the IOU(s) being settled.
3. Under **Add Funds**, choose the **Payment Method**, enter the amount and click **Add**. The fund appears in the **Funds List**. Repeat for a split payment.
   - The funds cannot add up to more than the selected IOUs. If they would, Add shows *"Entered amount cannot exceed the IOU amount. Selected IOUs total …"* and the amount is not added.
4. Click **Settle**. The funds must equal the selected IOUs' total, or Settle refuses with *"Settling Total and Payment Totals do not match"*. On success, *"IOU Settled Successfully"* is shown and the IOUs leave the open list.

## Converting IOU to Cash

1. In the Float Management tab, click **Convert IOU to Cash**.
2. The system opens `cashier/convert_iou_to_cash.xhtml`.
3. Select the IOU bill to convert.
4. Confirm the cash amount received.
5. Click **Save**. A conversion record is created.

## Viewing IOU Conversions

In the Float Management tab, click **My IOU Conversions** → `cashier/my_iou_conversions.xhtml`. Click any entry to view detail at `cashier/view_iou_conversion.xhtml`.

## Technical Reference

| Item | Detail |
|---|---|
| Controller | `IouBillController` |
| IOU bill page | `cashier/iou_bill.xhtml` |
| Settle page | `cashier/settle_iou.xhtml` |
| Convert to cash | `navigateToConvertIouToCash()` → `cashier/convert_iou_to_cash.xhtml` |
| My conversions | `navigateToMyIouConversions()` → `cashier/my_iou_conversions.xhtml` |
| BillType | `IouIssue`, `IouSettle` |
