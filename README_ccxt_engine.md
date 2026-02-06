# 🚀 Crypto Trading Decision Engine - CCXT

## 📋 Visão Geral

Algoritmo de tomada de decisão multi-timeframe para trading em exchanges de cripto com alto volume usando CCXT.

**Baseado no backbot** com 9 fatores técnicos de decisão.

---

## 🌟 Características

### ✅ Exchanges Suportadas

| Exchange | Status | Tipo | Observações |
|----------|--------|-------|-------------|
| Binance | ✅ Spot/Futures | Maior volume global |
| MEXC | ✅ Futures | Ótimas fees |
| Bybit | ✅ Linear Futures | Boa liquidez |
| OKX | ✅ Spot/Futures | Exchange crescente |
| KuCoin | ✅ Spot | Diversos pares |

### 📊 Indicadores Calculados

**Por cada timeframe (1m, 5m, 15m):**

| Indicador | Parâmetros | Uso |
|-----------|--------------|-----|
| EMA (9, 21) | Períodos fixos | Tendência |
| RSI | Período 14 | Momentum |
| MACD | Fast 12, Slow 26, Signal 9 | Cruzamentos |
| Bollinger Bands | Período 20, StdDev 2 | Volatilidade |
| VWAP | Cálculo clássico | Ponto de referência |
| Volume Ratio | Volume / SMA(20) | Confirmação |
| Price Slope | Regressão linear | Inclinação |

---

## 🎯 Algoritmo de Decisão (9 Fatores)

### Fatores que Pontuam para LONG:

| # | Fator | Condição | Timeframe |
|---|--------|------------|------------|
| 1 | EMA Tendência | EMA9 > EMA21 | 15m |
| 2 | EMA Curto Prazo | EMA9 > EMA21 | 5m |
| 3 | RSI Momentum | RSI > 55 | 5m |
| 4 | MACD Cruzamento | MACD > Signal | 5m |
| 5 | Bollinger Posição | Preço > BB Middle | 1m |
| 6 | VWAP | Preço > VWAP | 1m |
| 7 | Volume | Volume Trend = Increasing | 1m |
| 8 | Price Slope | Slope > 0 | 1m |
| 9 | STACK Confluência | RSI>55 E MACD>Signal E EMA9>EMA21 | 5m |

### Fatores que Pontuam para SHORT:

| # | Fator | Condição | Timeframe |
|---|--------|------------|------------|
| 1 | EMA Tendência | EMA9 < EMA21 | 15m |
| 2 | EMA Curto Prazo | EMA9 < EMA21 | 5m |
| 3 | RSI Momentum | RSI < 45 | 5m |
| 4 | MACD Cruzamento | MACD < Signal | 5m |
| 5 | Bollinger Posição | Preço < BB Middle | 1m |
| 6 | VWAP | Preço < VWAP | 1m |
| 7 | Volume | Volume Trend = Increasing | 1m |
| 8 | Price Slope | Slope < 0 | 1m |
| 9 | STACK Confluência | RSI<45 E MACD<Signal E EMA9<EMA21 | 5m |

---

## 📦 Instalação

### 1. Instalar CCXT

```bash
pip install ccxt pandas numpy
```

### 2. Clonar o repositório (opcional)

```bash
git clone https://github.com/santidevbot/nado-trading-bot.git
cd nado-trading-bot
```

### 3. Configurar variáveis de ambiente

```python
import os

# Configurações de decisão
config = {
    'CERTAINTY': os.getenv('CERTAINTY', 70),
    'VOLUME_ORDER': os.getenv('VOLUME_ORDER', 100),
    'MAX_PERCENT_LOSS': os.getenv('MAX_PERCENT_LOSS', '1%'),
    'MAX_PERCENT_PROFIT': os.getenv('MAX_PERCENT_PROFIT', '2%'),
    'UNIQUE_TREND': os.getenv('UNIQUE_TREND', ''),
    'MAX_OPPORTUNITIES': os.getenv('MAX_OPPORTUNITIES', 10),
    
    # Exchanges (alta liquidez)
    'EXCHANGES': ['binance', 'mexc'],
    
    # Símbolos (pares com volume)
    'SYMBOLS': [
        'BTC/USDT',
        'ETH/USDT',
        'SOL/USDT',
        'XRP/USDT',
        'DOGE/USDT'
    ]
}
```

---

## 🚀 Uso Básico

### Exemplo 1: Avaliar Todas as Oportunidades

```python
from ccxt_decision_engine import CryptoDecisionEngine

# Configuração
config = {
    'CERTAINTY': 70,
    'VOLUME_ORDER': 100,
    'MAX_PERCENT_LOSS': '1%',
    'MAX_PERCENT_PROFIT': '2%',
    'UNIQUE_TREND': '',
    'EXCHANGES': ['binance', 'mexc'],
    'SYMBOLS': ['BTC/USDT', 'ETH/USDT', 'SOL/USDT']
}

# Criar engine
engine = CryptoDecisionEngine(config)

# Avaliar oportunidades
opportunities = engine.evaluate_all_pairs()

# Exibir
for opp in opportunities:
    print(f"{opp.symbol} {opp.side.upper()} @ ${opp.entry_price}")
    print(f"  Certainty: {opp.certainty}% | R:R: {opp.rr_ratio:.2f}x")
```

### Exemplo 2: Avaliar Par Específico

