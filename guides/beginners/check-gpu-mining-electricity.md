# Does GPU mining cover its extra electricity cost?

If you already own a gaming PC, you can test mining for a day before deciding whether to keep it running. A profitability ranking can help you choose what to try. The useful number afterward is how much that test added to your own electricity bill.

This guide covers a PC you already own and a test at a flat electricity rate. If you haven't chosen a coin or mining pool yet, start with [Choose your algorithm and coin](02-choose-your-algorithm-and-coin.md) and [Join a mining pool](05-join-a-mining-pool.md).

## Measure two comparable periods

1. **Measure the way you'd normally use the PC.** Plug the tower into a plug-in electricity meter rated for the equipment, then write down the energy it uses in kilowatt-hours (kWh). Use the same length of time you plan to mine. If you'd usually shut the PC down overnight, let it shut down during this measurement.
2. **Measure the mining test at the wall.** Reset the meter and mine for the same length of time. Keep other uses of the PC as similar as possible. If you normally game or work on the PC during that window, include that in both tests. Record the starting time, ending time and total kWh.
3. **Record what the pool credited for those hours.** Look for earnings associated with the test period. A wallet transfer can include mining from earlier days, and your pool may credit earnings before you can withdraw them. If the pool reports amounts before fees, subtract the fees you expect to pay before converting them to your billing currency.

A wall meter captures the whole tower, including power supply losses, fans and the CPU. The graphics driver's wattage reading covers the card. If mining stops during the test, keep the full measurement window. If the pool dashboard goes offline, check the credited earnings once it’s back.

## Compare payout with the extra power cost

Suppose a 24-hour test uses **4.80 kWh** and a comparable day without mining uses **0.84 kWh**. The pool credits **$0.96** for the test period after fees.

| Calculation | Result |
| --- | ---: |
| Extra energy, 4.80 − 0.84 kWh | 3.96 kWh |
| Extra cost at $0.22/kWh | $0.8712 |
| Payout after extra electricity | $0.0888 |
| Highest rate that would leave you even, $0.96 ÷ 3.96 kWh | $0.2424/kWh |

Use the rate your bill charges for each additional kWh, including any per-kWh delivery charges. A fixed monthly fee usually stays the same when you mine for a day. If electricity is cheaper overnight, record the extra kWh in each rate window and multiply each by its own rate before adding them together.

For a flat rate, you can check your numbers with the free [GPU Mining Electricity Break-Even Calculator](https://vexioagency.github.io/pc-hosting-costs/mining-electricity/), built by Ministry of Gaming. Enter energy totals for the two periods, the payout for the mining period and your electricity rate.

## Decide whether to run another test

In the example, a small drop in payout can erase the margin. At $0.85 for the same mining window, the electricity-only result drops to about **−$0.02**. Even the positive result leaves little room for wear, extra cooling or the time it takes to maintain the setup.

Try repeating the test on a different day before deciding. Keep the meter readings and the pool's credited earnings together so you can tell whether a later change came from power usage or payout. If you are thinking of buying a card specifically to mine, include the purchase price and expected resale value in a separate calculation.
