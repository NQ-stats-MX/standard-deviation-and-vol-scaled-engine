# Standard Deviation + Vol-Scaled Reclaim Engine

[![Pine Script v6](https://img.shields.io/badge/Pine%20Script-v6-0B4F6C.svg)](https://www.tradingview.com/pine-script-docs/)
[![License: MPL 2.0](https://img.shields.io/badge/License-MPL%202.0-4A6B82.svg)](https://mozilla.org/MPL/2.0/)
[![Repainting](https://img.shields.io/badge/Repainting-Zero%20Lookahead-012A4A.svg)](#5-data-integrity--non-repainting-guarantees)

A non-repainting TradingView **Pine Script v6** statistical mean-reversion overlay engineered for equity index futures and perpetuals (e.g., `NQ`, `ES`, `US 100`).

Rather than projecting symmetric levels from heuristic bands or firing on raw level touches, this indicator combines a **skew-calibrated 7-tier Golden Ratio volatility grid** with a **volatility-scaled Breach-and-Reclaim state machine**, **directional efficiency gating**, **implied volatility regime filtering**, and a **compact 4-row pre-trade HUD**.

---

## Table of Contents
1. [Design Philosophy](#1-design-philosophy)
2. [Mathematical & Statistical Framework](#2-mathematical--statistical-framework)
3. [Breach-and-Reclaim State Machine](#3-breach-and-reclaim-state-machine)
4. [Visual Architecture & Pre-Trade HUD](#4-visual-architecture--pre-trade-hud)
5. [Data Integrity & Non-Repainting Guarantees](#5-data-integrity--non-repainting-guarantees)
6. [Configuration Reference](#6-configuration-reference)
7. [Operational Workflow & Alert Schema](#7-operational-workflow--alert-schema)
8. [Failure Modes & Regime Limitations](#8-failure-modes--regime-limitations)
9. [License & Attribution](#9-license--attribution)

---

## 1. Design Philosophy

Standard intraday deviation indicators typically fail in live index trading for three structural reasons:
1. **Symmetric Distribution Bias:** Equity indices exhibit persistent **negative return skew**—upside sessions grind slowly while downside sessions flush rapidly. Mirroring a single symmetric standard deviation ($\sigma_+ = \sigma_-$) places resistance too far away during rallies and support too close during selloffs.
2. **Static Point Thresholds:** Fixed-tick stop buffers or breach depths break across volatility regimes. A 10-point sweep on `NQ` is meaningful at `VOLI = 14%` and pure noise at `VOLI = 30%`.
3. **Unfiltered Counter-Trend Fades:** Blindly fading statistical extremes on high-efficiency trend days or macro volatility spikes produces severe adverse excursion.

This engine addresses all three directly in closed-form statistics—without volume dependencies, lagging moving-average crossovers, or black-box oscillators.

---

## 2. Mathematical & Statistical Framework

### A. Daily Volatility & Asymmetric Skew Estimators (`GridMode`)
At the start of each New York daily session (`America/New_York`), the engine evaluates historical daily dispersion over a rolling lookback of $N$ trading days (default `126` $\approx$ 6 months for regime responsiveness; `252` $\approx$ 1 year for structural stability). Three scale-consistent estimators are selectable:

1. **Asymmetric Open-to-Excursion Semi-RMS *(Default — Reflection-Principle Calibrated)*:**
   For each completed trading day $i \in \lbrace 1, \dots, N \rbrace$, define the non-negative upside and downside log-excursions from the daily open:

   ```math
   u_i = \max\left(0, \ln\frac{H_i}{O_i}\right), \qquad d_i = \max\left(0, \ln\frac{O_i}{L_i}\right)
   ```

   Under the reflection principle for a zero-drift Brownian motion, $\max_{s \in [0,1]} W_s \stackrel{d}{=} \vert{}W_1\vert{}$, which yields $\mathbb{E}[u^2] = \mathbb{E}[d^2] = \sigma^2$. Consequently, the root-mean-square upside and downside excursion scales sit on the exact same unit scale as standard daily volatility while preserving directional skew:

   ```math
   \hat{\sigma}_+ = \sqrt{\frac{1}{N}\sum_{i=1}^{N} u_i^2}, \qquad \hat{\sigma}_- = \sqrt{\frac{1}{N}\sum_{i=1}^{N} d_i^2}
   ```

2. **Asymmetric Signed Return Semi-Deviation:**
   Partitions open-to-close log returns $r_i = \ln(C_i / O_i)$ into positive ($N_+$) and negative ($N_-$) sessions:

   ```math
   \hat{\sigma}_+ = \sqrt{\frac{1}{N_+}\sum_{r_i > 0} r_i^2}, \qquad \hat{\sigma}_- = \sqrt{\frac{1}{N_-}\sum_{r_i < 0} r_i^2}
   ```

   If either side has fewer than 5 observations ($N_+ < 5$ or $N_- < 5$), the estimator falls back cleanly to symmetric `ta.stdev(r, N)`.

3. **Symmetric (Close-to-Open StdDev):**

   ```math
   \hat{\sigma}_+ = \hat{\sigma}_- = \operatorname{StdDev}(r_{1:N})
   ```

> *Note:* When **Use true log-normal scaling** is disabled, $\ln(X/O)$ is replaced by linear percentage returns $(X - O)/O$ consistently across all three estimators.

---

### B. Asymmetric Tier Projection & Skew Ratio
Anchored to the bar-0 session open $O_0$, the 7-tier Golden Ratio grid $k \in \lbrace 0.0, 0.382, 0.618, 1.272, 1.618, 2.618, 3.618 \rbrace$ is projected in log-normal space:

```math
P_{\text{up}}(k) = O_0 \cdot \exp\left(k \hat{\sigma}_+\right), \qquad P_{\text{dn}}(k) = O_0 \cdot \exp\left(-k \hat{\sigma}_-\right)
```

The realized **Skew Asymmetry Ratio** quantifies directional imbalance:

```math
\gamma_{\text{skew}} = \frac{\hat{\sigma}_-}{\hat{\sigma}_+}
```

* $\gamma_{\text{skew}} > 1.05$ (**`NEG SKEW`**): Downside tiers expand; upside tiers compress.
* $\gamma_{\text{skew}} < 0.95$ (**`POS SKEW`**): Upside tiers expand; downside tiers compress.
* $0.95 \le \gamma_{\text{skew}} \le 1.05$ (**`BALANCED`**): Near-symmetric distribution.

Live normalized excursion at bar close $C_t$:

```math
\sigma_{\text{live}, t} = \begin{cases}
\dfrac{\ln(C_t / O_0)}{\hat{\sigma}_+}, & C_t \ge O_0 \\[8pt]
\dfrac{\ln(C_t / O_0)}{\hat{\sigma}_-}, & C_t < O_0
\end{cases}
```

---

### C. Intraday Volatility Scaler (1-Minute Expected $\sigma$)
To make breach thresholds and stop-loss buffers regime-adaptive, annualized implied volatility (default `NASDAQ:VOLI`, lagged 1 bar via `close[1]` to prevent intrabar repainting) is converted into a **1-minute RTH expected move in index points** assuming $252$ trading days and $390$ RTH minutes per session ($\sqrt{252 \times 390} \approx 313.4964$):

```math
\sigma_{1m} = C_t \cdot \frac{\text{IV}_{t-1}}{100} \cdot \frac{1}{\sqrt{252 \times 390}} \approx C_t \cdot \frac{\text{IV}_{t-1}}{100 \times 313.4964}
```

If the IV ticker is unavailable or `Chart ATR (14)` is selected, the scaler falls back seamlessly to `ta.atr(14)`. All intraday execution distances scale linearly with this active volatility unit $V_t$:

```math
\Delta_{\text{breach}} = m_{\text{breach}} \cdot V_t \quad (\text{default } 0.25), \qquad \Delta_{\text{SL}} = m_{\text{SL}} \cdot V_t \quad (\text{default } 0.35)
```

---

### D. Regime & Reclaim-Bar Quality Gates

1. **IV Regime Cutoff:**
   Pauses all counter-trend fade signals when $\text{IV}_{t-1} > \text{IV}_{\max}$ (default `32.0%`), avoiding panic liquidation regimes where mean-reversion fails.

2. **Signed Kaufman Efficiency Ratio (Trend-Day Gate):**
   Measures net directional displacement relative to cumulative bar-to-bar path length over $L$ bars (default `25`):

   ```math
   \text{ER}_t = \frac{C_t - C_{t-L}}{\sum_{j=0}^{L-1} |C_{t-j} - C_{t-j-1}|} \in [-1, +1]
   ```

   * Blocks **Short** fades when $\text{ER}_t \ge +\theta_{\text{ER}}$ (default `+0.42`, persistent upward drift).
   * Blocks **Long** fades when $\text{ER}_t \le -\theta_{\text{ER}}$ (default `-0.42`, persistent downward drift).
   * **Tail-Tier Bypass:** At extreme statistical exhaustion ($\vert{}\sigma\vert{} \ge 2.618$ by default), the ER gate is bypassed so capitulation tails remain tradable.

3. **Optional Close Location Value (CLV) Filter:**
   Evaluates intra-bar absorption quality on the reclaim candle itself without adding multi-bar lag:

   ```math
   \text{CLV}_t = \begin{cases}
   \dfrac{C_t - L_t}{H_t - L_t}, & H_t > L_t \\[6pt]
   0.5, & H_t = L_t
   \end{cases} \in [0, 1]
   ```

   When enabled, Long reclaims require $\text{CLV}_t \ge \theta_{\text{CLV}}$ (default `0.60`, closing in the upper 40% of bar range) and Short reclaims require $\text{CLV}_t \le 1 - \theta_{\text{CLV}}$ (`0.40`, closing in the lower 40%).

---

## 3. Breach-and-Reclaim State Machine

All state transitions execute strictly on confirmed bar closes (`barstate.isconfirmed`) inside the configured NY RTH window (default `0935-1545 ET`):

1. **Level Scan (Idle State):**
   Scans active session tiers with $\vert{}\sigma\vert{} \ge \text{minLevelAbs}$ (default `0.618`) that are not on per-level cooldown (default `20` bars) to prevent whipsaw clustering.
2. **Sweep Qualification:**
   * **Long Support Sweep ($\sigma < 0$):** $L_t \le P_{\text{lvl}} - \Delta_{\text{breach}}$ and $H_t > P_{\text{lvl}}$.
   * **Short Resistance Sweep ($\sigma > 0$):** $H_t \ge P_{\text{lvl}} + \Delta_{\text{breach}}$ and $L_t < P_{\text{lvl}}$.
3. **Immediate vs. Armed Multi-Bar Reclaim:**
   * **Immediate Reclaim:** If price closes back inside the tier on the sweep bar itself and passes the ER, IV, and CLV gates, the signal fires immediately.
   * **Armed State:** If price closes outside the tier, the engine arms for up to `maxReclaimBars` (default `3` bars), dynamically tracking the true `sweepExtreme` ($\min L$ for Longs, $\max H$ for Shorts). If price closes back inside before expiration, the signal fires; otherwise, the armed state expires and resets.
4. **Risk Geometry Projection:**

   ```math
   \text{SL}_{\text{Long}} = \text{SweepLow} - \Delta_{\text{SL}}, \qquad \text{TP}_{\text{Long}} = \text{Entry} + R \cdot (\text{Entry} - \text{SL}_{\text{Long}})
   ```

   ```math
   \text{SL}_{\text{Short}} = \text{SweepHigh} + \Delta_{\text{SL}}, \qquad \text{TP}_{\text{Short}} = \text{Entry} - R \cdot (\text{SL}_{\text{Short}} - \text{Entry})
   ```

---

## 4. Visual Architecture & Pre-Trade HUD

Designed for **light-theme charts** using a high-contrast **Oceanic** palette and discrete horizontal `line.new` levels (no shaded band clutter):

* **7-Tier Visual Hierarchy:**
  * `0.0σ` (Daily Open Anchor): Solid Crimson (`#D9383A`, 2px)
  * `±0.382σ` / `±0.618σ` / `±1.272σ`: Dotted/Dashed Slate & Steel Blue (1px)
  * `±1.618σ` / `±2.618σ`: Solid Deep Teal & Abyssal Navy (2px)
  * `±3.618σ`: Solid Crimson Tail Marker (2px)
* **Proximity Declutter Filter:** Dynamically renders only the $K$ nearest tiers above and below current price (default `2` each side) while always keeping the `0.0σ` daily open anchor visible.
* **Signals & Risk Projections:** Oceanic Teal upward triangles (`#0B4F6C`) for Long reclaims, Crimson downward triangles (`#9E1B32`) for Short reclaims, and 12-bar dashed SL / dotted TP lines.

### Compact 4-Row Pre-Trade HUD
| Row | Metric | Value Displayed | Status Badge |
| :--- | :--- | :--- | :--- |
| **0** | `Skew Regime` | $\gamma_{\text{skew}}$ (e.g., `1.31x`) or symmetric $\hat{\sigma}_D\%$ | `NEG SKEW` / `POS SKEW` / `BALANCED` / `SYMMETRIC` / `WARMUP` |
| **1** | `Kaufman ER` | Live signed $\text{ER}_t$ (e.g., `+0.24`) | `BOTH OK` / `NO SHORT` / `NO LONG` / `OFF` |
| **2** | `IV (TICKER)` / `ATR (14)` | Live IV `%` or ATR points | `FADE OK` / `PAUSED` / `ATR MODE` |
| **3** | `Live Tier` | Live $\sigma_{\text{live}, t}$ excursion from $O_0$ | `INNER` / `ACTIVE` / `TAIL ZONE` / `NA` |

---

## 5. Data Integrity & Non-Repainting Guarantees

* **Zero HTF Lookahead:** Higher-timeframe volatility is fetched with explicit `barmerge.lookahead_off` and `barmerge.gaps_off`, paired with an explicit real-time shift (`[barstate.isrealtime ? 1 : 0]`) so historical backtests and live sessions lock identical $\hat{\sigma}_+$ and $\hat{\sigma}_-$ values.
* **Broker Feed Lock:** Uses `syminfo.tickerid` (including exchange/broker prefix) rather than bare `syminfo.ticker`, ensuring CFD and perpetual charts calculate variance from their exact underlying feed.
* **Bar-0 Session Lock:** Grid anchors and tier prices are constructed once on `newDay and not newDay[1]` and never shift intrabar.
* **Confirmed-Bar Execution:** Signals, state-machine transitions, risk lines, and alerts evaluate strictly on `barstate.isconfirmed` with `alert.freq_once_per_bar_close`.

---

## 6. Configuration Reference

### General, Skew Mode & Proximity
| Input | Default | Description |
| :--- | :--- | :--- |
| `Volatility Grid Mode` | `Asymmetric (Open-to-Excursion Semi-RMS)` | Switch between Asymmetric Semi-RMS, Asymmetric Signed Semi-Dev, and Symmetric StdDev. |
| `Higher Timeframe` | `D` | Reference timeframe for volatility estimation and session anchor. |
| `Show levels for last X sessions` | `1` | Number of historical sessions to keep plotted. |
| `Lookback periods` | `126` | Rolling daily lookback (`126` = 6M skew-responsive; `252` = 1Y smoother anchor). |
| `Use true log-normal scaling` | `true` | Applies exponential log-return scaling instead of linear percentage offsets. |
| `Declutter: Proximity Filter` | `true` (`2`) | Shows only the nearest $N$ tiers above and below current price plus `0.0σ`. |

### Vol-Scaled Reclaim Entry Engine
| Input | Default | Description |
| :--- | :--- | :--- |
| `Volatility Scaler` | `Implied Vol (VOLI/VXN)` | Choose 1m IV expected sigma or `Chart ATR (14)`. |
| `IV Benchmark Ticker` / `Pause fades if IV >` | `NASDAQ:VOLI` / `32.0` | Benchmark IV symbol and panic-regime cutoff. |
| `Min \|σ\| tier to trade` | `0.618` | Minimum absolute $\sigma$-tier eligible to arm/fire signals. |
| `Min breach (× 1m Vol Unit)` | `0.25` | Minimum excursion past a tier required to qualify as a sweep. |
| `Max bars to reclaim inside level` | `3` | Maximum bars an armed sweep waits for a close back inside the tier. |
| `Enable Reclaim-Bar Quality Filter (CLV)` | `false` (`0.60`) | Optional candle-close absorption gate (Long $\ge x$, Short $\le 1-x$). |
| `SL buffer beyond sweep` / `Target R:R` | `0.35` / `1.2` | Volatility-scaled stop buffer and risk-reward projection multiple. |
| `Trend-Day Efficiency Gate` | `true` (`25`, `0.42`, `2.618`) | Kaufman ER lookback, counter-trend block threshold, and tail-tier bypass. |
| `Cooldown bars per level` | `20` | Minimum bars before the same tier can fire again. |
| `Restrict signals to NY RTH window` | `true` (`0935-1545`) | Limits execution to high-liquidity NY RTH (skips opening 5m auction noise). |

---

## 7. Operational Workflow & Alert Schema

### Installation
1. Open TradingView and launch the **Pine Editor**.
2. Paste the contents of the `.pine` script, click **Save**, and select **Add to chart**.
3. For non-Nasdaq instruments, update **IV Benchmark Ticker** accordingly (e.g., `CBOE:VIX` for `ES`/`SPX`) or switch **Volatility Scaler** to `Chart ATR (14)`.

### Pre-Trade Checklist (Using the HUD)
1. Confirm **IV / ATR** reads `FADE OK` (or `ATR MODE`).
2. Confirm **Live Tier** is `ACTIVE` or `TAIL ZONE` ($\vert{}\sigma\vert{} \ge 0.618$).
3. Confirm **Kaufman ER** permits your direction (`BOTH OK`, or `TAIL ZONE` bypass active).
4. Wait for a confirmed reclaim triangle on bar close; use the plotted dashed **SL** and dotted **TP** lines for structured risk framing.

### Webhook / Alert Payload Format
Triggered strictly on `alert.freq_once_per_bar_close`:

```text
LONG Reclaim at -1.618σ | Skew: 1.31x | CLV: 0.78 | IV: 19.4 | ER: -0.21 | Entry: 26895.25 | SL: 26871.50 | TP: 26923.75
```

---

## 8. Failure Modes & Regime Limitations

* **Overnight Gap Compression:** Both daily volatility estimators measure *intraday* open-to-extremum / open-to-close dispersion. After extreme overnight gaps, intraday ranges can compress or mean-revert toward the prior close rather than expanding smoothly from $O_0$.
* **Regime-Flip Lag:** While `lookback = 126` adapts faster than `252`, sudden structural shifts from negative skew ($\gamma_{\text{skew}} > 1.2$) into positive-skew short-squeeze regimes will lag until enough new sessions enter the rolling window.
* **Scheduled Macro Shocks (CPI, FOMC, NFP):** 1-minute IV scaling and Kaufman ER are backward-looking over recent bars; scheduled news releases can gap through multiple $\sigma$-tiers instantaneously. Pause automated or discretionary fades during Tier-1 macro announcements.
* **Higher-Timeframe Chart Usage:** The `1m` IV scaling constant ($1 / 313.4964$) is calibrated for 1-minute to 5-minute execution charts. If running on 15m+ charts, switch **Volatility Scaler** to `Chart ATR (14)` so breach and stop buffers match the active bar duration.

---

## 9. License & Attribution

Licensed under the **Mozilla Public License 2.0 (MPL 2.0)**. See [mozilla.org/MPL/2.0/](https://mozilla.org/MPL/2.0/) for full terms.

*Original Standard Deviation grid architecture © fadizeidan; refactored and extended with Symmetric/Asymmetric Realized-Skew calibration, non-repainting HTF locks, Proximity Declutter, Vol-Scaled Breach-and-Reclaim state machine, Kaufman ER trend gating, CLV bar-quality filtering, and Oceanic Pre-Trade HUD.*
