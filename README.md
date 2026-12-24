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
