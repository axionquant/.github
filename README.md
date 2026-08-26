# AxionQuant

Unified financial data API for market prices, fundamentals, disclosures, macroeconomic, and alternative data - built for long-horizon research and quantitative modeling.

[axionquant.com](https://axionquant.com) · [Docs](https://axionquant.com/docs) · [Get a free API key](https://axionquant.com/login)

## SDKs & Tools

| Language | Repository | Package |
|---|---|---|
| Python | [python-sdk](https://github.com/axionquant/python-sdk) | [![PyPI](https://img.shields.io/pypi/v/axionquant-sdk)](https://pypi.org/project/axionquant-sdk/) |
| JavaScript / TypeScript | [js-sdk](https://github.com/axionquant/js-sdk) | [![npm](https://img.shields.io/npm/v/@axionquant/sdk)](https://www.npmjs.com/package/@axionquant/sdk) |
| C | [c-sdk](https://github.com/axionquant/c-sdk) | — |
| MCP Server | [mcp-server](https://github.com/axionquant/mcp-server) | [![npm](https://img.shields.io/npm/v/@axionquant/mcp)](https://www.npmjs.com/package/@axionquant/mcp) |

## Data coverage

Stocks, ETFs, Forex, Futures, Indices, Crypto, Earnings, SEC Filings, Economics, News, Credit, ESG, Supply Chain, Sentiment, Web Traffic

## Quick start

```bash
pip install axionquant-sdk
```

```python
from axion import Axion
client = Axion("YOUR_API_KEY")
quote = client.get_stock_prices("AAPL")
```

---
[Read the docs](https://axionquant.com/docs) · [Contact us](https://axionquant.com/contact)
