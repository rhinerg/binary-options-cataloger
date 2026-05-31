# Binary Options Cataloger for IQ Option

A Python-based cataloger for 1-minute binary options trades on IQ Option. This tool monitors price movements, catalogs trades, and maintains a comprehensive trading history.

## Features

- Real-time price monitoring for multiple assets
- 1-minute candle analysis
- Trade cataloging and logging
- CSV export functionality
- JSON-based trade database
- Risk management tracking
- Trade statistics and performance metrics

## Project Structure

```
binary-options-cataloger/
├── src/
│   ├── __init__.py
│   ├── cataloger.py          # Main cataloger class
│   ├── iq_option_client.py   # IQ Option API wrapper
│   ├── trade_manager.py      # Trade tracking and management
│   ├── price_monitor.py      # Real-time price monitoring
│   └── indicators.py         # Technical indicators
├── config/
│   ├── __init__.py
│   └── settings.py           # Configuration settings
├── data/
│   ├── trades.json           # Trade history database
│   └── exports/              # CSV exports directory
├── tests/
│   ├── __init__.py
│   └── test_cataloger.py
├── requirements.txt
├── main.py                   # Entry point
└── .env.example              # Environment variables template
```

## Installation

1. Clone the repository:
```bash
git clone https://github.com/rhinerg/binary-options-cataloger.git
cd binary-options-cataloger
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Configure your credentials:
```bash
cp .env.example .env
# Edit .env with your IQ Option credentials
```

## Usage

```python
from src.cataloger import BinaryOptionsCataloger

# Initialize cataloger
cataloger = BinaryOptionsCataloger()

# Connect to IQ Option
if cataloger.connect():
    # Start monitoring
    cataloger.start_monitoring(['EURUSD', 'GBPUSD'])
    
    # Record a trade
    cataloger.record_trade(
        asset='EURUSD',
        direction='CALL',
        entry_price=1.0950,
        exit_price=1.0955,
        result='WIN'
    )
    
    # View statistics
    stats = cataloger.get_trade_statistics()
    cataloger.print_summary()
    
    # Export trades
    cataloger.export_trades_to_csv('trades_export.csv')
```

## Configuration

Edit `.env` file with your settings:

```env
IQ_OPTION_EMAIL=your_email@example.com
IQ_OPTION_PASSWORD=your_password
IQ_OPTION_DEMO=True  # Use demo account
ASSETS=EURUSD,GBPUSD,USDJPY,AUDUSD
TIMEFRAME=60  # 1 minute in seconds
RISK_PER_TRADE=10  # USD per trade
```

## Requirements

- Python 3.8+
- IQ Option account (demo recommended)
- Internet connection

## ⚠️ Important Disclaimers

**WARNING**: Trading binary options involves substantial risk of loss.

- This tool is for educational purposes only
- Always use a demo account first
- Never risk money you cannot afford to lose
- Binary options trading is illegal in many jurisdictions
- Test thoroughly before any live trading

## License

MIT License - See LICENSE file for details

## Support

For issues and questions, please open a GitHub issue.
