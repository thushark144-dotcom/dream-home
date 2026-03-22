# ICT Trading Assistant

Algorithmic trading decision support system implementing ICT-based framework with two independent strategy modes: **Midnight Strategy** and **Manipulation Strategy**.

## Features

- **Dual Strategy Modes**: Fully independent Midnight and Manipulation strategies
- **Standard Deviation Zones**: Exact price ranges for manual chart marking
- **Signal Generation**: Contextual BUY/SELL signals with strict validation
- **Trade Tracking**: Real-time status monitoring (RUNNING/TP HIT/SL HIT)
- **SMT Detection**: XAU/USD vs XAG/USD divergence analysis
- **TradingView Integration**: Webhook-based price data ingestion
- **Console Output**: Clean, structured text output for decision support

## Strategy Modes

### Mode A: Midnight Strategy
- Valid once per NY trading day (UTC-4/-5)
- Resets every new NY day
- SD zones drawn from MOR (Midnight Opening Range) high/low
- Direction locked on first MOR break
- Premium/Discount logic for entry validation

### Mode B: Manipulation Strategy
- Valid anytime, operates on 1-minute timeframe
- SD drawn from absolute bottom (BUY) or top (SELL) of manipulation leg
- Anchored from manipulation extreme → left swing
- Requires displacement confirmation
- Zones do NOT carry over to next day

## Installation

1. **Clone/Navigate to the directory**:
```bash
cd "d:\forex antigravity algo"
```

2. **Install dependencies**:
```bash
pip install -r requirements.txt
```

## Usage

### Start the Trading Engine

**Midnight Strategy Mode** (default):
```bash
python src/main.py --mode midnight
```

**Manipulation Strategy Mode**:
```bash
python src/main.py --mode manipulation
```

**Custom webhook server**:
```bash
python src/main.py --mode midnight --host 0.0.0.0 --port 8000
```

### TradingView Webhook Setup

1. **Webhook URL**: `http://your-server-ip:8000/webhook`

2. **Alert Message** (JSON format):
```json
{
  "symbol": "{{ticker}}",
  "timeframe": "{{interval}}",
  "timestamp": "{{time}}",
  "open": {{open}},
  "high": {{high}},
  "low": {{low}},
  "close": {{close}},
  "volume": {{volume}}
}
```

3. **Configure in TradingView**:
   - Create alert on XAUUSD or XAGUSD
   - Set timeframe to 1 minute
   - Set webhook URL to your server
   - Use JSON message format above

## Output Examples

### SD Zones Output
```
==================================================
SD ZONES (MIDNIGHT)
==================================================
SYMBOL: XAUUSD

Silver Bullet Zone (Upper):
  3020.00 – 3030.00
Silver Bullet Zone (Lower):
  2970.00 – 2980.00

Minor Retracement Zone (Upper):
  3040.00 – 3050.00
Minor Retracement Zone (Lower):
  2950.00 – 2960.00

Major Reversal Zone (Upper):
  3080.00 – 3090.00
Major Reversal Zone (Lower):
  2910.00 – 2920.00

==================================================
```

### Signal Output
```
==================================================
SIGNAL GENERATED
==================================================
MODEL MODE: Midnight
SIGNAL TYPE: BUY
SYMBOL: XAUUSD
TIMEFRAME: 1M
ENTRY ZONE: 2950.00 – 2960.00
SD ZONE: Minor Retracement Zone (Lower)
STATUS: ACTIVE
FPFVG: Unmitigated
SMT: Bullish
TIMESTAMP: 2024-01-27T12:30:00
==================================================
```

### Trade Update Output
```
==================================================
TRADE UPDATE
==================================================
SYMBOL: XAUUSD
TIMEFRAME: 1M
STATUS: TP HIT
CURRENT PRICE: 3010.00
SD POSITION: Silver Bullet Zone (Upper)
TIMESTAMP: 2024-01-27T12:45:00
==================================================
```

## Project Structure

```
d:/forex antigravity algo/
├── src/
│   ├── config.py                   # Configuration constants
│   ├── time_manager.py             # NY session time handling
│   ├── sd_calculator.py            # SD zone calculations
│   ├── midnight_strategy.py        # Midnight Strategy (Mode A)
│   ├── manipulation_strategy.py    # Manipulation Strategy (Mode B)
│   ├── signal_generator.py         # Signal generation & validation
│   ├── smt_detector.py             # SMT divergence detection
│   ├── trade_tracker.py            # Trade monitoring
│   ├── projection_calculator.py    # SD projections
│   ├── output_formatter.py         # Console output formatting
│   ├── webhook_receiver.py         # TradingView webhook handler
│   ├── trading_engine.py           # Main orchestrator
│   └── main.py                     # Entry point
├── requirements.txt
└── README.md
```

## Critical Rules

1. **Never mix Midnight & Manipulation** for the same SD calculation
2. **Never redraw SD after locking**
3. **Never generate signals outside SD zones**
4. **Never auto-enter trades** - this is a decision support system only
5. **Only one mode active per analysis**
6. **Midnight zones reset daily** at True Day Open (12:00 AM NY)
7. **Manipulation zones do NOT carry over** to next day

## No Broker Integration

This system does **NOT**:
- Execute trades automatically
- Connect to broker APIs
- Place orders via MT4/MT5
- Require broker credentials

This is purely a **decision support and signal tracking system** for manual trading.

## Support

For issues or questions, refer to the implementation plan and module documentation.

## License

Proprietary - Internal Use Only