```python
from ccxt_decision_engine import CryptoDecisionEngine

engine = CryptoDecisionEngine(config)

# Avaliar BTC/USDT na Binance
result = engine.evaluate_trade_opportunity(
    exchange_id='binance',
    symbol='BTC/USDT',
    mark_price=98250.00,
    maker_fee=0.0001,  # 0.01%
    taker_fee=0.0001    # 0.01%
)

if result:
    print(f"✅ {result.symbol} {result.side.upper()} @ ${result.entry_price}")
    print(f"   Stop: ${result.stop_loss} | TP: ${result.take_profit}")
    print(f"   Certainty: {result.certainty}%")
```

---

## 📝 Exemplo de Output

```
🚀 Inicializando Crypto Decision Engine...
📊 Avaliando oportunidades de trading...

================================================================================
EXCHANGE      SYMBOL       SIDE     ENTRY        CERTAINTY   R:R     
================================================================================
BINANCE       BTC/USDT    LONG      $98245.2345  78%        2.04x
              Stop: $97247.2588 | TP: $99254.6735 | Risk: $998.02
              
MEXC          ETH/USDT    SHORT     $3450.1234   72%        1.85x
              Stop: $3485.1244 | TP: $3416.1255 | Risk: $34.99
              
BINANCE       SOL/USDT    LONG      $178.4567     85%        2.15x
              Stop: $176.6721 | TP: $180.2512 | Risk: $17.86

================================================================================
Total: 3 oportunidades encontradas

🎯 TOP 3 OPORTUNIDADES:
================================================================================

#1 BINANCE - BTC/USDT (LONG)
   💰 Entry: $98245.234500
   🎯 Take Profit: $99254.673500 (+$1009.44)
   🛡️ Stop Loss: $97247.258800 (-$997.98)
   📊 Certainty: 78%
   ⚖️  Risk/Reward: 2.04x
   📏  Size: 0.001017
   📈 Indicadores:
      RSI 1m: 62.3
      RSI 5m: 58.7
      RSI 15m: 55.2
      MACD 5m: 145.23
      EMA Diff 5m: 0.87%
```

---

## ⚙️ Configurações

### Variáveis de Ambiente (.env)

```bash
# Configurações de Decisão
CERTAINTY=70                    # 0-100 - Certeza mínima
VOLUME_ORDER=100                  # Volume USD por ordem
MAX_PERCENT_LOSS=1%              # % máximo de perda
MAX_PERCENT_PROFIT=2%            # % alvo de lucro
UNIQUE_TREND=                  # '', 'LONG', ou 'SHORT'
MAX_OPPORTUNITIES=10            # Máximo de oportunidades

# Exchanges
EXCHANGES=binance,mexc           # Exchanges separadas por vírgula

# Símbolos
SYMBOLS=BTC/USDT,ETH/USDT,SOL/USDT,XRP/USDT,DOGE/USDT

# API Keys (se precisar)
BINANCE_API_KEY=xxx
BINANCE_API_SECRET=xxx
MEXC_API_KEY=xxx
MEXC_API_SECRET=xxx
```

---

## 🔄 Fluxo de Decisão

```
┌─────────────────────────────────────┐
│  1. Inicializar Exchanges        │
│     - Binance, MEXC, etc.      │
└─────────────┬───────────────────┘
              │
              ▼
┌─────────────────────────────────────┐
│  2. Coletar Dados OHLCV      │
│     - 1m, 5m, 15m           │
│     - Via CCXT API             │
└─────────────┬───────────────────┘
              │
              ▼
┌─────────────────────────────────────┐
│  3. Calcular Indicadores       │
│     - EMA, RSI, MACD, BB     │
│     - VWAP, Volume, Slope      │
└─────────────┬───────────────────┘
              │
              ▼
┌─────────────────────────────────────┐
│  4. Avaliar Oportunidades      │
│     - Score LONG vs SHORT       │
│     - 9 fatores técnicos        │
│     - Filtrar por CERTAINTY    │
└─────────────┬───────────────────┘
              │
              ▼
┌─────────────────────────────────────┐
│  5. Calcular Setup            │
│     - Entry (0.1% slippage)   │
│     - Stop Loss (+fees)         │
│     - Take Profit (+fees)       │
│     - Risk/Reward Ratio          │
└─────────────┬───────────────────┘
              │
              ▼
┌─────────────────────────────────────┐
│  6. Retornar Top N           │
│     - Ordenado por certeza     │
│     - Limitado por MAX_OPPORT  │
└─────────────────────────────────────┘
```

---

## 📚 Referências

- **CCXT Documentação:** https://docs.ccxt.com
- **CCXT Exchanges:** https://docs.ccxt.com/#exchanges
- **Backbot:** https://github.com/santidev95/backbot
- **Technical Analysis:** https://github.com/bukosabino/ta

---

## ⚠️ Avisos Importantes

1. **Rate Limits:** Cada exchange tem limites diferentes
2. **API Keys:** Use chaves de teste primeiro
3. **Fees:** Verificar fees de cada exchange
4. **Volume de Trading:** Comece com valores pequenos
5. **SLIPPAGE:** Em períodos de alta volatilidade, pode ser maior
6. **Backtesting:** Teste estratégias com dados históricos antes de usar capital real

---

## 📝 Licença

MIT License - Use, modifique e distribua livremente.

---

**Criado por:** Santi (santidev95)
**Baseado em:** Backbot Algorithm
**Data:** 2026-02-06
