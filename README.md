# When Money Apps Fail: CFPB Complaints (2020–2026)

## Overview

This project analyzes consumer complaints from the Consumer Financial Protection Bureau (CFPB) Consumer Complaint Database to compare how four money apps (Block, PayPal, Chime and Coinbase) handle customer problems. It asks two questions: what do customers complain about, and how often does a complaint end with money back? Results are presented in three Tableau dashboards built for a general audience. The topic was chosen because of prior work experience at a bank and familiarity with banking data.

**Live dashboards:** [View on Tableau Public](https://public.tableau.com/app/profile/axelle.jimenez/viz/WhenMoneyAppsFail/1_MoneyBack)

## The Dashboards

1. **Money Back:** How often each company's closed complaints end with monetary relief.
2. **Complaint Volume:** Weekly complaints over time, including the January 2025 surge at Block and a zoomed view after it.
3. **What People Complain About:** Share of each company's complaints by issue group, plus a comparison of Block's January 2025 complaints with all other months.

![Dashboard 1 - Money Back](images/dashboard-1-money-back.png)
![Dashboard 2 - Complaint Volume](images/dashboard-2-complaint-volume.png)
![Dashboard 3 - What People Complain About](images/dashboard-3-what-people-complain-about.png)

## Dataset

- **Source:** CFPB Consumer Complaint Database

- **Years Covered:** January 1, 2020 to December 1, 2026 (weekly charts end October 31, 2026 because recent complaints may not be published yet)

- **Companies:** Block (parent of Cash App), PayPal, Chime Financial Inc., Coinbase

- **Product:** Money transfer, virtual currency, or money service

- **Features:** Date received, company, product, issue, company response to consumer

## Methodology

**1. Choosing the Companies and Product:**

Selected apps where people hold or move their own money. Left out Affirm (buy now, pay later is borrowing), SoFi (lending business makes comparison messy) and Robinhood (mainly an investing app). Used Chime Financial Inc. only, since the separate Chime Inc. entry had 192 complaints in an early three-year search.

**2. Downloading and Combining the Data:**

Filtered the CFPB database by company, product and date, then downloaded two date-range batches because the filtered download is limited to 100,000 complaints. Combined the batches with a union in Tableau and checked the row counts against the CFPB totals. The first download covered money transfer, checking or savings, and prepaid card products. The dashboards use the money transfer category only so each company is compared on the same kind of product.

**3. Calculating the Money-Back Rate:**

Defined the rate as complaints closed with monetary relief divided by all closed complaints. Excluded complaints still in progress, since they have no outcome yet.

**4. Analyzing Complaint Volume:**

Counted complaints per week for each company. Found a spike at Block in January 2025, with the jump starting on January 16, the day the CFPB announced an order against Block. Weeks start on Sunday.

**5. Testing January 2025:**

Block received 30,466 complaints in January 2025, more than all other months combined in the data. Recalculated the money-back rate and the issue mix with and without that month to check that one month did not decide the results.

**6. Grouping the Issue Labels:**

Grouped the 17 CFPB issue labels in the filtered data into five plain categories: fraud and unauthorized transactions, other transaction problems, account management, can't get to my money, and fees and customer service. Each label was matched by its exact name.

**7. Building the Heatmaps:**

Calculated each issue group as a percent of that company's complaints, so every company column adds to 100%. Used one color scale from 0 to 100% so the same percentage has the same color on both heatmaps.

## Results

**Money-back rate (money transfer, closed complaints):**

| Company  | Closed Complaints | Closed With Monetary Relief |
| -------- | ----------------- | --------------------------- |
| Coinbase | 6,374             | 28.18%                      |
| PayPal   | 29,560            | 13.96%                      |
| Chime    | 4,141             | 3.79%                       |
| Block    | 58,294            | 0.04%                       |

Leaving out January 2025, Block's rate is 0.08% on 27,828 closed complaints. The other three companies change by less than one percentage point.

**Share of complaints by issue group (excluding January 2025):**

| Issue Group                           | Block | Chime | Coinbase | PayPal |
| ------------------------------------- | ----- | ----- | -------- | ------ |
| Fraud, scams & unauthorized transactions | 49%   | 63%   | 36%      | 38%    |
| Other transaction problems            | 25%   | 24%   | 27%      | 10%    |
| Account management                    | 9%    | 3%    | 5%       | 25%    |
| Can't get to my money                 | 11%   | 5%    | 17%      | 19%    |
| Fees, disclosures & customer service | 7%    | 5%    | 14%      | 8%     |

## Conclusion

**. Money back:** Block reported monetary relief on about 4 in every 10,000 closed money transfer complaints, far below the other three companies. The gap holds when January 2025 is left out.

**. January 2025:** Block's complaint mix changed sharply that month. 91% of its January 2025 complaints were filed under "other transaction problem," compared with 25% in all other months. The peak week had 19,786 complaints.

**. Mix of problems:** Fraud and unauthorized transactions make up the largest share at Chime and Block. At PayPal, 25% of complaints are about account management.

**. Volume:** Since spring 2025, PayPal's weekly complaints roughly tripled, while Block's stayed near 200 a week.

## Limitations

. Complaints are not a representative sample of customers. The CFPB states this in the database.

. Complaint counts are not adjusted for company size, so a larger company will tend to receive more complaints.

. "Closed with monetary relief" is how the company's response was categorized. Refunds made outside the complaint process may not appear.

. The data cannot show why Block's complaints jumped in January 2025. [Consumer Reports](https://www.consumerreports.org/money/-fraud/cfpb-not-giving-money-to-people-scammed-on-zelle-cash-app-a9372236265) linked a surge in Cash App and Zelle complaints to social media posts urging people to file. The CFPB's [order against Block](https://www.consumerfinance.gov/enforcement/actions/block-inc/) was announced the same week, and Block disputes the findings.

. The fraud group includes the CFPB's combined label "Unauthorized transactions or other transaction problem," so it is not all fraud.

. Issue groups are custom categories built from the CFPB's issue labels.

. Block's numbers cover the whole company, not only Cash App. PayPal's include Venmo. Chime's numbers cover only its money transfer complaints, not its bank accounts.

. Chime's one-week spike of 588 complaints (week of October 5, 2025) is unexplained.

## Future Improvements

. Test whether Block's money-back rate changed after its 2025 CFPB order, using PayPal, Chime and Coinbase as a comparison group over the same dates. The result would be an association, since complaint data alone cannot rule out other changes at the CFPB or in how complaints are coded.

## Skills & Tools

. Tableau Public: calculated fields, table calculations, dashboards

. Data filtering and combining files (union) from a public government database

. Sensitivity checks (results with and without January 2025)

. Data visualization design for a general audience
