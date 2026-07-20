1. # Strategy Field Glossary

This glossary explains several public strategy fields used in `stock-hiclaw-skill`. The goal is to make the screening logic easier to read for research and documentation review. These notes are for educational and research purposes only, not investment advice.

## 1) distance

Distance describes how far the current price is from the upper edge of the box range.
A positive value means the price is still below the box top. A negative value means the price has already moved above the box top.

## 2) breakoutStretch

breakoutStretch shows how much the price has moved above the box top after a breakout.
This can help readers understand whether the breakout is still close to the original range or already extended too far.

## 3) v5

v5 compares the current trading volume with the average volume over the past five trading days.
A higher v5 may suggest stronger short-term market attention, but a very high value can also mean the stock is overheated.

## 4) macdReady

macdReady is a trend confirmation field. In this project, it means the MACD condition is supportive, with MACD above zero and DIF greater than or equal to DEA.

## Example

If distance is still positive, the stock has not fully broken above the box top. If breakoutStretch becomes large, the breakout may already be extended, so it should be reviewed carefully rather than treated as a direct buy signal.

## Research-Only Note

These fields are used to explain strategy screening logic. They should not be understood as buy or sell instructions.
