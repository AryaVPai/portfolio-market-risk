# portfolio-market-risk
### Initial Model: 99% Historical VaR

**Methodology**
- Portfolio: SPY (50%), TLT (25%), EFA (15%), GLD (10%).
- Rolling estimation window: 250 trading days.
- Backtesting observations: 5,277.
- Confidence level: 99%.

**Results**
- Observed exceptions: 84.
- Expected exception rate: 1%.
- Actual exception rate: 1.59%.
- Kupiec test: Reject unconditional coverage.
- Christoffersen independence test: LR = 16.4072, p-value = 0.0000511.

**Initial conclusion**

The 250-day historical simulation model produced more VaR exceptions than expected, with statistically significant evidence of exception clustering. These results suggest that the model does not adequately capture changing portfolio risk conditions over the evaluation period.

The 250-day rolling historical VaR model failed both unconditional coverage and independence testing at the 99% confidence level. The model generated an exception rate of approximately 1.59%, exceeding the expected 1%, while exceptions exhibited statistically significant clustering. These findings suggest that the historical simulation model underestimated portfolio risk and did not adequately capture changing market conditions.
