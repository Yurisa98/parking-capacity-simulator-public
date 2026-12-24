# Yard Parking Capacity Planner

Open `index.html` in a browser to compare layouts. The example below checks geometric fit only. Use site-specific dimensions for planning.

## Check a back-to-back layout

Select **Back-to-back** and **Double-loaded**. Set each stall to 2.5 m wide and 5 m deep, the aisle to 4 m, and each block to 4 cars across and 1 deep.

| Zone length | Zone width | Expected stalls |
| --- | --- | ---: |
| 24 m | 14 m | 16 |
| 23.9 m | 14 m | 8 |
| 24 m | 13.9 m | 0 |

At 24 m, two 10 m blocks fit along the length with a 4 m aisle between them. Across the width, two 5 m rows share a 4 m aisle. That gives 2 blocks per row × 4 stalls × 2 rows = 16 stalls.

Reducing the length by 0.1 m removes one block from each row. Reducing only the width by 0.1 m prevents the complete double-loaded module from fitting. The zero applies to this configuration only.
