# Examples

## On your chart

Keep sniperp.com open for these.

- What happened inside the last three candles?
- Open the 14:10 candle and show me who bought and who sold.
- Where did the largest orders wait today, and what became of them?
- Whose money moved this coin over the last four hours?
- Is this much volume normal for this hour?
- When in the week does this coin move the most?

With *Mark for AI* you can point instead of describing: mark a candle or a part of the chart, then ask "what happened here?".

## Checking an idea

Say what you think in your own words. The answer sets it against any other moment, so a coin flip is called a coin flip.

- When a large sale comes and the price holds, does it go up afterwards?
- Does a break of the last hour's high mean anything on this coin?
- After three red candles in a row, what usually comes?
- Does it matter whether BTC moved at the same time?

A result from a few days is a result from those days, not a rule.

## Before a trade

- Check this trade before I take it: long HYPE, $5,000, stop 1% below.
- Which exchange is the cheapest for $20,000 of SOL, in and out?
- What would $100,000 cost on one exchange, and what if I split it?

## The market

- Which PRIME markets are the cheapest to trade right now, relative to ATR?
- What changed in the last 15 minutes?
- How does HYPE stand against its own week: funding, open interest, volume and spread?
- Where are the largest funding differences between the exchanges?

## Ready-made prompts

Clients that support MCP prompts list these by name: `what_changed`, `analyse_chart`, `morning_brief`, `squeeze_hunt`, `funding_carry`, `listing_watch`, `pre_entry_audit`, `session_debrief`.

## On a schedule

Give one of these to an assistant that can run tasks on a schedule. Each stays silent when there is nothing to say.

**Every 15 minutes: what is new**

> Call SNIPERP's market_changes with the since_ts of your last check (the first time: since_minutes 15). Tell me only about markets that turned PRIME with cost/ATR at most 0.3, new traps on my watchlist and liquidations of $200k or more, in a few lines. If nothing qualifies, say nothing.

**Every 15 minutes: squeezes**

> Call SNIPERP's find_markets sorted by oi_change, and market_state. For the coins where open interest rises fast while funding is negative, call coin_orderflow. Tell me only where shorts are being liquidated and the taker flow turns to buying. Describe the data, no trading calls. If nothing qualifies, say nothing.

**Every hour: new listings**

> Call SNIPERP's market_changes with kinds listing (the since_ts of your last check) and upcoming_listings. Tell me which coins an exchange announced or opened since then, where they already trade, and their cost/ATR there. If nothing is new, say nothing.
