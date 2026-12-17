Winery Profit Maximization: Demand Estimation & Optimal Pricing (Excel)

Business question

How many bottles should a small winery (about 2,000 cases, or 24,000 bottles, a year) produce, and what price should it charge, to maximize profit next year?

Data
Price (P): average price of a 750 ml bottle, 2014–2023
Quantity (Q): bottles sold per year, 2014–2023
Income (M): U.S. median household income, 2014–2022 (U.S. Census Bureau). 2023 and 2024 are projected at 3% annual growth.
Costs: fixed cost of about $141,000 a year and average variable cost of about $12.44 a bottle (2023 figures adjusted for 3% inflation)
Method
Demand estimation: Ran a multiple linear regression (Excel Data Analysis ToolPak) of quantity on price and income:

Q = -43,437 - 1,039.28·P + 1.4017·M

R² = 0.86, F = 20.7 (p ≈ 0.001)
Higher prices lower demand, and higher household income raises it, which is what economic theory predicts.
Profit function: Rearranged the regression into an inverse demand curve (P as a function of Q) and built the profit function:

Profit = P(Q)·Q - FC - AVC·Q

Optimization using one method:
Profit table and graph: calculated profit for output levels from 1,000 to 40,000 bottles and charted the curve to find its peak.
Results (2024)
Metric	Value
Optimal quantity	~27,000 bottles (~2,250 cases)
Optimal price	~$38.94 per bottle
Projected profit	~$574,000



Demand depends strongly on consumer income, so rising household income gives the winery room to raise prices.
The best output level is slightly above the winery's current capacity, which supports a small expansion.
The price coefficient isn't statistically significant (p ≈ 0.33), so the price recommendation should be checked against more data before acting on it.
For 2024, the profit-maximizing plan is to sell about 27,000 bottles at around $38.94 each, for an estimated profit of about $574,000

Tools
Excel: regression (Data Analysis ToolPak), formula modeling, data tables, charts

<img width="927" height="999" alt="image" src="https://github.com/user-attachments/assets/b9d6c043-b15e-4278-91a2-e4a35b693cbb" />
<img width="1077" height="941" alt="image" src="https://github.com/user-attachments/assets/8a5d3433-a151-42b7-8674-53060e2ec7f3" />



