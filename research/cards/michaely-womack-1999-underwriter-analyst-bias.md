# Michaely and Womack (1999), "Conflict of Interest and the Credibility of Underwriter Analyst Recommendations"

Review of Financial Studies 12(4), pp. 653–686. DOI 10.1093/rfs/12.4.653. Peer-reviewed journal article. We read the full published text (34 pages) on ResearchGate, publication 5216794. The Oxford Academic page gave the abstract only. Page numbers below are journal pages (journal page = PDF page + 652).

A second source adds the horizon pattern of forecast bias. We opened it in full:
- **RTW04:** Richardson, S., Teoh, S.H. and Wysocki, P.D. (2004), "The Walk-down to Beatable Analyst Forecasts: The Role of Equity Issuance and Insider Trading Incentives", Contemporary Accounting Research 21(4), pp. 885–924. Copy of the journal article filed with the Kentucky Public Service Commission. Journal pages.

## Claim
Buy recommendations from the analyst of the lead underwriter are biased. The stocks they recommend do worse than the stocks that unaffiliated brokers recommend, before, at and after the recommendation date. The market does not see the full extent of the bias (abstract, p. 653). The same bank picks better when it did not underwrite the issue, so the cause is the underwriting tie and not skill (p. 657).

## Method
**Test.** Two hypotheses compete (pp. 655–656). Under superior information, the underwriter's analyst knows more from due diligence, so the market reacts more to the recommendation and the stock does better afterwards. Under conflict of interest, the analyst helps the bank's client, so the recommendation is too positive and the stock does worse afterwards.

**Return measure (Eq. 1–2, p. 667).** Size-adjusted buy-and-hold excess return of stock i from day a to day b:

```latex
ER_i^{a \to b} = \prod_{t=a}^{b}(1 + r_{it}) - \prod_{t=a}^{b}(1 + r_{size,t}), \qquad PER_{a \to b} = \frac{1}{n}\sum_{i=1}^{n} ER_i^{a \to b}
```

`r_size` is the return of the matched CRSP size decile. Intuition: the stock's compounded return minus that of firms of the same size. The event window is days −1 to +1. A month is 21 trading days. The t-statistics use the cross-sectional variance and assume independence (Table 5 note, p. 669).

**Regressions (White standard errors).** Eq. 3 (p. 668) explains the 3-day return. Eq. 4 (p. 670) explains the pre-event return. Eq. 5 (p. 672) explains the 1-year post-event return. Each has a dummy `UR = 1` for a lead-underwriter recommendation, log size, and days since the IPO. Eq. 6 (p. 677) explains the 2-year return from the first trading day with two dummies: `Self` (own underwriter recommends) and `Other` (an unaffiliated broker recommends).

**Survey (pp. 682–683).** The authors asked 31 professionals with an MBA and at least 4 years in investment banking or investment management to choose between a conflict-of-interest and a selection-bias explanation. 26 answered.

## Data
- 391 US IPOs in 1990–1991 from Investment Dealers Digest. Firm-commitment equity only, offer size $5 million or more. Returns from CRSP (p. 660).
- Recommendations from First Call within one year of the IPO. Only initiations and changes count, not reiterations (pp. 662–664).
- 360 recommendations on 200 firms. 191 firms (49 percent) have none. Only 3 of the 360 are "sell" (pp. 664–665, Table 3).
- 214 buy recommendations: 112 by the lead underwriter, 102 by other brokers (Table 4, p. 666).
- "Underwriter" means the lead manager only. The authors argue that co-managers do not carry the same tie (p. 664).

## Result
**Recommendation counts.** In the month after the quiet period, lead underwriter analysts issue 50 percent more buy recommendations on the IPO than other brokers (p. 657). 67 percent of underwriter buys come in the first two months, against 49 percent for others (p. 665).

**Around the buy recommendation (Table 5, p. 669).**

| Window | Underwriter (N = 112) | Unaffiliated (N = 102) | Test of difference |
| --- | --- | --- | --- |
| Prior 30 days, mean | −1.6% | +4.1% | t = 2.36 |
| 3-day event, mean | +2.7% | +4.4% | t = 1.55 |
| Event + 3 months, mean | +3.6% | +12.5% | t = 2.43 |
| Event + 6 months, mean | +3.2% | +13.8% | t = 1.69 |
| Event + 12 months, mean | −5.3% | +13.1% | t = 2.29 |
| Event + 12 months, median | −11.6% | +3.5% | z = 2.71 |

- 60 percent of underwriter-recommended stocks fell in the 30 days before the recommendation, against 34 percent for unaffiliated ones (p. 670). Footnote 7 adds that 51 percent of underwriter recommendations are on firms that fell more than 20 percent from the offer price (p. 681).
- Eq. 3: `UR` coefficient −2.8 (t = −1.78) on the 3-day return, significant at 10 percent (pp. 668, 670). The market discounts underwriter buys, but only in part.
- Eq. 4: `UR` coefficient −6 (t = −2.37) on the pre-event return (p. 670).
- Eq. 5: `UR` coefficient −15.5 (t = −1.97) on the 1-year post-event return, with size, time, first-recommendation and industry controls (p. 672). The univariate gap is 18.4 points (p. 671).

**From the IPO date, by source of buy recommendation (Table 6, p. 674).**

