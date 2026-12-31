\# Debug Notes – ShopBilling



\## Summary of Fixes



\### Bug 1: First Item Skipped in Subtotal Calculation (`GetSubtotal`)

\* \*\*What was wrong:\*\*

&#x20; ```csharp

&#x20; for (int i = 1; i < items.Count; i++)

&#x20; ```

\* \*\*Root cause:\*\* Lists in C# use 0-based indexing. Starting the loop at `i = 1` skipped the very first element (`items\[0]`) in every cart, causing single-item carts (like Bill 3) to return a subtotal of `0.00` and undercharging multi-item carts.

\* \*\*The fix:\*\*

&#x20; ```csharp

&#x20; for (int i = 0; i < items.Count; i++)

&#x20; ```



\---



\### Bug 2: Null Reference Crash on Missing Coupon (`GetDiscount`)

\* \*\*What was wrong:\*\*

&#x20; ```csharp

&#x20; if (coupon.ToUpper() == "SAVE10" \&\& subtotal > 1000)

&#x20; ```

\* \*\*Root cause:\*\* The `coupon` parameter is nullable (`string?`), and Bill 1 passes `null`. Calling `.ToUpper()` directly on a `null` string threw a `NullReferenceException` at runtime.

\* \*\*The fix:\*\* Used the null-conditional operator (`?.`) so `null` coupons safely evaluate to `false` instead of crashing:

&#x20; ```csharp

&#x20; if (coupon?.ToUpper() == "SAVE10" \&\& subtotal >= 1000)

&#x20; ```



\---



\### Bug 3: Boundary Condition Excludes Subtotals Equal to 1000 (`GetDiscount`)

\* \*\*What was wrong:\*\*

&#x20; ```csharp

&#x20; if (coupon?.ToUpper() == "SAVE10" \&\& subtotal > 1000)

&#x20; ```

\* \*\*Root cause:\*\* Using strict greater-than (`> 1000`) excluded carts whose subtotal was exactly `1000.00` (such as Bill 2: `(50 \* 10) + (500 \* 1) = 1000`), failing to apply the `SAVE10` discount at the minimum threshold.

\* \*\*The fix:\*\* Changed `>` to `>=`:

&#x20; ```csharp

&#x20; if (coupon?.ToUpper() == "SAVE10" \&\& subtotal >= 1000)

&#x20; ```



\---



\### Bug 4: Integer Division Truncating Discount to Zero (`GetDiscount`)

\* \*\*What was wrong:\*\*

&#x20; ```csharp

&#x20; return subtotal \* (10 / 100);

&#x20; ```

\* \*\*Root cause:\*\* In C#, dividing two integer literals (`10 / 100`) performs integer division, which truncates the decimal remainder and evaluates to `0`. As a result, `subtotal \* 0` always returned a `0.00` discount even when the coupon was valid.

\* \*\*The fix:\*\* Replaced integer division with a `decimal` literal (`0.10m`):

&#x20; ```csharp

&#x20; return subtotal \* 0.10m;

&#x20; ```



\---



\### Bug 5: 18% GST Calculated Before Discount (`GetTotal`)

\* \*\*What was wrong:\*\*

&#x20; ```csharp

&#x20; decimal gst = subtotal \* 0.18m;

&#x20; return subtotal - discount + gst;

&#x20; ```

\* \*\*Root cause:\*\* Tax was calculated on the full pre-discount `subtotal` instead of the net taxable amount (`subtotal - discount`), overcharging customers who applied a valid discount (like Bill 2).

\* \*\*The fix:\*\* Subtracted `discount` before multiplying by `0.18m`:

&#x20; ```csharp

&#x20; decimal gst = (subtotal - discount) \* 0.18m;

&#x20; return subtotal - discount + gst;

&#x20; ```



\---



\## AI / Copilot Verification Check

\* \*\*AI Review:\*\* Used AI assistance to review `BillingService.cs` and confirm all five logic and runtime issues across `GetSubtotal`, `GetDiscount`, and `GetTotal`.

\* \*\*Manual \& Output Verification:\*\* Verified the AI-suggested fixes by manually calculating the expected values for all three test cases in `Program.cs` and running `dotnet run --project src/ShopBilling.App`:

&#x20; \* \*\*Bill 1\*\* (`null` coupon, subtotal `1600.00`): Discount `0.00`, 18% GST on `1600.00` = `288.00` → Total \*\*`1888.00`\*\*

&#x20; \* \*\*Bill 2\*\* (`"save10"` coupon, subtotal `1000.00`): 10% Discount `100.00`, 18% GST on `900.00` = `162.00` → Total \*\*`1062.00`\*\*

&#x20; \* \*\*Bill 3\*\* (`"SAVE10"` coupon, subtotal `50.00`): Below `1000` threshold so Discount `0.00`, 18% GST on `50.00` = `9.00` → Total \*\*`59.00`\*\*



