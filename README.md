# Quantium Job Simulation: Chips Category Analysis

This is my work from the Quantium data analytics job simulation on Forage. The setup is simple: Quantium works with a supermarket client, and the category manager for chips (Julia) wants to understand who buys chips and whether a new store layout that was trialled in three stores actually worked. I did the analysis in Python and wrote up the results as a short report for her.

There are two parts. Task 1 is about customers, Task 2 is about the trial.

## The data

- `QVI_transaction_data.xlsx`: 264,836 chip transactions from July 2018 to June 2019 (date, store, loyalty card, product, quantity, sales).
- `QVI_purchase_behaviour.csv`: 72,637 loyalty card customers, each with a life stage (for example Young Singles/Couples, Retirees) and a segment (Budget, Mainstream, Premium).
- `QVI_data.csv.zip`: the cleaned and merged dataset that Quantium gave for Task 2.

## Task 1: Who buys chips

### Cleaning

The data was mostly clean, no missing values, but there were a few things to fix before I could trust any numbers:

- The dates were in Excel number format, so I converted them to real dates.
- Salsa products were in the data. They are not chips, so I took them out.
- One loyalty card (226000) bought 200 packets in a single transaction, twice. That looks like a business buyer, not a normal shopper, so I removed it.
- I checked for missing days and found only one, 25 December 2018. Shops are closed on Christmas so that makes sense.
- I pulled the pack size (in grams) and the brand out of the product name, and merged brand names that were spelled differently (for example `Dorito` and `Doritos`, `Red` and `RRD`).

### What I looked at

For every life stage and segment I calculated total sales, number of customers, packets per customer and average price per packet. Then I picked one group to look at more closely and compared it with everyone else.

### What I found

- The biggest sales come from Budget Older Families, Mainstream Young Singles/Couples and Mainstream Retirees.

![Total sales by segment](images/sales_by_segment.png)

- For Young Singles/Couples and Retirees, the high sales mostly come from having a lot of customers. Families buy more packets per person, but there are fewer of them.

| Customers per segment | Packets per customer |
|---|---|
| ![Customers per segment](images/customers_by_segment.png) | ![Packets per customer](images/units_per_customer.png) |

- Mainstream Young and Midage Singles/Couples pay more per packet than Budget and Premium customers of the same life stage. A t-test showed this difference is very unlikely to be random (p-value close to zero), and with this many transactions that is not surprising, the more useful part is that they are less price sensitive.

![Average price per packet](images/price_per_unit.png)

- Compared with all other customers, Mainstream Young Singles/Couples are about 23% more likely to buy Tyrrells, 22% more likely to buy Twisties and 21% more likely to buy Doritos. Tostitos and Kettle come right after.
- They also lean towards bigger packs. 270g is the strongest (about 27% more likely than other customers), then 380g and 330g. Small packs like 70g and 90g they buy about half as often as everyone else.

An affinity of 1.0 means they buy it as much as everyone else, so the orange bars are what this group buys more of:

![Brand and pack size affinity](images/brand_pack_affinity.png)

## Task 2: Did the new layout work?

The new layout was trialled in stores 77, 86 and 88 from February to April 2019. The question was if sales went up because of the layout, or just because of normal ups and downs.

### How I did it

1. I kept only stores that had data for all 12 months (259 stores).
2. For each trial store I looked for a "twin" control store. I compared every store with the trial store over the pre-trial months (July 2018 to January 2019) on two things: total sales and number of customers. For each one I calculated how well the monthly pattern moves together (Pearson correlation) and how close the actual numbers are (a magnitude score from 0 to 1). The store with the best average score became the control.
   - Store 77 → control 233
   - Store 86 → control 155
   - Store 88 → control 237

   Here is store 77 and its control 233 before the trial. They move together quite well, which is what you want from a control store:

   ![Store 77 vs control 233 before the trial](images/store77_vs_control_pretrial.png)

3. The control store is never exactly the same size, so I scaled it so its pre-trial total matched the trial store. After scaling, the control store tells you roughly what the trial store would have done without the new layout.
4. For each month I calculated the percentage difference between the trial store and its scaled control. I used the pre-trial months to see how big that difference normally is (the standard deviation), and divided each trial month by it to get a t-value. With 7 pre-trial months the 95% cut-off is about 2.36, so anything above that I counted as a real change.

### Results

t-values for each trial month (above 2.36 = significant):

| Trial store | Control | Sales Feb / Mar / Apr | Customers Feb / Mar / Apr |
|---|---|---|---|
| 77 | 233 | -0.64 / **2.95** / **5.93** | -1.46 / **6.16** / **15.14** |
| 86 | 155 | 1.38 / **6.68** / 0.83 | **4.04** / **5.37** / 1.80 |
| 88 | 237 | 0.39 / **3.38** / 2.00 | 1.06 / **5.36** / 1.08 |

In plain words:

- **Store 77:** sales and customers were clearly higher in March and April. Sales were about 36% above the control in March and 72% in April. Store 77 is a small store though (around $250 of chip sales a month), so a handful of extra customers already makes a big percentage.
- **Store 86:** more customers in February and March, but sales only went up significantly in March (about 27%). More people came to the aisle, but it didnt always turn into more sales.
- **Store 88:** a significant jump in March for both sales (about 26%) and customers. April was higher than the control too but not past the cut-off.

In the charts below, the orange dashed line is what the control store says the trial store "should" have done, the grey band is the normal range (95%), and the green area is the trial. When the actual line goes above the grey band during the trial, that's a real lift.

![Store 77 sales vs expected](images/store77_trial_sales.png)

![Stores 86 and 88 sales vs expected](images/store86_88_trial_sales.png)

Customers, same idea (blue is the trial store, orange is the control):

![Customers in the trial stores](images/trial_customers.png)

So all three stores showed a real lift at least in March, and in every store the increase came mostly from more customers, not from the same customers spending more.

## My recommendation

I recommended rolling out the new layout to more stores, since it brought more customers into the chip aisle in all three trial stores. I also suggested a closer look at stores like 86, where more people came but sales didn't follow as much, and to put the brands and pack sizes that Mainstream Young Singles/Couples like (Tyrrells, Twisties, Doritos, 270g packs) somewhere they will see them.

## Limitations and what I'd do differently

- Each trial store is compared with only one control store, over only 7 pre-trial months. One odd month in the control store can move the result a lot. Using a few control stores together would be more stable.
- The trial is only 3 months long, so I can't say if the effect lasts or if it was just people noticing something new.
- In my first version I used the absolute difference for store 77 sales, which made the pre-trial variation look smaller than it is and the t-values too big (5.63 and 11.34 for March and April). I fixed it later, the numbers above are the corrected ones and March and April are still significant.
- When I first cleaned the brand names some were still split by capital letters (`Doritos` and `DORITOS` counted as two brands). I changed it to uppercase everything before merging, the top brands stayed the same.
- The t-test in Task 1 has a huge sample, so almost any difference would be "significant". The size of the difference matters more than the p-value there.

## Files

- `Task1.ipynb`: cleaning, customer segments, price t-test, brand and pack size affinity
- `Task2.ipynb`: control store matching, scaling, significance tests and charts
- `data/`: the raw and cleaned data (Task 2 reads the zip directly, no need to unzip)
- `images/`: the charts used in this README, exported from the notebooks
- `report.pdf`: the final report for Julia
- `certificate.pdf`: my Forage completion certificate

## Tools

Python (pandas, NumPy, Matplotlib, seaborn, SciPy), Jupyter, and PowerPoint for the report.