| Group | N | 1-year mean | 2-year mean | 2-year median |
| --- | --- | --- | --- | --- |
| No recommendation | 191 | −5.4% | −2.3% | −36.8% |
| Underwriter only | 63 | −0.1% | −18.1% | −51.9% |
| Both | 41 | +36.1% | +33.6% | −8.8% |
| Unaffiliated only | 44 | +34.4% | +45.0% | +23.1% |

- Underwriter only minus unaffiliated only, 2 years: mean −63.2 points (t = −2.31), median −75.0 points (z = −2.90) (Table 6 Panel B, p. 674).
- 30 percent of underwriter-only IPOs beat the market over two years, against 57 percent of unaffiliated-only IPOs (p. 676).
- Eq. 6: `Other` +30 (t = 2.09), `Self` −0.17 (t = −1.33, not significant), size +11 (t = 1.98), R² 32 percent, N = 382 (p. 677). The authors read this as: the unaffiliated view predicts, and the underwriter view adds nothing (p. 676).
- For 12 of 14 banks, the IPOs they recommend but did not underwrite do better than their own. The authors reject equality with t = 2.76 (p. 677).

**Robustness (Table 7, p. 679; p. 680).** With only buys in the first two months (75 against 50), the 1-year post-event return is −5.4 against +12.3 percent (t = 1.70). With only underwriters that report to First Call (110 against 85), it is −7.5 against +7.4 percent (t = 2.04). A cross-check in Investext found 2 and 3 missed recommendations in the two key groups.

**Why (pp. 680–683).** The data fit both a strategic conflict and a cognitive bias (selection, "inside view", anchoring to the offer price). The survey favours the conflict: 23 of 26 respondents (88 percent) chose it. So did 10 of 13 investment bankers (Table 8, p. 682).

**Earnings forecasts, as reviewed in the paper (pp. 655–656, not tested by it).** Lin and McNichols (1997) and Dugar and Nathan (1995) find more positive forecasts from affiliated analysts, but not significant, and "as accurate". Dechow, Hutton and Sloan (1997) find significantly more optimistic long-term estimates from affiliated analysts. We did not open these three papers.

**Optimism grows with horizon (RTW04).** RTW04 builds a monthly median consensus from I/B/E/S individual forecasts, 1984–2001. The forecast error is actual EPS minus the median forecast, scaled by the price at the start of the period. A negative error means optimism (Eq. 1, pp. 895–896). In all five subperiods the first median forecast of the year is optimistic, and it becomes less optimistic as the announcement nears (pp. 896–897, Figure 1 p. 898). After 1991 the median turns pessimistic close to the date: in Month −2 for 1992–94 and Month −3 for 1995–97 and 1998–2001. The Month 0 median error is one cent after 1992 (p. 897). The authors link the late pessimism to firms and insiders that sell stock after the announcement: the last forecast is pessimistic for 66 percent of Seller firms against 54 percent of Purchaser firms (p. 904).

## Limits
- The sample is US equity IPOs in 1990–1991, with 112 and 102 buy recommendations. It is not bond research and not seasoned issuers. A high yield bank analyst covers a bond that the bank may have placed, which is the analogous tie, but the paper does not test it.
- The paper measures recommendation returns, not forecast errors of revenue or EBITDA. F14.12 weights numbers, not opinions. So the paper supports a penalty on affiliated numbers by analogy only. The forecast studies that it reviews are mixed on accuracy (pp. 655–656).
- The paper shows a bias in direction (too positive), not a larger error variance. A doubled variance under F14.12.4 is our choice, not a number from the paper.
- The t-statistics assume independent returns, and many IPOs cluster in 1991 (Table 1, p. 661). The `Self` coefficient in Eq. 6 is not significant.
- The data predate the US research reforms of the 2000s. We did not open a study that tests the bias after them.
- The survey has 26 respondents. The text says "only 3 of 13 (73%)" bankers chose selection bias (p. 682). The figure 73 percent does not match 3 of 13 and looks like a typo for 77 percent of bankers who chose the conflict.
- RTW04 covers equity EPS forecasts of US firms. The 1990s pessimism near the date is a quarterly guidance effect. It may not carry to EBITDA forecasts of private or bond-only issuers.

## Use for F14.12 (what we decide, not what the sources say)
1. Keep F14.12.4. Tag a house as affiliated if it led or arranged the issuer's debt. The paper supports the lead role in particular (p. 664).
2. Model the conflict as bias before variance. Give an affiliated house a separate bias term `b_h` on its own line and horizon, and shrink it toward the mean of affiliated houses, not of all houses. Keep the doubled variance as a cold-start prior.
3. Estimate `b_h` per horizon, as F14.12.1 already requires. RTW04 shows that the sign of the bias can change with horizon, from optimism at 12 months to pessimism in the last 2 or 3 months.

**Falsifiable test.** On the step 16 record, split street errors of EBITDA at 4 and 8 quarters by affiliation. Test two claims: (1) the mean error of affiliated houses is more optimistic than that of unaffiliated houses, (2) its error variance is larger. If (1) holds and (2) fails, replace the doubled variance in F14.12.4 with an affiliation bias term. If neither holds after 8 scored forecasts per line, drop F14.12.4.

## Section touched
`docs/framework.md` F14.12 (street weighting): rule F14.12.4 (conflicts), step 1 (bias removal `b_h`), and F14.12.1 (weights by horizon). The Opinion row of the F14.12 table already gives bank recommendations zero weight. This paper is direct evidence for that row. No decision page yet. The test above should produce one.
