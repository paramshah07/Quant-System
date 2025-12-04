# Quantitative Trading Strategy: Multi-Factor Technical Analysis with Portfolio Optimization

## Table of Contents
- [Overview](#overview)
- [Project Structure](#project-structure)
- [Data Collection](#data-collection)
- [Technical Indicators (Alpha Model)](#technical-indicators-alpha-model)
- [Trading Strategy Philosophy](#trading-strategy-philosophy)
- [Portfolio Optimization (Risk Model)](#portfolio-optimization-risk-model)
- [Portfolio Analytics](#portfolio-analytics)
- [Results & Visualizations](#results--visualizations)
- [Installation & Usage](#installation--usage)

---

## Overview

This project implements a comprehensive quantitative trading strategy that combines **multi-factor technical analysis** for signal generation with **Modern Portfolio Theory (MPT)** for optimal portfolio construction. The strategy trades NASDAQ-100 stocks using 8 technical indicators, performs sector analysis, and constructs an optimized portfolio using the Efficient Frontier methodology.

**Key Features:**
- 8 technical indicators for buy/sell signal generation
- Asymmetric entry/exit logic (conservative entries, aggressive exits)
- Sector-based portfolio construction (Communication Services & Healthcare)
- Monte Carlo simulation with 10,000 portfolios
- Mean-Variance Optimization (MVO) via Efficient Frontier
- Comprehensive portfolio analytics with 6 risk-adjusted performance ratios
- Benchmark comparison against SPY (S&P 500)
- Rolling metrics analysis with 60-day windows

**Performance Period:** 2000-01-01 to Present (November 27, 2025)

---

## Project Structure

```
Quant Proj/
│
├── Final Project Code.ipynb    # Main Jupyter notebook
├── README.md                    # This file
└── venv/                       # Virtual environment
```

**Notebook Organization:**
1. **Data Collection** - Wikipedia scraping + Yahoo Finance API
2. **Technical Indicators** - 8 signal generators with example plots
3. **Trading Strategy** - Backtesting with buy/sell logic
4. **Sector Analysis** - Performance ranking and selection
5. **Portfolio Optimization** - Efficient Frontier & weight calculation
6. **Portfolio Analytics** - Risk-adjusted metrics and visualizations

---

## Data Collection

### Data Sources

**1. NASDAQ-100 Constituent List**
- **Source:** Wikipedia (https://en.wikipedia.org/wiki/Nasdaq-100)
- **Method:** Web scraping using `pandas.read_html()` and BeautifulSoup
- **Output:** ~100 stock tickers

```python
url = 'https://en.wikipedia.org/wiki/Nasdaq-100'
tables = pd.read_html(StringIO(response.text))
tickers = df.Ticker.to_list()
```

**2. Historical Stock Data**
- **Source:** Yahoo Finance API (`yfinance`)
- **Period:** 2000-01-01 to Present
- **Frequency:** Daily
- **Fields:** Open, High, Low, Close, Adj Close, Volume

```python
data = yf.download(ticker, start='2000-01-01', end=dt.date.today())
```

**3. Benchmark Data**
- **Ticker:** SPY (SPDR S&P 500 ETF Trust)
- **Purpose:** Market benchmark for Beta, Alpha, and performance comparison

**4. Sector Information**
- **Source:** Yahoo Finance Ticker Info API
- **Purpose:** Sector classification for portfolio construction

---

## Technical Indicators (Alpha Model)

The strategy employs **8 technical indicators** to generate trading signals. Each indicator is calculated independently for every stock in the NASDAQ-100 universe.

### 1. Simple Moving Average (Price) - SMA

**Purpose:** Trend identification through moving average crossovers

**Calculation:**
```python
SMA_5 = Close.rolling(window=5).mean()   # Short-term (1 week)
SMA_20 = Close.rolling(window=20).mean() # Long-term (1 month)
SMA_Ratio = SMA_20 / SMA_5
```

**Signal Logic:**
- **BUY Signal:** `SMA_Ratio < 1` (Short-term crosses above long-term - "Golden Cross")
- **SELL Signal:** `SMA_Ratio > 1` (Short-term crosses below long-term - "Death Cross")

**Mathematical Intuition:**
- When SMA_5 > SMA_20, the stock is in an uptrend (recent prices > historical average)
- The ratio < 1 indicates bullish momentum
- This is a classic momentum indicator used to identify trend reversals

**Example Plot:** Shows AAPL price with 5-day and 20-day SMAs, marking buy/sell signals with green/red arrows.

---

### 2. Simple Moving Average (Volume) - SMA Volume

**Purpose:** Volume momentum analysis to confirm price movements

**Calculation:**
```python
SMA_Volume_5 = Volume.rolling(window=5).mean()
SMA_Volume_20 = Volume.rolling(window=20).mean()
SMA_Volume_Ratio = SMA_Volume_20 / SMA_Volume_5
```

**Signal Logic:**
- **BUY Signal:** `SMA_Volume_Ratio < 1` (Recent volume > historical average)
- **SELL Signal:** `SMA_Volume_Ratio > 1` (Recent volume < historical average)

**Mathematical Intuition:**
- High recent volume confirms genuine trend movements
- Volume precedes price - institutional accumulation shows up in volume first
- Low volume rallies are often false breakouts

---

### 3. Average True Range (ATR)

**Purpose:** Volatility measurement for risk management

**Calculation:**
```python
# True Range is the greatest of:
TR = max(High - Low, 
         abs(High - Previous_Close), 
         abs(Low - Previous_Close))

ATR_5 = TR.rolling(window=5).mean()
ATR_20 = TR.rolling(window=20).mean()
ATR_Ratio = ATR_20 / ATR_5
```

**Signal Logic:**
- **BUY Signal:** `ATR_Ratio < 1` (Recent volatility > historical - potential breakout)
- **SELL Signal:** `ATR_Ratio > 1` (Excessive volatility - risk aversion)

**Mathematical Intuition:**
- ATR captures the full range of price movement, including gaps
- Low ATR_Ratio indicates increasing volatility (momentum building)
- High volatility can signal trend exhaustion or reversal

---

### 4. Stochastic Oscillators

**Purpose:** Momentum oscillator comparing closing price to price range

**Calculation:**
```python
# %K Line (Fast Stochastic)
%K = ((Close - Low_20) / (High_20 - Low_20)) × 100

# %D Line (Slow Stochastic - smoothed %K)
%D = %K.rolling(window=3).mean()
```

**Signal Logic:**
- **BUY Signal:** `%K < 30 AND %D < 30` (Oversold condition)
- **SELL Signal:** `%K > 70 AND %D > 70` (Overbought condition)

**Mathematical Intuition:**
- Values near 0 indicate price is at 20-day low (oversold)
- Values near 100 indicate price is at 20-day high (overbought)
- %D smoothing reduces false signals
- Mean reversion principle: extreme readings tend to reverse

**Example Plot:** Shows %K and %D lines with 30/70 threshold lines marking oversold/overbought zones.

---

### 5. Relative Strength Index (RSI)

**Purpose:** Momentum oscillator measuring speed and magnitude of price changes

**Calculation:**
```python
# Calculate gains and losses
Gain = max(Close - Previous_Close, 0)
Loss = max(Previous_Close - Close, 0)

# Average gains and losses over 20 days
Avg_Gain = Gain.rolling(window=20).mean()
Avg_Loss = Loss.rolling(window=20).mean()

# Relative Strength
RS = Avg_Gain / Avg_Loss

# RSI Formula
RSI = 100 - (100 / (1 + RS))
```

**Signal Logic:**
- **BUY Signal:** `RSI < 30` (Oversold - strong selling pressure exhausted)
- **SELL Signal:** `RSI > 70` (Overbought - strong buying pressure exhausted)

**Mathematical Intuition:**
- RSI ranges from 0 to 100
- RSI = 50 means equal buying and selling pressure
- RSI > 70 suggests price may be overextended (pullback likely)
- RSI < 30 suggests price may be undervalued (bounce likely)
- The formula normalizes the gain/loss ratio to 0-100 scale

**Example Plot:** Orange RSI line with horizontal green (30) and red (70) threshold lines.

---

### 6. Moving Average Convergence Divergence (MACD)

**Purpose:** Trend-following momentum indicator showing relationship between two EMAs

**Calculation:**
```python
# Exponential Moving Averages
EMA_5 = Close.ewm(span=5, adjust=False).mean()
EMA_20 = Close.ewm(span=20, adjust=False).mean()

# MACD Line
MACD_Value = EMA_20 - EMA_5

# Signal Line (smoothed MACD)
MACD_Signal = MACD_Value.ewm(span=5, adjust=False).mean()
```

**Signal Logic:**
- **BUY Signal:** `MACD_Value > MACD_Signal` (MACD crosses above signal - bullish crossover)
- **SELL Signal:** `MACD_Value < MACD_Signal` (MACD crosses below signal - bearish crossover)

**Mathematical Intuition:**
- MACD measures the difference between fast and slow EMAs
- Positive MACD = short-term momentum stronger than long-term
- Signal line crossovers indicate momentum shifts
- EMAs give more weight to recent prices (exponential decay)

**EMA Weight Formula:**
```
Weight = 2 / (span + 1)
EMA_today = (Close_today × Weight) + (EMA_yesterday × (1 - Weight))
```

**Example Plot:** Blue MACD line and black signal line with buy (green) and sell (red) crossover markers.

---

### 7. Bollinger Bands

**Purpose:** Volatility bands for mean reversion trading

**Calculation:**
```python
# Middle Band (20-day SMA)
SMA_20 = Close.rolling(window=20).mean()

# Standard Deviation
SD_20 = Close.rolling(window=20).std()

# Upper and Lower Bands (±2 standard deviations)
Upper_Band = SMA_20 + (2 × SD_20)
Lower_Band = SMA_20 - (2 × SD_20)
```

**Signal Logic:**
- **BUY Signal:** `Close < Lower_Band` (Price below 2σ - oversold)
- **SELL Signal:** `Close > Upper_Band` (Price above 2σ - overbought)

**Mathematical Intuition:**
- Bands expand during high volatility, contract during low volatility
- 95% of prices should fall within ±2σ (normal distribution assumption)
- Prices touching lower band suggest undervaluation
- Prices touching upper band suggest overvaluation
- "Bollinger Squeeze" (narrow bands) often precedes large moves

**Statistical Foundation:**
```
If returns are normally distributed:
- 68% of prices within ±1σ
- 95% of prices within ±2σ
- 99.7% of prices within ±3σ
```

**Example Plot:** Blue price line with orange/yellow upper/lower bands and orange shaded area between bands.

---

## Trading Strategy Philosophy

### Asymmetric Entry/Exit Logic

The strategy employs **different logic for entries vs exits**, reflecting a conservative risk management philosophy:

**BUY LOGIC (High Conviction Entries):**
```python
BUY = (SMA_Ratio < 1) AND 
      (SMA_Volume_Ratio < 1) AND 
      (ATR_Ratio < 1) AND 
      (%K < 30) AND 
      (%D < 30) AND 
      (RSI < 30) AND 
      (MACD_Value > MACD_Signal) AND 
      (Close < Lower_Band)
```
**All 8 indicators must signal BUY** - This creates a high bar for entry, ensuring:
- Strong confirmation from multiple factors
- Reduced false signals
- Higher probability setups
- Lower trading frequency (fewer commissions/slippage)

**SELL LOGIC (Quick Risk Management):**
```python
SELL = (SMA_Ratio > 1) OR 
       (SMA_Volume_Ratio > 1) OR 
       (ATR_Ratio > 1) OR 
       (%K > 70) OR 
       (%D > 70) OR 
       (RSI > 70) OR 
       (MACD_Value < MACD_Signal) OR 
       (Close > Upper_Band)
```
**Any 1 indicator can trigger SELL** - This creates fast exits for:
- Quick protection against reversals
- Momentum preservation (sell into strength)
- Reduced drawdowns
- Capital preservation

### Why Asymmetric Logic?

**Mathematical Probability:**
- **AND (Entry):** P(Buy) = P(Ind₁) × P(Ind₂) × ... × P(Ind₈) → Very low probability
- **OR (Exit):** P(Sell) = 1 - [(1-P(Ind₁)) × (1-P(Ind₂)) × ... × (1-P(Ind₈))] → High probability

**Investment Philosophy:**
- "Cut losses quickly, let winners run"
- Downside protection more important than missing upside
- Trend-following with strong risk management
- Behavioral finance: Loss aversion (losses hurt ~2x more than gains feel good)

### Backtesting Methodology

**Period:** 2000-01-01 to Present (25+ years)
**Initial Capital:** $100,000 per stock
**Position Sizing:** Full capital allocation (no fractional positions)
**Execution:** Assumes perfect fills at close prices
**Benchmark:** SPY buy-and-hold strategy

**Performance Calculation:**
```python
# Number of shares purchased
shares = floor(capital / entry_price)

# Profit per trade
profit = shares × (exit_price - entry_price)

# Total returns
total_return = sum(all_profits)
profit_percentage = (total_return / initial_capital) × 100
```

---

## Portfolio Optimization (Risk Model)

After backtesting all NASDAQ-100 stocks, the strategy constructs an optimized portfolio using Modern Portfolio Theory.

### Step 1: Sector Analysis

**Methodology:**
1. Rank all stocks by profit performance
2. Analyze top 25 performers by sector
3. Calculate sector representation ratios
4. Select best-performing sectors

**Results (Example):**
- Communication Services: 5/13 = 38.5%
- Healthcare: 5/14 = 35.7%
- **Selected Portfolio:** Communication Services + Healthcare stocks only

**Rationale:** The model performs best on these sectors - sector expertise and specialization.

---

### Step 2: Mean-Variance Optimization (MVO)

**Objective:** Find portfolio weights that optimize the risk-return tradeoff

**Mathematical Framework:**

**Portfolio Return:**
```
Rₚ = Σ(wᵢ × Rᵢ)
```
where:
- wᵢ = weight of asset i
- Rᵢ = expected return of asset i
- Σwᵢ = 1 (weights sum to 100%)

**Portfolio Variance:**
```
σₚ² = Σᵢ Σⱼ (wᵢ × wⱼ × σᵢⱼ)
```
where:
- σᵢⱼ = covariance between assets i and j
- σₚ = √(σₚ²) = portfolio standard deviation (volatility)

**In Matrix Notation:**
```
σₚ² = wᵀ Σ w
```
where:
- w = weight vector
- Σ = covariance matrix
- wᵀ = transpose of w

---

### Step 3: Covariance Matrix Construction

**Data Period:** 2020-01-01 onwards (recent 5 years for relevance)

**Calculation:**
```python
# Log returns for better statistical properties
log_returns = stocks.pct_change().apply(lambda x: np.log(1+x))

# Covariance matrix
cov_matrix = log_returns.cov()
```

**Why Log Returns?**
- More normally distributed
- Additive property: log(1+r₁) + log(1+r₂) = log((1+r₁)(1+r₂))
- Better for multi-period compounding
- Symmetric: log(1.1) ≈ -log(0.909)

**Covariance Interpretation:**
- Diagonal elements = individual asset variances
- Off-diagonal elements = pairwise covariances
- Positive covariance = assets move together
- Negative covariance = assets move opposite (diversification benefit)

**Correlation Matrix:**
```python
corr_matrix = log_returns.corr()
```
Correlation = Covariance / (σᵢ × σⱼ), ranges from -1 to +1

---

### Step 4: Monte Carlo Simulation

**Purpose:** Explore the entire space of possible portfolios to find optimal weights

**Process:**
```python
num_portfolios = 10,000

for i in range(num_portfolios):
    # Generate random weights
    weights = np.random.random(num_assets)
    weights = weights / weights.sum()  # Normalize to sum = 1
    
    # Calculate portfolio return
    returns = np.dot(weights, expected_returns)
    
    # Calculate portfolio variance
    variance = weights @ cov_matrix @ weights.T
    volatility = np.sqrt(variance) × np.sqrt(250)  # Annualized
    
    # Store results
    portfolios[i] = (returns, volatility, weights)
```

**Why 10,000 Simulations?**
- Computational feasibility vs accuracy tradeoff
- Provides sufficient coverage of weight space
- Diminishing returns beyond this number

**Annualization:**
- Returns: multiply by 252 (trading days/year)
- Volatility: multiply by √252 (variance scales linearly with time)

---

### Step 5: Efficient Frontier

**Definition:** The set of portfolios that offer:
- Maximum return for a given level of risk, OR
- Minimum risk for a given level of return

**Key Portfolios Identified:**

**1. Minimum Volatility Portfolio (Red Star):**
```python
min_vol_port = portfolios.iloc[portfolios['Volatility'].idxmin()]
```
- Lowest possible risk
- Conservative investors
- Focus on capital preservation

**2. Optimal Risky Portfolio (Green Star):**
```python
# Maximum Sharpe Ratio
optimal_port = portfolios.iloc[((Returns - Rf) / Volatility).idxmax()]
```
- Best risk-adjusted returns
- Tangency portfolio on efficient frontier
- Optimal balance of risk and return

**Sharpe Ratio:**
```
Sharpe = (Rₚ - Rf) / σₚ
```
where:
- Rₚ = portfolio return
- Rf = risk-free rate (1% annual)
- σₚ = portfolio volatility

**Interpretation:** Units of excess return per unit of risk

---

### Efficient Frontier Visualization

**Plot Components:**

1. **Simulated Portfolios (Scatter Points):**
   - 10,000 dots representing all simulated portfolios
   - X-axis: Volatility (Risk)
   - Y-axis: Expected Returns
   - Color: Sharpe Ratio (viridis colormap)
   - Higher Sharpe = greener color

2. **Minimum Volatility Portfolio (Red Star):**
   - Leftmost point on frontier
   - Size: 600 points
   - Edge: Dark red

3. **Optimal Risky Portfolio (Green Star):**
   - Highest Sharpe ratio
   - Size: 600 points
   - Edge: Dark green
   - **These weights are used for final portfolio**

4. **Colorbar:**
   - Shows Sharpe Ratio scale
   - Helps identify risk-efficient regions

**Mathematical Foundation:**
The efficient frontier is the upper boundary of the feasible set. Any portfolio below this line is sub-optimal (dominated by a portfolio on the frontier with either higher return or lower risk).

---

## Portfolio Analytics

After optimization, the strategy calculates comprehensive performance metrics comparing:
- **Portfolio**: Optimal weighted strategy
- **Benchmark**: SPY (S&P 500) buy-and-hold
- **Active**: Portfolio - Benchmark (excess returns)

### Performance Period for Analytics
**2020-01-01 to Present** (5+ years of recent data)

---

### 1. Sharpe Ratio

**Formula:**
```
Sharpe = (Rₚ - Rf) / σₚ
```

**Calculation:**
```python
# Annualized return
portfolio_return = portfolio_returns.mean() × 252

# Annualized volatility
portfolio_volatility = portfolio_returns.std() × √252

# Risk-free rate
rf = 0.01  # 1% annual

# Sharpe Ratio
sharpe = (portfolio_return - rf) / portfolio_volatility
```

**Interpretation:**
- **> 1.0**: Good risk-adjusted returns
- **> 2.0**: Very good
- **> 3.0**: Excellent
- Negative: Returns below risk-free rate

**Why It Matters:**
- Most widely used risk-adjusted metric
- Penalizes both upside and downside volatility equally
- Allows comparison across different strategies and asset classes

**Rolling Analysis:**
60-day rolling window shows how Sharpe ratio evolves over time, identifying periods of superior/inferior risk-adjusted performance.

---

### 2. Beta (β)

**Formula:**
```
β = Cov(Rₚ, Rₘ) / Var(Rₘ)
```

**Calculation:**
```python
# Covariance between portfolio and market
covariance = np.cov(portfolio_returns, spy_returns)[0][1]

# Market variance
market_variance = np.var(spy_returns)

# Beta
beta = covariance / market_variance
```

**Interpretation:**
- **β = 1.0**: Portfolio moves with market (SPY has β = 1.0 by definition)
- **β > 1.0**: Portfolio is more volatile than market (amplifies market moves)
- **β < 1.0**: Portfolio is less volatile than market (defensive)
- **β < 0**: Portfolio moves opposite to market (rare, hedging strategies)

**Example:**
- β = 1.5: If market goes up 10%, portfolio expected to go up 15%
- β = 0.5: If market goes down 10%, portfolio expected to go down 5%

**Why It Matters:**
- Measures systematic risk (market risk that can't be diversified away)
- Used in Capital Asset Pricing Model (CAPM)
- Important for portfolio diversification

**Rolling Analysis:**
Shows how portfolio's market sensitivity changes over time, useful for risk management.

---

### 3. Alpha (α)

**Formula (CAPM):**
```
α = Rₚ - [Rf + β × (Rₘ - Rf)]
```

**Calculation:**
```python
# Expected return based on CAPM
expected_return = rf + beta × (market_return - rf)

# Alpha (excess return)
alpha = portfolio_return - expected_return
```

**Interpretation:**
- **α > 0**: Outperformance (portfolio beats risk-adjusted expectations)
- **α < 0**: Underperformance (portfolio below risk-adjusted expectations)
- **α = 0**: Portfolio performs exactly as CAPM predicts

**Example:**
- α = 5%: Portfolio returns 5% more than CAPM prediction
- This is the "manager skill" or "excess return" component

**Why It Matters:**
- Measures value added beyond market exposure
- Core metric for active fund managers
- Separates skill from luck (beta exposure)

**Mathematical Intuition:**
CAPM says: Return = Risk-free rate + Risk premium
```
Rₚ = Rf + β × (Rₘ - Rf) + α
```
Alpha is the unexplained component - what CAPM can't explain.

**Rolling Analysis:**
60-day rolling alpha shows periods where strategy adds/destroys value relative to market exposure.

---

### 4. Sortino Ratio

**Formula:**
```
Sortino = (Rₚ - Rf) / σₐ
```
where σₐ = downside deviation (volatility of negative returns only)

**Calculation:**
```python
# Downside returns only
downside_returns = portfolio_returns[portfolio_returns < 0]

# Downside deviation (annualized)
downside_std = downside_returns.std() × √252

# Sortino Ratio
sortino = (portfolio_return - rf) / downside_std
```

**Interpretation:**
- Similar to Sharpe, but only penalizes downside volatility
- **> 2.0**: Good
- **> 3.0**: Very good

**Comparison to Sharpe:**
- **Sharpe**: Penalizes all volatility (upside and downside)
- **Sortino**: Only penalizes downside volatility

**Why Sortino is Better:**
- Investors only care about downside risk (losses)
- Upside volatility is desirable (large gains are good!)
- More realistic risk measure for asymmetric return distributions

**Example:**
- Strategy A: Return = 15%, Total Vol = 20%, Downside Vol = 10%
  - Sharpe = (15%-1%)/20% = 0.70
  - Sortino = (15%-1%)/10% = 1.40 (2x better!)

**Rolling Analysis:**
Shows risk-adjusted performance focusing only on bad volatility.

---

### 5. Calmar Ratio

**Formula:**
```
Calmar = Annual Return / |Max Drawdown|
```

**Calculation:**
```python
# Cumulative returns
cumulative = (1 + portfolio_returns).cumprod()

# Running maximum
running_max = cumulative.expanding().max()

# Drawdown at each point
drawdown = (cumulative - running_max) / running_max

# Maximum drawdown (most negative value)
max_drawdown = drawdown.min()

# Calmar Ratio
calmar = portfolio_return / abs(max_drawdown)
```

**Maximum Drawdown Explanation:**
Peak-to-trough decline during a specific period. Measures worst-case loss from peak.

**Example:**
- Portfolio peaks at $150,000
- Falls to $120,000 (trough)
- Drawdown = (120K - 150K) / 150K = -20%
- Max Drawdown = largest such decline in the period

**Interpretation:**
- **> 1.0**: Return exceeds max drawdown
- **> 2.0**: Good risk-adjusted returns considering worst losses
- Higher is better

**Why It Matters:**
- Focuses on worst-case scenario
- Important for risk-averse investors
- Measures how much return you get per unit of maximum loss
- Better than Sharpe for non-normal return distributions

**Rolling Analysis:**
Rolling 60-day Calmar shows how strategy performs relative to recent worst losses.

---

### 6. Treynor Ratio

**Formula:**
```
Treynor = (Rₚ - Rf) / β
```

**Calculation:**
```python
treynor = (portfolio_return - rf) / beta
```

**Interpretation:**
- Excess return per unit of systematic risk (beta)
- Higher is better
- Compares portfolios with different beta exposures

**Comparison to Sharpe:**
- **Sharpe**: Uses total risk (σ) - for well-diversified portfolios
- **Treynor**: Uses systematic risk (β) - for portfolios as part of larger portfolio

**When to Use:**
- **Sharpe**: Standalone portfolio evaluation (total risk matters)
- **Treynor**: When portfolio is part of larger diversified portfolio (only systematic risk matters, unsystematic risk diversified away)

**Example:**
Portfolio A: Return = 12%, β = 0.8, Rf = 1%
```
Treynor = (12% - 1%) / 0.8 = 13.75%
```
Interpretation: You get 13.75% excess return per unit of market risk.

**Rolling Analysis:**
Shows efficiency of bearing systematic risk over time.

---

### Portfolio vs Benchmark vs Active

**Three-Way Comparison:**

1. **Portfolio (Green Line):**
   - Your optimized strategy's performance
   - Shows absolute returns and risk metrics

2. **Benchmark (Blue Line):**
   - SPY (S&P 500) buy-and-hold
   - Market standard for comparison
   - β = 1.0, α = 0 by definition

3. **Active (Orange Dashed Line):**
   - Portfolio - Benchmark
   - Shows excess returns and risk
   - Positive = outperformance, Negative = underperformance

**Why This Matters:**
- **Attribution Analysis**: Separates skill from market exposure
- **Risk Budgeting**: Shows where active risk is taken
- **Performance Evaluation**: Determines if strategy beats passive investing

**Example Interpretation:**
```
Sharpe Ratio:
- Portfolio: 1.8
- Benchmark: 1.2
- Active: 0.6

Conclusion: Portfolio has better risk-adjusted returns,
but the excess return (active) is moderate relative to 
the additional active risk taken.
```

---

## Results & Visualizations

### 1. Efficient Frontier Plot

**What It Shows:**
- 10,000 simulated portfolios as scatter points
- Color gradient representing Sharpe Ratios (darker = better)
- Red star: Minimum volatility portfolio
- Green star: Maximum Sharpe ratio (optimal portfolio) ← **Used for final weights**

**Key Insights:**
- Portfolios on upper-left boundary are optimal
- Trade-off between risk and return is clear
- Diversification benefits visible (curved shape)

---

### 2. Individual Ratio Charts (6 Charts)

Each ratio has its own line chart showing:
- **Portfolio** (green): Strategy performance
- **Benchmark** (blue): SPY performance  
- **Active** (orange dashed): Portfolio - Benchmark

**60-Day Rolling Windows:** Smooths out daily noise while showing trends

**Common Patterns to Look For:**
- Divergence: Portfolio pulling away from benchmark
- Convergence: Strategy losing edge
- Volatility: Wide swings indicate inconsistent performance
- Trend: Upward trend in active = improving strategy

---

### 3. Portfolio Performance Analysis (4 Subplots)

**Subplot 1: Cumulative Returns**
- Green line (Portfolio) vs Blue line (SPY)
- Shows total wealth accumulation over time
- Slope = return rate
- Steeper = better performance

**Subplot 2: Drawdown Chart**
- Red shaded area showing underwater periods
- Deepest point = maximum drawdown
- Duration = time to recover
- Measures pain/risk during losses

**Subplot 3: Rolling 30-Day Volatility**
- Orange line showing annualized volatility
- Spikes = increased risk periods
- Useful for risk management and position sizing
- Compare to VIX or market volatility

**Subplot 4: Return Distribution Histogram**
- Purple bars showing frequency of daily returns
- Red dashed line = mean return
- Shape reveals:
  - Skewness: More positive or negative returns?
  - Kurtosis: Fat tails (black swan events)?
  - Normality: Gaussian assumption valid?

---

### 4. Portfolio vs SPY Comparison Table

**Metrics Compared:**
1. Annualized Return (%)
2. Annualized Volatility (%)
3. Sharpe Ratio
4. Maximum Drawdown (%)
5. Beta
6. Alpha (%)

**Difference Column:**
Shows excess metrics (Portfolio - SPY)

**Example Interpretation:**
```
Metric                  Portfolio   SPY    Difference
Annualized Return (%)   18.5        12.0   +6.5
Sharpe Ratio            1.8         1.2    +0.6
Max Drawdown (%)        -15.2       -18.5  +3.3 (better)

Conclusion: Portfolio delivers 6.5% excess annual return 
with better risk-adjusted returns and smaller drawdowns.
```

---

## Installation & Usage

### Requirements

```bash
Python 3.8+
pandas >= 2.0.0
numpy >= 1.20.0
yfinance >= 0.2.0
matplotlib >= 3.5.0
seaborn >= 0.12.0
beautifulsoup4 >= 4.10.0
lxml >= 4.9.0
scikit-learn >= 1.0.0
statsmodels >= 0.13.0
```

### Setup

```bash
# Clone or download the repository
cd "Quant Proj"

# Create virtual environment
python3 -m venv venv

# Activate virtual environment
source venv/bin/activate  # On macOS/Linux
# or
venv\Scripts\activate  # On Windows

# Install dependencies
pip install pandas numpy yfinance matplotlib seaborn beautifulsoup4 lxml scikit-learn statsmodels
```

### Running the Notebook

```bash
# Start Jupyter Notebook
jupyter notebook "Final Project Code.ipynb"

# Or use VS Code with Jupyter extension
code "Final Project Code.ipynb"
```

### Execution Order

**IMPORTANT:** Execute cells sequentially from top to bottom.

1. **Cell 1-3:** Package imports and data collection (Wikipedia + Yahoo Finance)
2. **Cell 4-30:** Technical indicator calculations (all 8 indicators)
3. **Cell 31:** Trading strategy and backtesting loop (takes 5-10 minutes)
4. **Cell 32-35:** Sector analysis and portfolio construction
5. **Cell 36:** Efficient Frontier optimization and visualization
6. **Cell 37-40:** Portfolio weight application
7. **Cell 41-60:** Portfolio analytics and visualizations

**Expected Runtime:** 10-15 minutes for complete execution

---

## Key Takeaways

### Strategy Strengths
✅ **Diversified Signal Generation**: 8 independent indicators reduce false signals  
✅ **Asymmetric Risk Management**: Conservative entries, fast exits  
✅ **Sector Specialization**: Focuses on best-performing sectors  
✅ **Scientific Optimization**: MPT and Efficient Frontier for optimal weights  
✅ **Comprehensive Analytics**: 6 risk-adjusted ratios with rolling windows  
✅ **Long Track Record**: 25+ years of backtesting (2000-2025)  

### Strategy Limitations
⚠️ **No Rebalancing**: Static weights applied to historical backtests  
⚠️ **No Transaction Costs**: Assumes zero commissions and slippage  
⚠️ **Perfect Execution**: Assumes fills at close prices  
⚠️ **Survivorship Bias**: Uses current NASDAQ-100 constituents (delisted stocks excluded)  
⚠️ **Look-Ahead Bias**: Uses all data in optimization (no walk-forward testing)  
⚠️ **Market Regime**: Strategy may perform differently in various market conditions  
⚠️ **Overfitting Risk**: 8 indicators may be curve-fit to historical data  

### Future Enhancements
🔮 Walk-forward optimization with rolling windows  
🔮 Transaction cost modeling (commissions, slippage, market impact)  
🔮 Dynamic rebalancing with periodic weight updates  
🔮 Machine learning for indicator weighting  
🔮 Out-of-sample testing on holdout period  
🔮 Risk parity or factor-based portfolio construction  
🔮 Options strategies for hedging and income generation  

---

## Theoretical Foundations

### Modern Portfolio Theory (MPT)
**Developed by:** Harry Markowitz (1952, Nobel Prize 1990)

**Core Principles:**
1. Investors are risk-averse (prefer less risk for same return)
2. Returns are normally distributed (Gaussian assumption)
3. Investors care about mean (return) and variance (risk)
4. Diversification reduces risk without reducing expected return

**Key Formula:**
```
Maximize: Utility = E(Rₚ) - (½ × λ × σₚ²)
```
where λ = risk aversion coefficient

### Capital Asset Pricing Model (CAPM)
**Developed by:** William Sharpe (1964, Nobel Prize 1990)

**Core Formula:**
```
E(Rᵢ) = Rf + βᵢ × [E(Rₘ) - Rf]
```

**Interpretation:**
- Expected return = Risk-free rate + Risk premium
- Risk premium = Beta × Market risk premium
- Only systematic risk (beta) is compensated
- Unsystematic risk can be diversified away

### Efficient Market Hypothesis (EMH)
**Developed by:** Eugene Fama (1970, Nobel Prize 2013)

**Three Forms:**
1. **Weak**: Prices reflect all past trading information (technical analysis ineffective)
2. **Semi-Strong**: Prices reflect all public information (fundamental analysis ineffective)
3. **Strong**: Prices reflect all information, public and private (insider trading ineffective)

**This Strategy's Position:**
- Assumes weak-form EMH is **not fully efficient**
- Technical analysis can generate alpha
- Market anomalies and behavioral biases create opportunities
- Trend persistence and momentum exist

---

## Mathematical Appendix

### Sharpe Ratio Derivation
```
Utility = E(Rₚ) - (½ × λ × σₚ²)

For mean-variance investor, optimal portfolio maximizes:
(E(Rₚ) - Rf) / σₚ

This is the Sharpe Ratio - slope of Capital Allocation Line (CAL)
```

### Beta Calculation (Detailed)
```
β = Cov(Rₚ, Rₘ) / Var(Rₘ)
  = ρₚₘ × (σₚ / σₘ)

where:
- ρₚₘ = correlation between portfolio and market
- σₚ = portfolio standard deviation
- σₘ = market standard deviation

From regression: Rₚ = α + β × Rₘ + ε
β is the regression coefficient (slope)
```

### Portfolio Variance (Detailed)
```
For 2 assets:
σₚ² = w₁²σ₁² + w₂²σ₂² + 2w₁w₂σ₁σ₂ρ₁₂

For n assets:
σₚ² = Σᵢ Σⱼ wᵢwⱼσᵢⱼ = wᵀΣw

Diversification benefit:
σₚ < Σᵢ(wᵢσᵢ) if ρᵢⱼ < 1
```

### Log Returns Properties
```
Simple return: r = (Pₜ - Pₜ₋₁) / Pₜ₋₁
Log return: R = ln(Pₜ / Pₜ₋₁) = ln(1 + r)

Properties:
1. Time-additivity: R₁₊₂ = R₁ + R₂
2. Symmetric: R(Pₜ → Pₜ₊₁) = -R(Pₜ₊₁ → Pₜ)
3. Normal distribution (Central Limit Theorem)
4. Easier for statistical inference

Approximation:
R ≈ r when |r| is small
ln(1 + r) ≈ r - r²/2 + r³/3 - ...
```

---

## References

### Academic Papers
1. Markowitz, H. (1952). "Portfolio Selection." *Journal of Finance*, 7(1), 77-91.
2. Sharpe, W. F. (1964). "Capital Asset Prices: A Theory of Market Equilibrium." *Journal of Finance*, 19(3), 425-442.
3. Fama, E. F. (1970). "Efficient Capital Markets: A Review of Theory and Empirical Work." *Journal of Finance*, 25(2), 383-417.
4. Sortino, F. A., & Price, L. N. (1994). "Performance Measurement in a Downside Risk Framework." *Journal of Investing*, 3(3), 59-64.

### Books
1. Bodie, Z., Kane, A., & Marcus, A. J. (2018). *Investments* (11th ed.). McGraw-Hill.
2. Murphy, J. J. (1999). *Technical Analysis of the Financial Markets*. New York Institute of Finance.
3. Pardo, R. (2008). *The Evaluation and Optimization of Trading Strategies* (2nd ed.). Wiley.

### Technical Indicators
1. Bollinger, J. (2002). *Bollinger on Bollinger Bands*. McGraw-Hill.
2. Wilder, J. W. (1978). *New Concepts in Technical Trading Systems*. Trend Research.
3. Lane, G. (1984). "Lane's Stochastics." *Technical Analysis of Stocks and Commodities*, 2(3).

---

## License & Disclaimer

**Educational Purpose:** This project is for educational and research purposes only.

**Not Financial Advice:** This is not investment advice. Past performance does not guarantee future results.

**Risk Warning:** Trading stocks involves significant risk of loss. Only trade with capital you can afford to lose.

**No Warranty:** The code is provided "as is" without warranty of any kind.

---

## Contact & Contributing

For questions, suggestions, or contributions, please refer to the notebook's metadata or repository information.

**Version:** 1.0  
**Last Updated:** November 27, 2025  
**Author:** [Your Name/Username]

---

*This README provides comprehensive documentation of the quantitative trading strategy, technical indicators, portfolio optimization methodology, and performance analytics contained in the Jupyter notebook.*
