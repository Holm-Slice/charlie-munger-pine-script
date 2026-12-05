Weekly EMA Value Zones (20 / 50 / 100 / 150 / 200)

![BTC weekly chart](btc-weekly.png)

A TradingView indicator (Pine Script v6) that plots the 20, 50, 100, 150 and 200-week EMAs as a red-to-green color map, so you can see at a glance whether price is in low-value or deep-value territory relative to its long-term trend.

🔴 Red — price is stretched above its weekly EMAs (low purchase value)

🟢 Green — price is at or below its long-term EMAs (deep purchase value)

Features

    - Five weekly EMAs (20W, 50W, 100W, 150W, 200W). They are always calculated on the weekly timeframe, so they read the same on any chart.

    - Gradient fills between the EMAs, from red (20W) to deep green (200W)

    - Value zone: counts how many EMAs price is below (0–5), from Extended to Deep Value

    - 200W trend: the 200W line fades and shows ▼ when it is falling, as a warning that a "cheap" price may be a value trap

    - Reclaim markers (▲): a weekly close back above the 150W or 200W after closing below it

    - Stretch meter (✕): flags weekly closes more than X% above the 200W (the threshold is adjustable)

    - Table: shows each EMA's value, price distance from each EMA, the 200W trend, stretch % and the current zone

    - Alerts: fire on confirmed weekly closes by default, so there are no mid-week false alarms

    - Minimal mode: shows only the 50W and 200W for a cleaner chart

Installation

1. Open TradingView and click Pine Editor at the bottom of the chart.

2. Paste in the contents of weekly_ema_value_zones.pine.

3. Click Save, then Add to chart.

Recommended settings

    1. Chart timeframe 1W (1D also works; don't use timeframes above weekly)

    2. Indicator → EMA timeframe W (leave as is)

    3. Stretch threshold ~100% for crypto, ~30–50% for large-cap stocks and indices

How to read it

    - Zone -- Meaning -- Typical approach

    - Extended (dark red) -- Above all 5 EMAs -- Hold; don't chase

    - Low → Fair Value (red, orange, yellow) -- Normal pullback -- Steady accumulation

    - Good Value (light green) -- Below the 100W / 150W -- Heavier accumulation

    - Deep Value (deep green) -- Below all 5 EMAs Historically -- the best long-term entries

Check the 200W trend first. Green zones with a rising 200W are a healthy trend on sale. Green zones with a falling 200W call for caution: buy smaller, or wait for a ▲ reclaim.

Alerts

To add alerts, click Alert → Condition: W-EMA Zones → choose an alert → Frequency: Once Per Bar.

Available alerts:

    - Price crossed below each EMA

    - Weekly close reclaimed the 150W or 200W

    - Entered the Deep Value zone, entered the Extended zone, value zone changed

    - Price stretched above the 200W

    - 200W EMA turned up or turned down

If you change the indicator's settings, delete and recreate your alerts. Alerts keep the settings that were in place when they were created.

Disclaimer

This indicator is for educational and informational purposes only and is not financial advice. Moving averages describe past price; they don't predict the future. Do your own research.

License

Mozilla Public License 2.0
