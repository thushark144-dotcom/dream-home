# Quick Start Guide - ICT Trading Assistant

## Setup (First Time Only)

1. **Install Python dependencies**:
```bash
cd "d:\forex antigravity algo"
pip install -r requirements.txt
```

## Running the System

### Terminal 1: Start the Trading Engine

**For Midnight Strategy**:
```bash
python src/main.py --mode midnight
```

**For Manipulation Strategy**:
```bash
python src/main.py --mode manipulation
```

You should see:
```
============================================================
ICT TRADING ASSISTANT
Algorithmic Trading Decision Support System
============================================================

Active Mode: Midnight
Webhook Server: http://0.0.0.0:8000/webhook

Waiting for TradingView webhooks...
============================================================
```

### Terminal 2: Send Test Data (Optional - For Testing Without TradingView)

In a **new terminal** window:

**Test Midnight Strategy**:
```bash
python tests/test_webhook_sender.py --strategy midnight
```

**Test Manipulation Strategy**:
```bash
python tests/test_webhook_sender.py --strategy manipulation
```

**Test All**:
```bash
python tests/test_webhook_sender.py --strategy all
```

## Expected Output

### Midnight Strategy Output

**During MOR (12:01-12:29 AM NY)**:
```
[2024-01-27 00:05:00 EST] Updating MOR: High=3005.00, Low=2998.00
[2024-01-27 00:15:00 EST] Updating MOR: High=3008.00, Low=2995.00
```

**MOR Lock (After 12:29 AM)**:
```
[2024-01-27 00:30:00 EST] MOR LOCKED
MOR High: 3012.00
MOR Low: 2990.00

==================================================
SD ZONES (MIDNIGHT)
==================================================
SYMBOL: XAUUSD

Silver Bullet Zone (Upper):
  3020.00 – 3025.00
Silver Bullet Zone (Lower):
  2977.00 – 2982.00
...
```

**Direction Lock**:
```
[2024-01-27 00:35:00 EST] DIRECTION LOCKED: BULLISH
```

**Signal Generation**:
```
==================================================
SIGNAL GENERATED
==================================================
MODEL MODE: Midnight
SIGNAL TYPE: BUY
SYMBOL: XAUUSD
TIMEFRAME: 1M
ENTRY ZONE: 2977.00 – 2982.00
SD ZONE: Silver Bullet Zone (Lower)
STATUS: ACTIVE
FPFVG: Unmitigated
SMT: Bullish
==================================================
```

### Manipulation Strategy Output

**Manipulation Detection**:
```
[2024-01-27T10:12:00+00:00] MANIPULATION LEG IDENTIFIED
Direction: BUY
Manipulation Extreme: 2982.00
Left Swing: 3010.00
```

**Displacement**:
```
[2024-01-27T10:15:00+00:00] DISPLACEMENT CONFIRMED

==================================================
SD ZONES (MANIPULATION)
==================================================
SYMBOL: XAUUSD

Silver Bullet Zone:
  2996.00 – 3003.00
Minor Retracement Zone:
  3010.00 – 3019.00
Major Reversal Zone:
  3038.00 – 3047.00
...
```

**Signal**:
```
==================================================
SIGNAL GENERATED
==================================================
MODEL MODE: Manipulation
SIGNAL TYPE: BUY
SYMBOL: XAUUSD
...
```

## TradingView Webhook Configuration

### 1. In TradingView Alert Settings:

**Webhook URL**: `http://your-server-ip:8000/webhook`

(Replace `your-server-ip` with your actual server IP or use `localhost` if testing locally)

### 2. Alert Message (JSON Format):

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

### 3. Settings:
- **Trigger**: Every time (Once Per Bar Close for 1M)
- **Expiration**: Open-ended
- **Webhook enabled**: ✓ Checked

## Manual Chart Marking

Use the SD zone price ranges from console output to manually mark levels on your chart:

**Example**:
```
Silver Bullet Zone: 3020.00 – 3025.00
```

Draw a box or horizontal lines on your TradingView chart between these exact prices.

## Stopping the System

Press `Ctrl+C` in the terminal running the trading engine.

It will print the current strategy state before shutting down.

## Troubleshooting

**Port already in use**:
```bash
python src/main.py --mode midnight --port 8001
```

**Can't connect from TradingView**:
- Make sure firewall allows incoming connections on port 8000
- Check your server's public IP address
- Consider using ngrok for testing: `ngrok http 8000`

**No output during MOR**:
- Verify system time/timezone
- Check that timestamps in webhooks are in ISO format with timezone
- Ensure NY timezone (UTC-4 or UTC-5) is properly detected

## Files Created

- **13 Core Modules** in `src/`
- **Mock Test Data** in `tests/sample_data/`
- **Test Script** in `tests/test_webhook_sender.py`
- **Documentation** in `README.md`

## Next Steps

1. Start the engine with desired mode
2. Test with mock data first
3. Configure TradingView webhooks
4. Monitor console output for SD zones and signals
5. Manually mark zones on your chart
6. Make trading decisions based on signals
