# Standard Deviation + Vol-Scaled Reclaim Engine

[![Pine Script v6](https://img.shields.io/badge/Pine%20Script-v6-0B4F6C.svg)](https://www.tradingview.com/pine-script-docs/)
[![License: MPL 2.0](https://img.shields.io/badge/License-MPL%202.0-4A6B82.svg)](https://mozilla.org/MPL/2.0/)
[![Repainting](https://img.shields.io/badge/Repainting-Zero%20Lookahead-012A4A.svg)](#5-data-integrity--non-repainting-guarantees)

A non-repainting TradingView **Pine Script v6** statistical mean-reversion overlay engineered for equity index futures and perpetuals (e.g., `NQ`, `ES`, `US 100`).

Rather than projecting symmetric levels from heuristic bands or firing on raw level touches, this indicator combines a **skew-calibrated 7-tier Golden Ratio volatility grid** with a **volatility-scaled Breach-and-Reclaim state machine**, **directional efficiency gating**, **implied volatility regime filtering**, and a **compact 4-row pre-trade HUD**.

---

## Table of Contents
1. [Design Philosophy & Empirical Stylized Facts](#1-design-philosophy--empirical-stylized-facts)
2. [Mathematical & Statistical Framework](#2-mathematical--statistical-framework)
3. [Breach-and-Reclaim State Machine](#3-breach-and-reclaim-state-machine)
4. [Visual Architecture & Pre-Trade HUD](#4-visual-architecture--pre-trade-hud)
5. [Data Integrity & Non-Repainting Guarantees](#5-data-integrity--non-repainting-guarantees)
6. [Configuration Reference](#6-configuration-reference)
7. [Operational Workflow & Alert Schema](#7-operational-workflow--alert-schema)
8. [Failure Modes, Regime Limitations & Validation](#8-failure-modes-regime-limitations--validation)
9. [License & Attribution](#9-license--attribution)

---

## 1. Design Philosophy & Empirical Stylized Facts

Standard intraday deviation indicators routinely fail on equity indices because they violate three well-documented empirical stylized facts of financial return distributions:

1. **Persistent Negative Return Skew (Leverage & Volatility Feedback Effects):** Equity indices (`NQ`, `ES`) exhibit structurally asymmetric intraday excursion distributions—upside sessions tend to grind slowly under compressing volatility, while downside sessions flush rapidly under expanding volatility. Mirroring a single symmetric variance parameter ($`\sigma_+ = \sigma_-`$) systematically places upside resistance too far from the open and downside support too close.
2. **Volatility Clustering (Conditional Heteroskedasticity):** Fixed-tick breach depths and stop-loss buffers break across volatility regimes. A 10-point sweep on `NQ` represents a meaningful stop-run when annualized implied volatility is `14%`, but routine microstructure noise when implied volatility is `30%`.
3. **Non-Stationary Drift vs. Local Mean Reversion:** Mean-reversion models assume locally bounded, zero-drift diffusion. During institutional trend days or panic liquidation regimes, directional drift dominates diffusive noise, causing unfiltered counter-trend fades to absorb severe adverse excursion.

This engine models all three properties explicitly in closed-form statistics—without volume dependencies, lagging moving-average crossovers, or heuristic retail oscillators.

---

## 2. Mathematical & Statistical Framework

### 2.1 Local Martingale Baseline & Log-Price Space

Model the underlying asset price $`S_t`$ over a single trading session $`t \in [0, T]`$ (with $`T = 1`$ trading day) as a geometric diffusion anchored at the session open $`O_0 = S_0`$:

```math
\frac{dS_t}{S_t} = \mu dt + \sigma dW_t
```

By Itô's lemma, the cumulative log-return from the session open $`X_t = \ln(S_t / O_0)`$ evolves as:

```math
X_t = \left(\mu - \frac{1}{2}\sigma^2\right)t + \sigma W_t
```

Over an intraday horizon ($`\Delta t = 1/252`$ year), the drift term scales as $`O(\Delta t)`$ while the diffusive term scales as $`O(\sqrt{\Delta t})`$. Because $`\sigma\sqrt{\Delta t} \gg \lvert\mu - \frac{1}{2}\sigma^2\rvert \Delta t`$ by roughly two orders of magnitude on daily equity horizons, $`X_t`$ is well-approximated locally by a zero-drift scaled Brownian motion $`\sigma W_t`$. Projecting tiers in log-normal space ($`O_0 \exp(\pm k\sigma)`$) preserves multiplicative invariance and prevents negative price projections at extreme downside tails.

---

### 2.2 Daily Volatility & Asymmetric Skew Estimators (`GridMode`)

At the bar-0 open of each New York daily session (`America/New_York`), the engine estimates daily dispersion over a rolling lookback of $`N`$ completed trading days (default $`N = 126`$ for 6-month skew responsiveness; $`N = 252`$ for 1-year structural stability). Three scale-consistent estimators are selectable:

#### Mode 1: Asymmetric Open-to-Excursion Semi-RMS *(Default — Reflection-Principle Calibrated)*

For each completed trading day $`i \in \lbrace 1, \dots, N \rbrace`$, define the non-negative upside and downside log-excursions from the daily open:

```math
u_i = \max\left(0, \ln\frac{H_i}{O_i}\right), \qquad d_i = \max\left(0, \ln\frac{O_i}{L_i}\right)
```

**Scale-Consistency Proof (Reflection Principle):** Let $`M_T = \sup_{0 \le s \le T} W_s`$ and $`m_T = \inf_{0 \le s \le T} W_s`$ denote the running supremum and infimum of a standard Brownian motion over $`[0, T]`$. By the Bachelier–Lévy reflection principle, for any barrier $`a \ge 0`$:

```math
\mathbb{P}(M_T \ge a) = 2\mathbb{P}(W_T \ge a) = \mathbb{P}(\lvert W_T \rvert \ge a)
```

By symmetry of Brownian motion, $`M_T \stackrel{d}{=} \lvert W_T \rvert`$ and $`-m_T \stackrel{d}{=} \lvert W_T \rvert`$. Taking second moments yields:

```math
\mathbb{E}\left[(\sigma M_T)^2\right] = \mathbb{E}\left[(\sigma m_T)^2\right] = \mathbb{E}\left[(\sigma W_T)^2\right] = \sigma^2 T
```

Thus, under a symmetric zero-drift diffusion, the root-mean-square upside and downside open-to-extremum excursions sit on the **exact same unit scale** as standard close-to-open volatility $`\sigma`$, while naturally decoupling upside and downside dispersion energy under skewed return processes:

```math
\hat{\sigma}_+ = \sqrt{\frac{1}{N}\sum_{i=1}^{N} u_i^2}, \qquad \hat{\sigma}_- = \sqrt{\frac{1}{N}\sum_{i=1}^{N} d_i^2}
```

*(Note: Because $`H_i`$ and $`L_i`$ are observed over discrete ticks/bars rather than continuous time, $`u_i`$ and $`d_i`$ carry a minor downward monitoring bias relative to the continuous supremum, which is negligible on liquid futures feeds.)*

#### Mode 2: Asymmetric Signed Return Semi-Deviation

Partitions open-to-close log returns $`r_i = \ln(C_i / O_i)`$ into positive ($`N_+`$) and negative ($`N_-`$) sessions to estimate conditional upside and downside root-mean-square dispersion:

```math
\hat{\sigma}_+ = \sqrt{\frac{1}{N_+}\sum_{r_i > 0} r_i^2}, \qquad \hat{\sigma}_- = \sqrt{\frac{1}{N_-}\sum_{r_i < 0} r_i^2}
```

To prevent small-sample variance collapse during one-sided directional regimes, the estimator enforces $`N_+ \ge 5`$ and $`N_- \ge 5`$; if either side falls below 5 observations, that side falls back cleanly to symmetric `ta.stdev(r, N)`.

#### Mode 3: Symmetric Close-to-Open Standard Deviation

```math
\hat{\sigma}_+ = \hat{\sigma}_- = \mathrm{StdDev}(r_{1:N})
```

#### Bias–Variance Trade-Off of Lookback Window $`N`$

For Gaussian returns, the asymptotic standard error of a volatility estimator scales inversely with $`\sqrt{2N}`$:

```math
\mathrm{SE}(\hat{\sigma}) \approx \frac{\hat{\sigma}}{\sqrt{2N}}
```

* At $`N = 126`$ (~6 months): Relative estimation error is $`\approx 6.3\%`$, providing faster adaptation to volatility and skew regime shifts.
* At $`N = 252`$ (~1 year): Relative estimation error tightens to $`\approx 4.5\%`$, providing smoother day-to-day levels at the cost of slower regime-flip response.

> *Linear Fallback:* When **Use true log-normal scaling** is disabled, $`\ln(X/O)`$ is replaced by linear percentage returns $`(X - O)/O`$ consistently across all three estimators.

---

## Clock-Hour Stratified Semi-RMS (`1H` ETH Mode)

### Motivation: Solving 24-Hour Diurnal Variance Mixing
On **24-hour ETH futures** (`NQ`, `ES`) running `Higher Timeframe = 60` (`1H`), consecutive hourly bars do not share a stationary volatility distribution—realized variance is strongly periodic across Asia, London, NY RTH open, NY lunch, and NY close. Pooling consecutive hourly bars into a single marginal Semi-RMS estimate ($\hat{\sigma}_\pm$) distorts every liquidity regime:

| Session / Clock Hour (ET) | Pooled `1H` Semi-RMS | Clock-Hour Stratified Semi-RMS |
| :--- | :--- | :--- |
| **NY Morning (`10:00 ET`)** | **Too tight:** Overnight Globex hours drag dispersion down, causing routine blow-throughs of $`\pm 1.272\sigma`$ and $`\pm 1.618\sigma`$. | **Calibrated to NY Open:** Scales strictly from the last $`M`$ prior `10:00 ET` candles. |
| **NY Lunch (`12:00 ET`)** | **Too wide:** Morning opening variance inflates tiers right as midday liquidity compresses. | **Calibrated to Midday Lull:** Scales strictly from the last $`M`$ prior `12:00 ET` candles. |
| **Asia / Globex (`22:00 ET`)** | **Way too wide:** NY RTH variance inflates overnight tiers out of reach for range scalping. | **Calibrated to Asia:** Scales strictly from the last $`M`$ prior `22:00 ET` candles. |

---

### Mathematical Specification
Enabling **Stratify 1H by Clock Hour (ETH)** replaces the pooled rolling window with **24 independent clock-hour ring buffers** indexed by New York clock hour $`h \in \lbrace 0, \dots, 23 \rbrace`$ (`America/New_York`), each storing the last $`M`$ completed sessions (default $`M = 20`$ trading days) of that exact hour.

For each completed 1-hour bar $`m`$ belonging to clock hour $`h`$, define the non-negative log-excursions from the hourly open:

```math
u_{m,h} = \max\left(0, \ln\frac{H_{m,h}}{O_{m,h}}\right), \qquad d_{m,h} = \max\left(0, \ln\frac{O_{m,h}}{L_{m,h}}\right)
```

At the bar-0 open ($`O_0`$) of clock hour $`h`$, upside and downside dispersion are estimated strictly from the $`M`$ prior completed sessions of hour $`h`$:

```math
\hat{\sigma}_+(h) = \sqrt{\frac{1}{M}\sum_{m=1}^{M} u_{m,h}^2}, \qquad \hat{\sigma}_-(h) = \sqrt{\frac{1}{M}\sum_{m=1}^{M} d_{m,h}^2}, \qquad \gamma_{\text{skew}}(h) = \frac{\hat{\sigma}_-(h)}{\hat{\sigma}_+(h)}
```

Each tier $`k \in \lbrace 0.0, 0.382, 0.618, 1.272, 1.618, 2.618, 3.618 \rbrace`$ projects asymmetrically in log-normal space (or linear percentage space when `Use true log-normal scaling` is disabled):

```math
P_{\text{up}}(k, h) = O_0 \cdot \exp\left(k \hat{\sigma}_+(h)\right), \qquad P_{\text{dn}}(k, h) = O_0 \cdot \exp\left(-k \hat{\sigma}_-(h)\right)
```

---

### Data Integrity & Automatic Fallbacks
* **Zero Lookahead & Realtime Alignment:** Inside `request.security(syminfo.tickerid, '60', ..., barmerge.lookahead_off)`, each completed 60-minute bar is committed strictly once (deduplicated by `time[off]`, where `off = barstate.isrealtime ? 1 : 0`) into its own clock-hour row. The HTF call returns the full 24-element `[sigUpArr, sigDnArr]` arrays, and the chart indexes `hour(time, 'America/New_York')` locally at bar-0 so historical and live grids lock identically without a 1-hour index shift.
* **Automatic Pooled Fallback:** The engine seamlessly falls back to the standard pooled estimator (`getDailySigmaPair`) whenever:
  1. Fewer than $`M_{\min} = 5`$ prior sessions exist for clock hour $`h`$ during chart cold start,
  2. A manual symbol volatility override is active, or
  3. `Higher Timeframe` is set to any timeframe other than `'60'`.

---

### Configuration & HUD Reference

| Location | Field / Metric | Default / Value | Behavior |
| :--- | :--- | :--- | :--- |
| **Settings (General)** | `Stratify 1H by Clock Hour (ETH)` | `false` | Toggles 24-bucket NY clock-hour stratification when `Higher Timeframe = 60`. |
| **Settings (General)** | `Sessions/Hr` ($`M`$) | `20` (`5`–`60`) | Number of prior trading days stored per clock-hour ring buffer. |
| **Pre-Trade HUD (Row 0)** | `Skew (1H-Strat)` | $`\gamma_{\text{skew}}(h)`$ (e.g., `1.24x`) | Replaces `Skew Regime` label whenever clock-hour stratification is actively driving the grid. |

---

### Calibration Validation Check
To verify diurnal calibration on `NQ1!` / `ES1!` (`1m` ETH chart, `Higher Timeframe = 60`), compare the empirical touch rate of $`\pm 1.272\sigma`$ and $`\pm 1.618\sigma`$ across **Asia (`20:00–02:00 ET`)**, **London (`03:00–08:00 ET`)**, and **NY (`10:00–15:00 ET`)** over 20+ sessions. Under Clock-Hour Stratification, outer-tier touch frequencies should equalize across all three sessions rather than clustering exclusively in NY RTH.

### 2.3 Asymmetric Tier Geometry & First-Passage Touch Probabilities

Anchored to the bar-0 session open $`O_0`$, the 7-tier Golden Ratio grid $`k \in \lbrace 0.0, 0.382, 0.618, 1.272, 1.618, 2.618, 3.618 \rbrace`$ projects asymmetrically:

```math
P_{\text{up}}(k) = O_0 \cdot \exp(k\hat{\sigma}_+), \qquad P_{\text{dn}}(k) = O_0 \cdot \exp(-k\hat{\sigma}_-)
```

The **Skew Asymmetry Ratio** $`\gamma_{\text{skew}}`$ quantifies directional imbalance between downside and upside dispersion:

```math
\gamma_{\text{skew}} = \frac{\hat{\sigma}_-}{\hat{\sigma}_+}
```

* $`\gamma_{\text{skew}} > 1.05`$ (**`NEG SKEW`**): Downside tiers expand relative to upside tiers (typical equity index regime).
* $`\gamma_{\text{skew}} < 0.95`$ (**`POS SKEW`**): Upside tiers expand relative to downside tiers (short-squeeze or commodity melt-up regime).
* $`0.95 \le \gamma_{\text{skew}} \le 1.05`$ (**`BALANCED`**): Near-symmetric dispersion.

Live normalized excursion at bar close $`C_t`$ is piecewise-scaled by the active directional dispersion:

```math
\sigma_{\text{live}, t} = \begin{cases}
\dfrac{\ln(C_t / O_0)}{\hat{\sigma}_+}, & C_t \ge O_0 \\[8pt]
\dfrac{\ln(C_t / O_0)}{\hat{\sigma}_-}, & C_t < O_0
\end{cases}
```

Under a zero-drift Gaussian diffusion, the theoretical one-sided intraday **first-passage touch probability** for tier $`k`$ is $`\mathbb{P}(M_1 \ge k\sigma) = 2(1 - \Phi(k))`$, where $`\Phi(\cdot)`$ is the standard normal CDF:

| Tier $`k`$ | Gaussian First-Passage Touch Prob. $`2(1 - \Phi(k))`$ | Structural Role in Engine |
| :--- | :--- | :--- |
| $`0.000\sigma`$ | `100.0%` | Session Open Anchor ($`O_0`$) |
| $`\pm 0.382\sigma`$ | `70.2%` | Inner noise boundary (excluded from signals by default) |
| $`\pm 0.618\sigma`$ | `53.7%` | Minimum tradable tier (`minLevelAbs` default) |
| $`\pm 1.272\sigma`$ | `20.3%` | Primary intraday extension / mean-reversion zone |
| $`\pm 1.618\sigma`$ | `10.6%` | High-conviction statistical stretch |
| $`\pm 2.618\sigma`$ | `0.88%` | Capitulation tail tier (bypasses Kaufman ER trend gate) |
| $`\pm 3.618\sigma`$ | `0.03%` | Extreme fat-tail / macro dislocation marker |

*Empirical Note:* Because index returns exhibit excess kurtosis (fat tails) and intraday volatility clustering, realized touch frequencies at $`\pm 1.618\sigma`$ and $`\pm 2.618\sigma`$ are materially higher than the Gaussian benchmark above—which is precisely why these outer tiers generate tradable mean-reversion events rather than once-a-decade anomalies.

---

### 2.4 Intraday Volatility Scaler ($`\sqrt{\Delta t}`$ Diffusive Law)

To keep sweep depth and stop-loss buffers invariant across volatility regimes, annualized implied volatility (default `NASDAQ:VOLI`, lagged 1 bar via `close[1]` to prevent intrabar repainting) is scaled down to a **1-minute RTH expected move in index points** assuming $`252`$ trading days and $`390`$ RTH minutes per day ($`\sqrt{252 \times 390} \approx 313.4964`$):

```math
\sigma_{1m} = C_t \cdot \frac{\text{IV}_{t-1}}{100} \cdot \frac{1}{\sqrt{252 \times 390}} \approx C_t \cdot \frac{\text{IV}_{t-1}}{100 \times 313.4964}
```

* **Variance Risk Premium (VRP) Buffer:** Because implied volatility typically trades at a positive risk premium over realized volatility ($`\text{IV} > \text{RV}`$), $`\sigma_{1m}`$ naturally embeds a conservative margin during stressed markets, requiring deeper sweeps and wider stops when option dealers price elevated tail risk.
* **Automatic Fallback:** If the IV benchmark ticker is unavailable or `Chart ATR (14)` is selected, the active volatility unit $`V_t`$ falls back cleanly to `ta.atr(14)`.

Execution distances scale linearly with $`V_t`$:

```math
\Delta_{\text{breach}} = m_{\text{breach}} \cdot V_t \quad (\text{default } 0.25), \qquad \Delta_{\text{SL}} = m_{\text{SL}} \cdot V_t \quad (\text{default } 0.35)
```

---

### 2.5 Regime & Microstructure Quality Gates

#### 1. Implied Volatility Regime Cutoff
Pauses all counter-trend fade signals when $`\text{IV}_{t-1} > \text{IV}_{\max}`$ (default `32.0%`), isolating the engine from correlation-to-1 liquidation regimes where mean-reversion expectations break down.

#### 2. Signed Kaufman Efficiency Ratio (Path-Roughness Trend Gate)
Measures net $`L`$-bar directional displacement relative to cumulative $`L^1`$ path length over lookback $`L`$ (default `25` bars):

```math
\text{ER}_t = \frac{C_t - C_{t-L}}{\sum_{j=0}^{L-1} \lvert C_{t-j} - C_{t-j-1} \rvert} \in [-1, +1]
```

**Random-Walk Noise Floor:** Under a zero-drift i.i.d. Gaussian random walk, net displacement scales as $`\mathbb{E}[\lvert C_t - C_{t-L} \rvert] \propto \sqrt{L}`$, whereas cumulative path length scales as $`\mathbb{E}[\sum_{j=0}^{L-1} \lvert \Delta C_{t-j} \rvert] \propto L`$. Consequently, the expected efficiency of pure diffusive noise decays as:

```math
\mathbb{E}\left[\lvert \text{ER}_t \rvert\right] \sim \frac{1}{\sqrt{L}}
```

For $`L = 25`$, the pure-noise baseline is $`1/\sqrt{25} = 0.20`$. Setting the directional cutoff at $`\theta_{\text{ER}} = 0.42`$ requires directional efficiency to exceed $`>2\times`$ the diffusive noise floor before blocking fades:
* Blocks **Short** fades when $`\text{ER}_t \ge +0.42`$ (persistent upward drift).
* Blocks **Long** fades when $`\text{ER}_t \le -0.42`$ (persistent downward drift).
* **Tail-Tier Bypass:** At extreme statistical exhaustion ($`\lvert \sigma \rvert \ge 2.618`$ by default), the ER gate is bypassed so capitulation reversals remain tradable.

#### 3. Optional Close Location Value (CLV) Bar-Quality Filter
Evaluates intra-bar order-flow absorption on the reclaim candle itself without introducing multi-bar lag:

```math
\text{CLV}_t = \begin{cases}
\dfrac{C_t - L_t}{H_t - L_t}, & H_t > L_t \\[6pt]
0.5, & H_t = L_t
\end{cases} \in [0, 1]
```

When enabled, Long reclaims require $`\text{CLV}_t \ge \theta_{\text{CLV}}`$ (default `0.60`, closing in the upper 40% of bar range) and Short reclaims require $`\text{CLV}_t \le 1 - \theta_{\text{CLV}}`$ (`0.40`, closing in the lower 40%), filtering out weak reclaims that barely tick back across a level.

---

## 3. Breach-and-Reclaim State Machine

All state transitions evaluate strictly on confirmed bar closes (`barstate.isconfirmed`) inside the configured NY RTH window (default `0935-1545 ET`, skipping the opening 5-minute auction variance spike):

1. **Level Scan (Idle State):** Scans active session tiers satisfying $`\lvert \sigma \rvert \ge \text{minLevelAbs}`$ (default `0.618`) that are not under per-level cooldown (default `20` bars) to prevent whipsaw re-triggering.
2. **Vol-Scaled Sweep Qualification:**
   * **Long Support Sweep ($`\sigma < 0`$):** $`L_t \le P_{\text{lvl}} - \Delta_{\text{breach}}`$ and $`H_t > P_{\text{lvl}}`$.
   * **Short Resistance Sweep ($`\sigma > 0`$):** $`H_t \ge P_{\text{lvl}} + \Delta_{\text{breach}}`$ and $`L_t < P_{\text{lvl}}`$.
3. **Immediate vs. Armed Multi-Bar Reclaim:**
   * **Immediate Reclaim:** If price closes back inside the tier on the sweep bar itself and passes the ER, IV, and CLV gates, the signal fires immediately.
   * **Armed Stopping-Time Window:** If price closes outside the tier, the state machine arms for up to $`K_{\max}`$ bars (`maxReclaimBars = 3`), dynamically updating the running sweep extremum ($`E_t = \min(E_{t-1}, L_t)`$ for Longs; $`E_t = \max(E_{t-1}, H_t)`$ for Shorts). If price closes back inside before expiration, the signal fires; otherwise, the armed state resets to idle.
4. **Risk Geometry Projection:**

```math
\text{SL}_{\text{Long}} = E_t - \Delta_{\text{SL}}, \qquad \text{TP}_{\text{Long}} = C_t + R \cdot (C_t - \text{SL}_{\text{Long}})
```

```math
\text{SL}_{\text{Short}} = E_t + \Delta_{\text{SL}}, \qquad \text{TP}_{\text{Short}} = C_t - R \cdot (\text{SL}_{\text{Short}} - C_t)
```

---

## 1-Minute Execution Calibration Matrix (1H Anchor — ETH 24h)

This profile configures the two-indicator framework for **1-minute (`1m`) scalping** on **ETH (24h)** CME equity index futures (`NQ` / `ES`) anchored to the **1-hour (`1H`)** clock, with primary execution during **NY RTH** and secondary participation during **Globex / Asia**.

### Execution Hierarchy
* **StdDev + Vol-Scaled Reclaim Engine (`HTF = 60`):** Structural map and macro regime gate (hourly exhaustion tiers, Skew $\gamma$, IV cutoff, Kaufman ER). Standalone entry arrows disabled to prevent duplicate triggers.
* **IVWP Hybrid (`Anchor = 1H`):** Execution trigger and intraday fair-value magnet (`|Z_IVWP| >= 1.618`, `TREND DRAG` inactive, `MCR >= 1.0` to `0.0σ`).

---

### NQ vs. ES Parameter Matrix (`1m` Chart, `1H` Anchor)

| Indicator | Parameter | `NQ` (`NQ1!` / `MNQ1!`) | `ES` (`ES1!` / `MES1!`) | Microstructure Rationale |
| :--- | :--- | :--- | :--- | :--- |
| **StdDev Grid** | `Volatility Grid Mode` | `Asymmetric (Semi-RMS)` | `Asymmetric (Semi-RMS)` | Captures structural negative return skew ($\sigma_- > \sigma_+$) |
| **StdDev Grid** | `Higher Timeframe` | `60` (`1H`) | `60` (`1H`) | Bar-0 hourly open ($O_0$) anchor lock |
| **StdDev Grid** | `Lookback (N)` | `230` (ETH) / `20` sessions* | `230` (ETH) / `20` sessions* | 10 full ETH days pooled; *or 20 sessions per clock hour if stratified |
| **StdDev Grid** | `Volatility Scaler` | `Implied Vol` (NY) / `ATR(14)` (Asia) | `Implied Vol` (NY) / `ATR(14)` (Asia) | IV benchmarks freeze overnight; switch to `ATR(14)` during Globex/Asia |
| **StdDev Grid** | `IV Benchmark Ticker` | `NASDAQ:VOLI` (or `CBOE:VXN`) | `CBOE:VIX` | Matches index-specific implied variance |
| **StdDev Grid** | `Pause fades if IV >` | `32.0` | `26.0` | Reflects VIX's structurally lower baseline vs. VOLI/VXN |
| **StdDev Grid** | `Min breach (× σ₁ₘ)` | `0.30` | `0.20` | Filters NQ's wider stop-run wicks while catching tighter ES sweeps |
| **StdDev Grid** | `SL buffer (× σ₁ₘ)` | `0.40` | `0.25–0.30` | Protects against NQ secondary liquidity grabs |
| **StdDev Grid** | `erLength` / `erMaxThreshold` | `12` / `0.42` | `12` / `0.42` | 12-minute path efficiency scaled for a 60-bar hourly horizon |
| **StdDev Grid** | `Cooldown bars per level` | `8` | `10` | Shorter anti-chop lockout for 1H rotations |
| **IVWP Hybrid** | `AnchorMode` | `1-Hour (1H)` | `1-Hour (1H)` | Synchronized to `:00` hourly balance |
| **IVWP Hybrid** | `userWarmup` / `driftLen` | `8–10` / `10` | `8–10` / `10` | Activates both $Z_{\text{IVWP}}$ and `TREND DRAG` by minute `:10` |
| **IVWP Hybrid** | `lambda` ($\lambda$) | `0.992` | `0.995` | Mild decay on NQ for fast shifts; near-uniform on slower ES |
| **IVWP Hybrid** | `Entry Mode` | `Frozen-Anchor` | `Hysteresis` (`0.30`) | NQ snaps off discrete sweeps; ES frequently stalls and rolls off extremes |
| **IVWP Hybrid** | `minMcr` / `dragCoolBars` | `1.0` / `2` | `1.0` / `2` | Enforces $\ge 1:1$ clearance to `0.0σ` with fast post-drag recovery |

---

### Session-Specific Operational Rules (ETH 24h)

1. **Intra-Hour Execution Window (`:10` – `:48`):**
   Take new mean-reversion entries strictly between minute `:10` (post-warmup and `TREND DRAG` active) and minute `:48` ($\ge 12$ minutes remaining before the `:00` institutional bar close and anchor reset).
2. **NY Open Boundary Pollution (`09:30–10:00 ET`):**
   On ETH charts, the `09:00–10:00 ET` hourly bar mixes 30 minutes of low-variance pre-market trade (high precision weight $w_t \to 4.0\text{x}$) with the `09:30 ET` cash-open impulse (down-weighted to $w_t \to 0.10\text{x}$). Skip `1H` IVWP fades between `09:30–10:00 ET` and resume at the clean `10:00 ET` reset. Flatten/halt new fades by `15:45 ET` ahead of MOC imbalances.
3. **Globex / Asia Volatility Adaptation (`18:00–02:00 ET`):**
   * `NASDAQ:VOLI` and `CBOE:VIX` are stale/inactive overnight; switch `Volatility Scaler` to `Chart ATR (14)` during Asia/Globex so breach and SL buffers do not remain frozen at NY RTH width.
   * Pooled 24h `1H` Semi-RMS inflates overnight tiers due to RTH variance mixing. Use **Clock-Hour Stratified Semi-RMS** (conditioning $\hat{\sigma}_+(h), \hat{\sigma}_-(h)$ on NY clock hour $h \in \{0, \dots, 23\}$) so Asia, London, and NY hours each scale to their own empirical liquidity regime.
4. **Midday Lull (`11:30–13:30 ET`):**
   Intraday variance compresses $3\text{–}5\times$ during NY lunch. If running pooled `1H` tiers, rely on IVWP's local Rogers–Satchell dispersion (`|Z_IVWP| >= 1.618`) rather than waiting for outer hourly $\sigma$-tiers.

## 4. Visual Architecture & Pre-Trade HUD

Designed for **light-theme charts** using a high-contrast **Oceanic** palette and discrete horizontal `line.new` levels (no shaded band clutter):

* **7-Tier Visual Hierarchy:**
  * `0.0σ` (Daily Open Anchor): Solid Crimson (`#D9383A`, 2px)
  * `±0.382σ` / `±0.618σ` / `±1.272σ`: Dotted/Dashed Slate & Steel Blue (1px)
  * `±1.618σ` / `±2.618σ`: Solid Deep Teal & Abyssal Navy (2px)
  * `±3.618σ`: Solid Crimson Tail Marker (2px)
* **Proximity Declutter Filter:** Dynamically renders only the $`K`$ nearest tiers above and below current price (default `2` each side) while always keeping the `0.0σ` daily open anchor visible.
* **Signals & Risk Projections:** Oceanic Teal upward triangles (`#0B4F6C`) for Long reclaims, Crimson downward triangles (`#9E1B32`) for Short reclaims, and 12-bar dashed SL / dotted TP lines.

### Compact 4-Row Pre-Trade HUD
| Row | Metric | Value Displayed | Status Badge |
| :--- | :--- | :--- | :--- |
| **0** | `Skew Regime` | $`\gamma_{\text{skew}}`$ (e.g., `1.31x`) or symmetric $`\hat{\sigma}_D\%`$ | `NEG SKEW` / `POS SKEW` / `BALANCED` / `SYMMETRIC` / `WARMUP` |
| **1** | `Kaufman ER` | Live signed $`\text{ER}_t`$ (e.g., `+0.24`) | `BOTH OK` / `NO SHORT` / `NO LONG` / `OFF` |
| **2** | `IV (TICKER)` / `ATR (14)` | Live IV `%` or ATR points | `FADE OK` / `PAUSED` / `ATR MODE` |
| **3** | `Live Tier` | Live $`\sigma_{\text{live}, t}`$ excursion from $`O_0`$ | `INNER` / `ACTIVE` / `TAIL ZONE` / `NA` |

---

## 5. Data Integrity & Non-Repainting Guarantees

* **Zero HTF Lookahead:** Higher-timeframe volatility is requested with explicit `barmerge.lookahead_off` and `barmerge.gaps_off`, paired with an explicit real-time shift (`[barstate.isrealtime ? 1 : 0]`) so historical backtests and live sessions lock identical $`\hat{\sigma}_+`$ and $`\hat{\sigma}_-`$ values.
* **Broker Feed Lock:** Uses `syminfo.tickerid` (including exchange/broker prefix) rather than bare `syminfo.ticker`, guaranteeing that broker-specific CFD and perpetual feeds estimate variance from their exact underlying OHLC series.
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
| `Declutter: Proximity Filter` | `true` (`2`) | Shows only the nearest $`N`$ tiers above and below current price plus `0.0σ`. |

### Vol-Scaled Reclaim Entry Engine
| Input | Default | Description |
| :--- | :--- | :--- |
| `Volatility Scaler` | `Implied Vol (VOLI/VXN)` | Choose 1m IV expected sigma or `Chart ATR (14)`. |
| `IV Benchmark Ticker` / `Pause fades if IV >` | `NASDAQ:VOLI` / `32.0` | Benchmark IV symbol and panic-regime cutoff. |
| `Min \|σ\| tier to trade` | `0.618` | Minimum absolute $`\sigma`$-tier eligible to arm/fire signals. |
| `Min breach (× 1m Vol Unit)` | `0.25` | Minimum excursion past a tier required to qualify as a sweep. |
| `Max bars to reclaim inside level` | `3` | Maximum bars an armed sweep waits for a close back inside the tier. |
| `Enable Reclaim-Bar Quality Filter (CLV)` | `false` (`0.60`) | Optional candle-close absorption gate (Long $`\ge x`$, Short $`\le 1-x`$). |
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
2. Confirm **Live Tier** is `ACTIVE` or `TAIL ZONE` ($`\lvert \sigma \rvert \ge 0.618`$).
3. Confirm **Kaufman ER** permits your direction (`BOTH OK`, or `TAIL ZONE` bypass active).
4. Wait for a confirmed reclaim triangle on bar close; use the plotted dashed **SL** and dotted **TP** lines for structured risk framing.

### Webhook / Alert Payload Format
Triggered strictly on `alert.freq_once_per_bar_close`:

```text
LONG Reclaim at -1.618σ | Skew: 1.31x | CLV: 0.78 | IV: 19.4 | ER: -0.21 | Entry: 26895.25 | SL: 26871.50 | TP: 26923.75
```

---

## 8. Failure Modes, Regime Limitations & Validation

### Known Failure Modes
* **Overnight Gap Compression:** Both daily volatility estimators measure *intraday* open-to-extremum or open-to-close dispersion. After extreme overnight gaps, intraday ranges can compress or mean-revert toward the prior close rather than expanding smoothly from \$`O_0`$.
* **Regime-Flip Lag:** While $`N = 126`$ adapts faster than $`N = 252`$, sudden transitions from negative skew ($`\gamma_{\text{skew}} > 1.2`$) into positive-skew short-squeeze regimes will lag until sufficient new sessions enter the rolling window.
* **Intraday Volatility Seasonality & Macro Shocks:** Realized variance follows a U-shaped intraday curve (highest at the open/close, lowest at midday), and scheduled Tier-1 releases (CPI, FOMC, NFP) can gap across multiple tiers instantaneously. Pause discretionary or automated fades around scheduled macro prints.
* **Higher-Timeframe Chart Usage:** The 1-minute IV scaling constant ($`1 / 313.4964`$) is calibrated for 1m–5m execution charts. On 15m+ charts, switch **Volatility Scaler** to `Chart ATR (14)` so breach and stop buffers match the active bar duration.

### Recommended Statistical Validation Protocol
Before deploying live capital or tuning parameters, validate out-of-sample across at least 2 years of RTH data:
1. **Tail Touch-Rate Symmetry:** Compare empirical touch frequencies of $`+1.618\sigma_+`$ vs. $`-1.618\sigma_-`$ under `Asymmetric Semi-RMS` against the symmetric grid. A well-calibrated asymmetric grid should equalize upside and downside tail touch rates.
2. **Expectancy & MAE Ablation:** Measure signal expectancy, win rate, and stop-out MAE across `Symmetric` vs. `Asymmetric Semi-RMS`, and ablate the `CLV` and `Kaufman ER` gates independently to verify each filter improves out-of-sample Sharpe/profit factor rather than overfitting in-sample noise.

---

## 9. License & Attribution

Licensed under the **Mozilla Public License 2.0 (MPL 2.0)**. See [mozilla.org/MPL/2.0/](https://mozilla.org/MPL/2.0/) for full terms.

*Original Standard Deviation grid architecture © fadizeidan; refactored and extended with Symmetric/Asymmetric Realized-Skew calibration, non-repainting HTF locks, Proximity Declutter, Vol-Scaled Breach-and-Reclaim state machine, Kaufman ER trend gating, CLV bar-quality filtering, and Oceanic Pre-Trade HUD.*
