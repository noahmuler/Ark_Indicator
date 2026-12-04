# Ark Indicator - Smart Money Concepts Toolkit

## 📋 Table of Contents
- [Overview](#overview)
- [Installation](#installation)
- [Features](#features)
- [Configuration](#configuration)
- [Trading Sessions](#trading-sessions)
- [Technical Specifications](#technical-specifications)
- [Usage Guide](#usage-guide)
- [Troubleshooting](#troubleshooting)
- [Changelog](#changelog)
- [Support](#support)
- [Glossary](./GLOSSARY.md)

## 🎯 Overview

**Ark Indicator** is a professional-grade TradingView Pine Script v6 indicator implementing institutional Smart Money Concepts (SMC) for advanced trading analysis. Designed for traders seeking institutional-level market structure analysis with comprehensive visualization tools.

### Exness Terminal Indie v5 port

The Exness Terminal Indie v5 port is split into three indicators to keep each script within the platform's drawing-change limit. The Sessions and Time indicator and the Volume indicator are complete; the Smart Money Concepts indicator remains in progress:

1. **Complete:** [Ark_Indicator_Exness_Sessions.indie5](./Ark_Indicator_Exness_Sessions.indie5) — killzones, daily/weekly time markers, liquidity timing, and ORB. Active killzones update live; labels have black backgrounds and sit centered just above session highs; ORB is enabled by default and shows current and previous NYSE ranges with high, midpoint, and low lines.
2. [Ark_Indicator_Exness_SMC.indie5](./Ark_Indicator_Exness_SMC.indie5) — order blocks, FVG/MOG, equal highs/lows, and MSS.
3. **Complete:** [Ark_Indicator_Exness_Volume.indie5](./Ark_Indicator_Exness_Volume.indie5) — volume profile levels, CVD, anchored VWAP/bands, moving averages, and dashboard. It omits both volume-profile histograms and draws only current-day and previous-day POC, VAH, and VAL. Levels use a 512-bin calculation with candle volume apportioned by each bar's price overlap; the value area expands to 70% of volume around the POC. Because the platform supplies OHLCV bars rather than trade-by-trade volume-at-price data, these are higher-resolution OHLCV estimates, not exact exchange volume profiles. Up to 3,000 bars are retained to cover a full day on common intraday timeframes. Both periods use the same calculation and styling: orange dashed POC, green solid VAH, and purple solid VAL; previous-day lines retain yesterday's prices. The horizontal dashboard is positioned inside the chart and presents ARK, asset, RSI, session, CVD, and liquidity values in one row; RSI values are green at/above 50 and purple below, while CVD is green for up, purple for down, and gray when flat. The 21 EMA uses native dashed styling.

Add all three indicators to the chart; remove the previous combined Indie indicator if it is already installed. Indie has different drawing and input APIs, so some visual details and controls differ from the Pine version. The original Pine scripts remain unchanged.

### 🚀 Key Features
- **Session Killzones** - Sydney/Asia/London/NY AM/PM with customizable boundaries
- **Order Blocks & Breaker Blocks** - Institutional liquidity zones with mitigation detection
- **Fair Value Gaps (FVG)** - ATR-filtered imbalance detection with MOG overlap prevention
- **Market Structure Shifts (MSS/CHoCH)** - Pivot-based structure change identification
- **Equal Highs/Lows (EQH/EQL)** - Threshold-based support/resistance zones
- **Market Open Gaps (MOG)** - Daily gap detection with extension logic
- **Liquidity Timing Lines** - Vertical markers for key session times
- **Moving Averages** - 21EMA/50SMA/200SMA for trend analysis
- **Real-time Dashboard** - RSI, session, and liquidity status display

## 🛠️ Installation

### Prerequisites
- TradingView account with Pine Script access
- Recommended: Premium account for full functionality

### Installation Steps
1. **Copy Script**: Copy `Ark_Indicator_copy.pine` content
2. **Open Pine Editor**: TradingView → Pine Editor tab
3. **Paste & Save**: Paste script → Save as "Ark Indicator"
4. **Add to Chart**: Click "Add to Chart" button
5. **Configure**: Open indicator settings to customize parameters
6. **Test**: Recommended testing on 1H or 15M XAUUSD chart

### First-Time Setup
- Enable all features in settings panel
- Configure session colors for visibility
- Set appropriate timeframe limits (≤45M for killzones)
- Verify timezone settings (EST/EDT)

## ⚙️ Configuration

### 📍 Timezone Settings
- **Sessions**: UTC-4 (NY Time) / UTC-5 (EST)
- **Alignment**: Institutional trading hours
- **Auto-adjust**: Daylight saving time compatible

### 🔧 Technical Parameters
```
FVG Filter: 1.2 ATR multiplier
MOG Settings: Independent detection (no overlap)
Order Block Length: 5 bars swing detection
MSS Detection: 7 bars pivot length
Liquidity Labels: Vertical timing markers
ATR Periods: 14 (liquidity), 144 (FVG), 200 (EQH/EQL)
```

### 🎨 Visual Settings
- **Killzones**: Configurable colors and extensions
- **Order Blocks**: Bullish/Bearish color schemes
- **Labels**: Unified text display control
- **Lines**: Finite drawing (no infinite extension)
- **Dashboard**: Real-time information panel

## 🕐 Trading Sessions (EST/EDT)

| Session | Time Range | Description | Liquidity Impact |
|---------|------------|-------------|------------------|
| Pre-Asian | 6PM-8PM | Asian preparation | Moderate |
| Asian Open | 8PM-9:30PM | Tokyo session start | High |
| Pre-London | 1AM-3AM | European preparation | Moderate |
| London Open | 3AM-4:30AM | London session start | Very High |
| Pre-NY | 6:30AM-8AM | US preparation | High |
| NY Open | 8AM | US cash session start | Very High |
| NYSE | 9:30AM | NYSE opening | Peak |
| London Close | 10AM-11AM | London-US overlap | High |

### Session Characteristics
- **High Liquidity**: London/NY overlap, major opens
- **Moderate Liquidity**: Preparation sessions
- **Peak Volatility**: NYSE open (9:30AM EST)
- **24/5 Coverage**: Continuous weekday coverage

## 📊 Technical Specifications

### 🎯 Performance Metrics
- **Timeframe Range**: 1M - 1H (optimized)
- **Killzone Display**: ≤45M timeframes (configurable)
- **Object Limits**: 500 lines/labels/boxes each
- **Bars Back**: 500 (historical analysis)
- **Update Frequency**: Real-time (tick-by-tick)

### 🔍 Detection Logic
- **FVG**: Independent gap detection with MOG overlap prevention (`low > high[2]`, `high < low[2]`)
- **MOG**: Daily open gaps via `day_change` trigger
- **MSS**: Pivot-based structure changes (killzones only)
- **EQH/EQL**: ATR threshold comparison
- **Order Blocks**: Swing detection with mitigation

### 🛡️ Error Handling
- Comprehensive null value checks
- Array bounds validation
- Timezone offset corrections
- Object lifecycle management

## ✅ Production Status

### 🎉 Completed Features
```
Market Structure Shifts (MSS) - Perfect
Equal Highs/Lows (EQH/EQL) - Perfect
Market Open Gaps (MOG) - Perfect
Order Blocks & Breaker Blocks - Perfect
Moving Averages (21/50/200) - Perfect
Fair Value Gaps (FVG) - MOG overlap prevention active
Liquidity Timing Lines - Vertical markers
Dashboard & Indicators - Real-time display
Session Killzones - Full implementation
Documentation - Production ready
```

### 📋 Deployment Checklist
- [x] All core features implemented
- [x] Independent detection logic
- [x] Comprehensive error handling
- [x] Production documentation
- [x] Performance optimization
- [x] User guide completed

**🚀 Ready for production deployment**

## 📖 Usage Guide

### Basic Usage
1. **Load Indicator**: Add to chart from indicators list
2. **Configure Settings**: Adjust colors and parameters
3. **Select Timeframe**: Recommended 15M-1H for analysis
4. **Monitor Sessions**: Watch for killzone activity
5. **Identify Zones**: Order blocks, FVGs, EQH/EQL
6. **Track Structure**: MSS for trend changes

### Advanced Features
- **Liquidity Timing**: Monitor vertical session markers
- **Dashboard**: Real-time RSI and session status
- **Gap Analysis**: Independent FVG/MOG detection
- **Structure Analysis**: MSS within killzones only

## 🔧 Troubleshooting

### Common Issues
- **No Killzones Displayed**: Check timeframe limit (≤45M)
- **Missing Labels**: Enable text display settings
- **Timezone Issues**: Verify UTC-4/UTC-5 settings
- **Performance**: Reduce object limits if needed

### Support
- Check settings configuration
- Verify timezone alignment
- Test on different timeframes
- Review documentation for parameters
