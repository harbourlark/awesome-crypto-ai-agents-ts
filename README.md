# Awesome Crypto AI Agents in TypeScript [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of TypeScript and Node.js projects for crypto trading with AI agents: exchange SDKs, MCP servers, agent skills, multi-agent frameworks, market data tools, and risk controls.

The list favours projects that are maintained, documented and usable from Node.js. Entries say what a project does, not how good it is. Suggestions are welcome, see [CONTRIBUTING.md](CONTRIBUTING.md).

## Contents

- [Exchange TypeScript SDKs](#exchange-typescript-sdks)
- [MCP Servers](#mcp-servers)
- [Agent Skills and Toolkits](#agent-skills-and-toolkits)
- [Agent Framework Tool Adapters](#agent-framework-tool-adapters)
- [Multi-Agent and Trading Frameworks](#multi-agent-and-trading-frameworks)
- [Market Data and Terminals](#market-data-and-terminals)
- [Risk Controls and Testnets](#risk-controls-and-testnets)
- [Related Lists](#related-lists)

## Exchange TypeScript SDKs

### Siebly SDKs

Typed REST and WebSocket clients maintained by [Siebly](https://siebly.io/). Product overview at [siebly.com](https://siebly.com/), reference documentation at [docs.siebly.com](https://docs.siebly.com/).

- [sieblyio/hyperliquid-api](https://github.com/sieblyio/hyperliquid-api) (`@siebly/hyperliquid-api`, [docs](https://docs.siebly.com/hyperliquid/)) - Hyperliquid info, exchange and WebSocket APIs.
- [sieblyio/binance](https://github.com/sieblyio/binance) (`binance`, [docs](https://docs.siebly.com/binance/)) - Binance spot, margin, USD-M and COIN-M futures, portfolio margin and WebSockets.
- [sieblyio/bybit-api](https://github.com/sieblyio/bybit-api) (`bybit-api`, [docs](https://docs.siebly.com/bybit/)) - Bybit V5 REST, WebSocket streams and WebSocket API.
- [sieblyio/okx-api](https://github.com/sieblyio/okx-api) (`okx-api`, [docs](https://docs.siebly.com/okx/)) - OKX V5 REST and WebSockets, including demo trading.
- [sieblyio/bitget-api](https://github.com/sieblyio/bitget-api) (`bitget-api`, [docs](https://docs.siebly.com/bitget/)) - Bitget spot, futures and unified account APIs.
- [sieblyio/gateio-api](https://github.com/sieblyio/gateio-api) (`gateio-api`, [docs](https://docs.siebly.com/gateio/)) - Gate.io (Gate.com) APIv4 REST and WebSockets.
- [sieblyio/kucoin-api](https://github.com/sieblyio/kucoin-api) (`kucoin-api`, [docs](https://docs.siebly.com/kucoin/)) - KuCoin spot, futures and unified trading account APIs.
- [sieblyio/coinbase-api](https://github.com/sieblyio/coinbase-api) (`coinbase-api`, [docs](https://docs.siebly.com/coinbase/)) - Coinbase Advanced Trade, Exchange, International and App APIs.
- [sieblyio/kraken-api](https://github.com/sieblyio/kraken-api) (`@siebly/kraken-api`, [docs](https://docs.siebly.com/kraken/)) - Kraken spot and futures REST and WebSockets.
- [sieblyio/htx-api](https://github.com/sieblyio/htx-api) (`@siebly/htx-api`, [docs](https://docs.siebly.com/htx/)) - HTX (formerly Huobi) spot and futures APIs.

### Exchange and community SDKs

- [binance/binance-connector-js](https://github.com/binance/binance-connector-js) - Binance's own JavaScript connector for its public API.
- [nktkas/hyperliquid](https://github.com/nktkas/hyperliquid) - Hyperliquid API SDK for JavaScript runtimes, written in TypeScript.
- [nomeida/hyperliquid](https://github.com/nomeida/hyperliquid) - JavaScript and TypeScript wrapper for the Hyperliquid API.
- [coinbase/coinbase-sdk-nodejs](https://github.com/coinbase/coinbase-sdk-nodejs) - Coinbase Node.js SDK.

## MCP Servers

Model Context Protocol servers let assistants such as Claude Desktop, Claude Code and Cursor call exchange APIs as tools. Build your own with the [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk).

- [harbourlark/hyperliquid-api-mcp](https://github.com/harbourlark/hyperliquid-api-mcp) ([Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.harbourlark%2Fhyperliquid-api-mcp/versions/latest), [npm](https://www.npmjs.com/package/hyperliquid-api-mcp)) - Read-only Hyperliquid market data, L2 books, funding, candles and public account state.
- [harbourlark/crypto-exchange-mcp-server](https://github.com/harbourlark/crypto-exchange-mcp-server) ([Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.harbourlark%2Fcrypto-exchange-mcp-server/versions/latest), [npm](https://www.npmjs.com/package/crypto-exchange-mcp-server)) - Read-only market data across 10 exchanges: quotes, L2 order books, candles, funding and open interest, plus a dry-run order preview behind a risk gate.
- [okx/agent-trade-kit](https://github.com/okx/agent-trade-kit) - OKX's MCP server and CLI for spot, swap, futures, options and grid bots.
- [bybit-exchange/trading-mcp](https://github.com/bybit-exchange/trading-mcp) - Bybit's MCP server for the V5 API.
- [nirholas/Binance-MCP](https://github.com/nirholas/Binance-MCP) - Community MCP server for the Binance API.
- [mektigboy/server-hyperliquid](https://github.com/mektigboy/server-hyperliquid) - Community MCP server for Hyperliquid.
- [kukapay/crypto-indicators-mcp](https://github.com/kukapay/crypto-indicators-mcp) - Technical analysis indicators and strategies for crypto, exposed over MCP.
- [narekgevorgyan/crypto-mcp-servers](https://github.com/narekgevorgyan/crypto-mcp-servers) - Directory of crypto MCP servers covering market data, exchanges, wallets and DeFi.

## Agent Skills and Toolkits

- [sieblyio/agent-skills](https://github.com/sieblyio/agent-skills) - Agent skills for working with the Siebly exchange SDKs.
- [anthropics/skills](https://github.com/anthropics/skills) - The Agent Skills format and public skills from Anthropic.
- [okx/agent-skills](https://github.com/okx/agent-skills) - OKX skills for trading, portfolios and market data.
- [Bitget-AI/agent_hub](https://github.com/Bitget-AI/agent_hub) - Bitget's toolkit connecting Claude, Cursor, Codex and ChatGPT to Bitget.
- [bybit-exchange/skills](https://github.com/bybit-exchange/skills) - Bybit skills for spot, derivatives and earn.
- [coinbase/agentkit](https://github.com/coinbase/agentkit) - Coinbase toolkit that gives agents wallets and onchain actions.
- [coinbase/agentic-wallet-skills](https://github.com/coinbase/agentic-wallet-skills) - Coinbase skills for agentic wallets.

## Agent Framework Tool Adapters

Tool sets that expose exchange market data to a specific agent framework, built on the Siebly SDKs.

- [harbourlark/crypto-anthropic-tools](https://github.com/harbourlark/crypto-anthropic-tools) - Tools for the Anthropic SDK.
- [harbourlark/crypto-openai-agent-tools](https://github.com/harbourlark/crypto-openai-agent-tools) - Tools for the OpenAI Agents SDK.
- [harbourlark/crypto-ai-sdk-tools](https://github.com/harbourlark/crypto-ai-sdk-tools) - Read-only tools for the Vercel AI SDK.
- [harbourlark/crypto-gemini-tools](https://github.com/harbourlark/crypto-gemini-tools) - Function calling tools for Google Gemini.
- [harbourlark/crypto-langchain-tools](https://github.com/harbourlark/crypto-langchain-tools) - LangChain.js tools.
- [harbourlark/crypto-mastra-tools](https://github.com/harbourlark/crypto-mastra-tools) - Mastra tools.
- [harbourlark/langgraph-crypto-agent](https://github.com/harbourlark/langgraph-crypto-agent) - LangGraph.js market intelligence workflow.
- [harbourlark/crypto-cloudflare-agent](https://github.com/harbourlark/crypto-cloudflare-agent) - Stateful Cloudflare Agents SDK market data agent.
- [harbourlark/crypto-copilotkit-agent](https://github.com/harbourlark/crypto-copilotkit-agent) - CopilotKit runtime and React generative UI starter.

Frameworks these adapters plug into: [vercel/ai](https://github.com/vercel/ai), [openai/openai-agents-js](https://github.com/openai/openai-agents-js), [langchain-ai/langgraphjs](https://github.com/langchain-ai/langgraphjs), [mastra-ai/mastra](https://github.com/mastra-ai/mastra).

## Multi-Agent and Trading Frameworks

- [harbourlark/crypto-trading-agents-ts](https://github.com/harbourlark/crypto-trading-agents-ts) - Multi-agent analysis of crypto perpetuals with price, order book, funding and risk analysts, a deterministic risk gate, and dry-run or testnet execution.
- [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) - Multi-agent LLM trading research framework whose analyst, researcher and trader roles inspired several crypto ports.
- [alsk1992/CloddsBot](https://github.com/alsk1992/CloddsBot) - TypeScript AI trading agent that runs across prediction markets and crypto exchanges.
- [elizaOS/eliza](https://github.com/elizaOS/eliza) - TypeScript agent framework with plugins for crypto and onchain actions.
- [gloom-sh/gloomberb](https://github.com/gloom-sh/gloomberb) - Finance terminal for the terminal, with a plugin system, headless `gloom fn` reports and an Ask Gloom assistant.

## Market Data and Terminals

- [harbourlark/perp-funding-radar](https://github.com/harbourlark/perp-funding-radar) - CLI and library comparing perpetual funding rates, annualised rates and cross-exchange spreads across 10 exchanges.
- [harbourlark/gloom-siebly-crypto](https://github.com/harbourlark/gloom-siebly-crypto) - Gloomberb plugin for crypto perpetual prices, order books and funding rates across 10 exchanges, with headless reports.
- [harbourlark/crypto-orderbook-depth](https://github.com/harbourlark/crypto-orderbook-depth) - L2 depth, spread and notional slippage across 10 exchanges.
- [harbourlark/crypto-spread-monitor](https://github.com/harbourlark/crypto-spread-monitor) - Top-of-book spreads and mid prices across exchanges.
- [harbourlark/crypto-candles-cli](https://github.com/harbourlark/crypto-candles-cli) - Historical OHLCV candles to CSV, JSON or NDJSON.
- [harbourlark/crypto-markets-cli](https://github.com/harbourlark/crypto-markets-cli) - Market specifications such as tick size, lot size and max leverage.
- [harbourlark/crypto-ws-stream](https://github.com/harbourlark/crypto-ws-stream) - WebSocket ticker and best bid/offer streams across 10 exchanges.
- [harbourlark/hyperliquid-ws-stream](https://github.com/harbourlark/hyperliquid-ws-stream) - Hyperliquid WebSocket order books, trades and funding contexts.
- [harbourlark/crypto-ink-tui](https://github.com/harbourlark/crypto-ink-tui) - React Ink terminal dashboard for prices, spreads and latency.
- [harbourlark/hyperliquid-cli](https://github.com/harbourlark/hyperliquid-cli) - Hyperliquid terminal CLI for market data, L2 books, funding, open interest and public account state.
- [harbourlark/hyperliquid-viem-kit](https://github.com/harbourlark/hyperliquid-viem-kit) - Hyperliquid + viem TypeScript kit for EIP-712 signing, market data and account state.
- [harbourlark/hyperliquid-historical-data](https://github.com/harbourlark/hyperliquid-historical-data) - Hyperliquid candle, funding and fill history downloads.

## Risk Controls and Testnets

When connecting any agent or webhook server to live exchange API keys, always enforce strict IP whitelists on the exchange and grant each key only the minimum permissions needed (read-only for market/account monitoring; trade-only without withdrawals for execution).

- [harbourlark/hyperliquid-paper-trading](https://github.com/harbourlark/hyperliquid-paper-trading) - Paper trading engine and testnet execution CLI for Hyperliquid perpetuals with L2 book fills.
- [harbourlark/tradingview-crypto-webhook](https://github.com/harbourlark/tradingview-crypto-webhook) - Self-hosted webhook server that routes TradingView alerts to 10 exchanges.
- [harbourlark/hyperliquid-fee-calculator](https://github.com/harbourlark/hyperliquid-fee-calculator) - Hyperliquid fee tiers, margin, funding costs and liquidation prices.
- [Binance testnet and demo trading guide](https://blog.siebly.io/binance-testnet-demo-trading-nodejs-typescript/) - Spot testnet and futures testnet setup in Node.js.
- [Bybit testnet and demo trading guide](https://blog.siebly.io/bybit-testnet-demo-trading-nodejs-typescript/) - Bybit testnet and demo trading with `bybit-api`.
- [OKX demo trading and V5 API guide](https://blog.siebly.io/okx-demo-trading-v5-api-nodejs-typescript/) - OKX simulated trading in Node.js.
- [Slipway-exchange/slipway-practice-kit](https://github.com/Slipway-exchange/slipway-practice-kit) - Node.js and Python client for the Slipway practice exchange, a test network with fake money and real order books for bots and AI agents.
- [Claude Code crypto trading bot guide](https://blog.siebly.io/claude-code-crypto-trading-bot-typescript-siebly/) - Testnet-first bot setup with a deterministic risk gate.

## Related Lists

- [RitOnchain/awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading) - Claude trading resources, mostly Python and equities.
- [wilsonfreitas/awesome-quant](https://github.com/wilsonfreitas/awesome-quant) - Quantitative finance libraries across languages.
- [paperswithbacktest/awesome-systematic-trading](https://github.com/paperswithbacktest/awesome-systematic-trading) - Systematic trading resources.

## Licence

[CC0 1.0](LICENSE)
