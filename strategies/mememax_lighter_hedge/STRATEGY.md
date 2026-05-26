# MemeMax Maker + Lighter Taker Delta-Neutral Volume Strategy

## 完整开发文档 v2.0

---

## 1. 项目概述

### 1.1 战略目标

| 优先级 | 目标 | 量化指标 |
|---|---|---|
| P0 | 在 MemeMax 上刷出真实 BTC/ETH 交易量 | 日均 $1M+ |
| P0 | 总 PnL ≈ 0（不亏损） | 日亏损 < $500 |
| P1 | 赚取 MemeMax POINT 积分/空投 | 最大化 |
| P2 | 赚取 Lighter Points 积分 | 顺带获取 |

### 1.2 交易标的（已确认）

| 交易所 | 标的 | 杠杆 | 计价 | 角色 |
|---|---|---|---|---|
| MemeMax | BTCUSDC 永续 | 100x | USDC | Maker（刷量主场）|
| MemeMax | ETHUSDC 永续 | 100x | USDC | Maker（刷量主场）|
| Lighter | BTC-USD 永续 | 50x | USDC | Taker（对冲，0 fee）|
| Lighter | ETH-USD 永续 | 50x | USDC | Taker（对冲，0 fee）|


### 1.3 费率结构

| 交易所 | Maker | Taker | 备注 |
|---|---|---|---|
| MemeMax | 0.005% | 0.15% | 仅使用 Maker |
| Lighter | 0% | 0% | Standard Account 免费 |

**单笔来回总成本 = MemeMax Maker × 2 = 0.01%**

### 1.4 核心原理（一句话）

> MemeMax 挂 Post-Only Limit 等自然成交 → fill 瞬间在 Lighter Market 反手 → Delta 归零 → 循环。

---

## 2. 经济学模型

### 2.1 单轮交易分解

```
开仓:
  MemeMax: Post-Only Limit Buy BTCUSDC @ $76,645.60 × 0.05 BTC
    费用 = $76,645.60 × 0.05 × 0.005% = $0.19
  Lighter: Market Sell BTC-USD @ $76,645.60 × 0.05 BTC
    费用 = $0

平仓:
  MemeMax: Post-Only Limit Sell BTCUSDC @ $76,646.00 × 0.05 BTC
    费用 = $0.19
  Lighter: Market Buy BTC-USD @ $76,646.00 × 0.05 BTC
    费用 = $0

单轮总计:
  MemeMax 刷量 = $76,645.80 × 0.05 × 2 = $7,664.58
  总手续费 = $0.38
  手续费率 = $0.38 / $7,664.58 = 0.005%（单边）/ 0.01%（来回）
  仓位损益 ≈ $0（同价开平）
```


### 2.2 隐性成本

| 项目 | BTC 估算 | ETH 估算 | 说明 |
|---|---|---|---|
| Lighter 滑点 | 0.5-1 bp | 1-2 bp | BTC 深度优于 ETH |
| 跨所价差 | 0-3 bp | 0-5 bp | mark price 差异 |
| Funding 净支出 | ±5 bp/8h | ±10 bp/8h | 两边部分对冲 |
| 资金转移 Gas | $5-20/次 | $5-20/次 | 仅期初/期末 |

### 2.3 日产量估算（保守）

```
参数:
  保证金: $20,000 (MemeMax $10k + Lighter $10k)
  杠杆: 20x
  单笔名义: $200,000
  成交率: 30%（maker 不一定每次被吃）
  日运行: 20 小时
  挂单刷新: 每 2 秒一轮

日刷量:
  = (20h × 3600s / 2s) × 30% × $200,000 × 2(开+平)
  = 36,000 × 30% × $400,000
  = $4,320,000,000 ← 理论上限，实际看盘口

保守估计（成交率 5%）:
  = 36,000 × 5% × $400,000
  = $720,000,000

极保守（成交率 1%）:
  = $144,000,000

日手续费:
  = $144M × 0.005% = $7,200
```

---

## 3. 系统架构

### 3.1 总体架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                     Strategy Engine (Python 3.11+, asyncio)       │
│                                                                   │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────────────────┐ │
│  │  Risk Engine │  │    Hedger    │  │   Quote Manager        │ │
│  │              │◄─┤              │◄─┤                        │ │
│  │ §6 全部逻辑  │  │ §4.3 对冲    │  │ §5 挂单决策            │ │
│  └──────┬───────┘  └──────┬───────┘  └────────┬───────────────┘ │
│         │                  │                   │                  │
│         ▼                  ▼                   ▼                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │                Event Bus (asyncio.Queue)                    │  │
│  └─────────┬──────────────────────────────────┬───────────────┘  │
│            │                                   │                  │
│  ┌─────────▼──────────┐             ┌─────────▼──────────┐      │
│  │  MemeMax Client     │             │  Lighter Client     │      │
│  │  (mememax_client.py)│             │  (lighter_client.py)│      │
│  │                     │             │                     │      │
│  │  REST: HMAC-SHA256  │             │  REST: L2 Signing   │      │
│  │  WS: orderbook+fill │             │  WS: orderbook+fill │      │
│  └─────────┬──────────┘             └─────────┬──────────┘      │
│            │                                   │                  │
│  ┌─────────▼──────────┐             ┌─────────▼──────────┐      │
│  │  State Manager      │             │  Monitor + Alert    │      │
│  │  (Redis + JSON)     │             │  (Telegram + Prom)  │      │
│  └─────────────────────┘             └─────────────────────┘      │
└─────────────────────────────────────────────────────────────────┘
```


### 3.2 目录结构

```
mememax_lighter_hedge/
├── STRATEGY.md                  # 本文档
├── config/
│   ├── config.yaml              # 主配置
│   ├── config.testnet.yaml      # 测试网配置
│   └── secrets.env              # API keys (gitignore)
├── src/
│   ├── __init__.py
│   ├── main.py                  # 入口，启动所有 tasks
│   ├── config.py                # 配置加载/校验
│   ├── models.py                # 数据模型 (dataclass)
│   ├── event_bus.py             # asyncio.Queue 事件分发
│   │
│   ├── clients/
│   │   ├── __init__.py
│   │   ├── mememax_client.py    # MemeMax REST + WS
│   │   ├── mememax_signer.py    # HMAC-SHA256 签名
│   │   └── lighter_client.py    # Lighter SDK 封装
│   │
│   ├── strategy/
│   │   ├── __init__.py
│   │   ├── quote_manager.py     # 挂单逻辑
│   │   ├── hedger.py            # 对冲引擎
│   │   └── funding_tracker.py   # Funding rate 监控
│   │
│   ├── risk/
│   │   ├── __init__.py
│   │   ├── risk_engine.py       # 总风险引擎
│   │   ├── delta_monitor.py     # Delta 偏移监控
│   │   ├── margin_monitor.py    # 保证金监控
│   │   ├── basis_monitor.py     # 跨所价差监控
│   │   └── circuit_breaker.py   # 熔断器
│   │
│   ├── state/
│   │   ├── __init__.py
│   │   ├── state_manager.py     # 状态持久化
│   │   └── reconciliation.py    # 重连/崩溃恢复
│   │
│   └── monitor/
│       ├── __init__.py
│       ├── telegram_bot.py      # Telegram 告警+命令
│       ├── prometheus.py        # 指标暴露
│       └── health_check.py      # HTTP /health
│
├── tests/
│   ├── test_mememax_client.py
│   ├── test_lighter_client.py
│   ├── test_hedger.py
│   ├── test_risk_engine.py
│   └── test_reconciliation.py
│
├── scripts/
│   ├── verify_connectivity.py   # Phase 0 连通性验证
│   ├── check_fees.py            # 确认费率
│   └── manual_hedge_test.py     # 手动对冲测试
│
├── Makefile
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── .env.example
```

---

## 4. 模块详细设计

### 4.1 数据模型 (`src/models.py`)

```python
from dataclasses import dataclass, field
from decimal import Decimal
from enum import Enum
from typing import Optional, Dict

class Exchange(Enum):
    MEMEMAX = "mememax"
    LIGHTER = "lighter"

class Side(Enum):
    BUY = "buy"
    SELL = "sell"

class OrderStatus(Enum):
    NEW = "new"
    SUBMITTED = "submitted"
    RESTING = "resting"
    PARTIALLY_FILLED = "partially_filled"
    FILLED = "filled"
    CANCELLING = "cancelling"
    CANCELLED = "cancelled"
    REJECTED = "rejected"
    TIMEOUT = "timeout"

class StrategyPhase(Enum):
    BOOTSTRAPPING = "bootstrapping"
    QUOTING = "quoting"
    HEDGING = "hedging"
    EMERGENCY = "emergency"
    PAUSED = "paused"
```


```python
@dataclass
class BookTop:
    symbol: str
    exchange: Exchange
    bid_px: Decimal
    bid_qty: Decimal
    ask_px: Decimal
    ask_qty: Decimal
    ts_ms: int

@dataclass
class Fill:
    fill_id: str
    exchange: Exchange
    symbol: str
    side: Side
    px: Decimal
    qty: Decimal
    fee: Decimal
    is_maker: bool
    ts_ms: int

@dataclass
class Position:
    symbol: str
    exchange: Exchange
    qty: Decimal          # 正=多, 负=空
    entry_px: Decimal
    unrealized_pnl: Decimal
    margin_used: Decimal

@dataclass
class Order:
    client_oid: str
    exchange_oid: Optional[str]
    exchange: Exchange
    symbol: str
    side: Side
    px: Decimal
    qty: Decimal
    filled_qty: Decimal
    status: OrderStatus
    is_post_only: bool
    created_ts: int
    last_update_ts: int

@dataclass
class HedgeTask:
    fill_id: str
    source_fill: Fill
    target_exchange: Exchange
    target_side: Side
    target_qty: Decimal
    attempts: int = 0
    max_attempts: int = 3
    status: str = "pending"  # pending/success/failed

@dataclass
class StrategyState:
    phase: StrategyPhase = StrategyPhase.BOOTSTRAPPING
    positions: Dict[str, Dict[str, Position]] = field(default_factory=dict)
    active_orders: Dict[str, Order] = field(default_factory=dict)
    pending_hedges: Dict[str, HedgeTask] = field(default_factory=dict)
    
    mm_equity: Decimal = Decimal("0")
    lighter_equity: Decimal = Decimal("0")
    
    total_volume_usd: Decimal = Decimal("0")
    total_fees_paid: Decimal = Decimal("0")
    daily_pnl: Decimal = Decimal("0")
    
    emergency_close_count: int = 0
    is_paused: bool = False
    pause_reason: str = ""
```

### 4.2 MemeMax Client (`src/clients/mememax_client.py`)

#### 4.2.1 认证

基于 [MemeMax Trading API](https://mememax.gitbook.io/mememax/api/trading)：

```python
import hashlib
import hmac
import time
import aiohttp

class MemeMaxSigner:
    def __init__(self, api_key: str, secret_key: str):
        self.api_key = api_key
        self.secret_key = secret_key.encode('utf-8')
    
    def sign(self, nonce: str) -> str:
        """HMAC-SHA256(secretKey, apiKey + nonce) → uppercase hex"""
        message = (self.api_key + nonce).encode('utf-8')
        signature = hmac.new(self.secret_key, message, hashlib.sha256)
        return signature.hexdigest().upper()
    
    def get_headers(self) -> dict:
        nonce = str(int(time.time() * 1000))
        return {
            "X-API-Key": self.api_key,
            "X-Nonce": nonce,
            "X-Signature": self.sign(nonce),
            "Content-Type": "application/json",
        }
```


#### 4.2.2 核心接口

```python
class MemeMaxClient:
    BASE_URL = "https://mememax.com/api/v1"
    
    async def get_orderbook(self, symbol: str) -> BookTop:
        """GET /depth?symbol=BTCUSDC"""
        
    async def place_post_only_limit(
        self, symbol: str, side: Side, px: Decimal, qty: Decimal,
        client_oid: str
    ) -> Order:
        """POST /orders — type=LIMIT, postOnly=true"""
        
    async def place_market(
        self, symbol: str, side: Side, qty: Decimal,
        reduce_only: bool = False
    ) -> Fill:
        """POST /orders — type=MARKET (仅紧急平仓用)"""
        
    async def cancel_order(self, order_id: str) -> bool:
        """DELETE /orders/{id}"""
        
    async def cancel_all(self, symbol: str) -> int:
        """取消某 symbol 所有挂单"""
        
    async def get_open_orders(self, symbol: str) -> list[Order]:
        """GET /orders?symbol=BTCUSDC&status=open"""
        
    async def get_positions(self) -> dict[str, Position]:
        """GET /positions"""
        
    async def get_account(self) -> dict:
        """GET /account — 余额/保证金率"""
        
    # --- WebSocket ---
    async def subscribe_orderbook(self, symbol: str, callback):
        """WS 订阅盘口更新"""
        
    async def subscribe_user_events(self, callback):
        """WS 订阅用户成交/订单更新"""
```

#### 4.2.3 限频控制

```python
class RateLimiter:
    """Token bucket 限频器"""
    def __init__(self, max_per_sec: int = 8):
        self.max_per_sec = max_per_sec
        self.tokens = max_per_sec
        self.last_refill = time.monotonic()
    
    async def acquire(self):
        while self.tokens <= 0:
            await asyncio.sleep(0.05)
            self._refill()
        self.tokens -= 1
    
    def _refill(self):
        now = time.monotonic()
        elapsed = now - self.last_refill
        self.tokens = min(self.max_per_sec, 
                         self.tokens + elapsed * self.max_per_sec)
        self.last_refill = now
```

### 4.3 Lighter Client (`src/clients/lighter_client.py`)

#### 4.3.1 SDK 接入

```python
# pip install lighter-sdk==1.0.8
from lighter_sdk import LighterClient, OrderSigner

class LighterWrapper:
    """
    基于 lighter-sdk 封装
    文档: https://apidocs.lighter.xyz/docs
    WS: wss://mainnet.zklighter.elliot.ai/stream
    """
    
    def __init__(self, private_key: str, account_index: int, 
                 api_key_index: int = 5):
        self.client = LighterClient(
            base_url="https://mainnet.zklighter.elliot.ai",
            private_key=private_key,
            account_index=account_index,
            api_key_index=api_key_index,
        )
        self.signer = OrderSigner(private_key)
    
    async def place_market(
        self, market_id: int, side: Side, qty: Decimal,
        reduce_only: bool = False
    ) -> Fill:
        """
        通过 sendTx 端点发 IOC 单 (等同 market)
        market_id: 0=ETH, 1=BTC (参考 Lighter contract specs)
        """
        order = {
            "marketId": market_id,
            "isAsk": side == Side.SELL,
            "baseAmount": int(qty * 10**8),  # 精度按 Lighter 规范
            "price": 0,  # IOC market
            "timeInForce": "IOC",
            "reduceOnly": reduce_only,
        }
        signed = self.signer.sign_order(order)
        resp = await self.client.send_tx(signed)
        return self._parse_fill(resp)
    
    async def get_position(self, market_id: int) -> Position:
        """GET /account — 解析仓位"""
        
    async def get_orderbook(self, market_id: int) -> BookTop:
        """GET /orderBooks/{market_id}"""
        
    # --- WebSocket ---
    async def subscribe_orderbook(self, market_id: int, callback):
        """WS 订阅 l2 orderbook"""
        
    async def subscribe_fills(self, callback):
        """WS 订阅成交回报"""
```


### 4.4 对冲引擎 (`src/strategy/hedger.py`)

```python
import asyncio
from decimal import Decimal

class Hedger:
    """
    核心对冲引擎
    职责: MemeMax fill → Lighter 反向 market 单
    """
    
    def __init__(self, lighter: LighterWrapper, mememax: MemeMaxClient,
                 risk: RiskEngine, state: StrategyState, config: Config):
        self.lighter = lighter
        self.mememax = mememax
        self.risk = risk
        self.state = state
        self.config = config
        self._hedged_fills: set = set()  # fill_id 去重
    
    async def on_mememax_fill(self, fill: Fill):
        """MemeMax 成交回调 — 核心入口"""
        
        # 1. 去重
        if fill.fill_id in self._hedged_fills:
            return
        self._hedged_fills.add(fill.fill_id)
        
        # 2. 计算对冲参数
        hedge_side = Side.SELL if fill.side == Side.BUY else Side.BUY
        hedge_qty = fill.qty
        market_id = self._get_lighter_market_id(fill.symbol)
        
        # 3. 价格合理性检查
        lighter_book = self.state.lighter_books.get(fill.symbol)
        if lighter_book:
            expected_px = (lighter_book.bid_px if hedge_side == Side.SELL 
                         else lighter_book.ask_px)
            basis_bp = abs(fill.px - expected_px) / expected_px * 10000
            
            if basis_bp > self.config.risk.emergency_basis_bp:
                await self._emergency_close_on_mememax(fill)
                return
        
        # 4. 执行对冲（带重试）
        task = HedgeTask(
            fill_id=fill.fill_id,
            source_fill=fill,
            target_exchange=Exchange.LIGHTER,
            target_side=hedge_side,
            target_qty=hedge_qty,
        )
        
        success = await self._execute_hedge(task)
        
        if not success:
            await self._handle_hedge_failure(task)
    
    async def _execute_hedge(self, task: HedgeTask) -> bool:
        """带重试的对冲执行"""
        for attempt in range(task.max_attempts):
            task.attempts = attempt + 1
            try:
                fill = await asyncio.wait_for(
                    self.lighter.place_market(
                        market_id=self._get_lighter_market_id(
                            task.source_fill.symbol),
                        side=task.target_side,
                        qty=task.target_qty,
                    ),
                    timeout=self.config.risk.hedge_timeout_sec,
                )
                
                if fill and fill.qty >= task.target_qty * Decimal("0.95"):
                    task.status = "success"
                    await self._record_round_trip(task.source_fill, fill)
                    return True
                    
            except asyncio.TimeoutError:
                logger.warning(f"Hedge timeout attempt {attempt+1}")
            except Exception as e:
                logger.error(f"Hedge error attempt {attempt+1}: {e}")
            
            # 指数退避
            await asyncio.sleep(0.2 * (2 ** attempt))
        
        task.status = "failed"
        return False
    
    async def _handle_hedge_failure(self, task: HedgeTask):
        """对冲失败 → 紧急反手平仓"""
        logger.critical(f"HEDGE FAILED after {task.max_attempts} attempts")
        
        # 在 MemeMax 上用 taker 反向平仓
        reverse_side = (Side.SELL if task.source_fill.side == Side.BUY 
                       else Side.BUY)
        
        try:
            await self.mememax.place_market(
                symbol=task.source_fill.symbol,
                side=reverse_side,
                qty=task.source_fill.qty,
                reduce_only=True,
            )
            logger.info("Emergency close on MemeMax SUCCESS")
        except Exception as e:
            logger.critical(f"Emergency close ALSO FAILED: {e}")
        
        # 更新风控计数
        self.state.emergency_close_count += 1
        
        # 检查是否超过日限
        if (self.state.emergency_close_count >= 
                self.config.risk.emergency_close_max_per_day):
            await self.risk.force_pause("too many emergency closes")
        else:
            await self.risk.force_pause("hedge failure")
        
        await self._alert_critical(
            f"⚠️ HEDGE FAILED\n"
            f"Symbol: {task.source_fill.symbol}\n"
            f"Side: {task.source_fill.side}\n"
            f"Qty: {task.source_fill.qty}\n"
            f"Attempts: {task.attempts}\n"
            f"Action: Emergency closed on MemeMax"
        )
    
    async def _emergency_close_on_mememax(self, fill: Fill):
        """价差过大时直接在 MemeMax 上反手平仓"""
        reverse_side = Side.SELL if fill.side == Side.BUY else Side.BUY
        await self.mememax.place_market(
            symbol=fill.symbol, side=reverse_side,
            qty=fill.qty, reduce_only=True
        )
        await self.risk.force_pause("basis too wide for hedge")
    
    def _get_lighter_market_id(self, mm_symbol: str) -> int:
        return {"BTCUSDC": 1, "ETHUSDC": 0}[mm_symbol]
```


### 4.5 挂单管理器 (`src/strategy/quote_manager.py`)

```python
class QuoteManager:
    """
    持续在 MemeMax 上维护 Post-Only 双边挂单
    """
    
    def __init__(self, mememax: MemeMaxClient, state: StrategyState,
                 risk: RiskEngine, config: Config):
        self.mm = mememax
        self.state = state
        self.risk = risk
        self.config = config
    
    async def run_quote_loop(self, symbol: str):
        """主循环: 每 QUOTE_REFRESH_MS 刷新一次挂单"""
        while True:
            if self.state.phase != StrategyPhase.QUOTING:
                await asyncio.sleep(0.5)
                continue
            
            try:
                await self._refresh_quotes(symbol)
            except Exception as e:
                logger.error(f"Quote loop error: {e}")
            
            await asyncio.sleep(
                self.config.strategy.quote_refresh_ms / 1000)
    
    async def _refresh_quotes(self, symbol: str):
        """核心挂单逻辑"""
        
        # 1. 获取当前盘口
        book = self.state.mm_books.get(symbol)
        if not book:
            return
        
        # 2. 风险检查
        if not self.risk.should_quote(symbol):
            await self._cancel_all_quotes(symbol)
            return
        
        # 3. 计算理想价位
        quotes = self._compute_ideal_quotes(symbol, book)
        
        # 4. 对比现有挂单，决定是否撤改
        await self._apply_quotes(symbol, quotes)
    
    def _compute_ideal_quotes(self, symbol: str, book: BookTop):
        """
        挂单策略:
        - bid: 挂在 best_bid（抢队列优先）
        - ask: 挂在 best_ask
        - 库存偏斜: 持仓越多某方向，该方向挂单量越小
        """
        cfg = self.config.get_symbol_config(symbol)
        position = self._get_net_position(symbol)
        
        # 基础价位 = best
        ideal_bid = book.bid_px
        ideal_ask = book.ask_px
        
        # Spread 过宽保护
        spread_bp = (book.ask_px - book.bid_px) / book.bid_px * 10000
        if spread_bp > cfg.max_spread_bp:
            return Quotes(bid=None, ask=None)
        
        # 库存偏斜
        bid_qty = cfg.order_qty
        ask_qty = cfg.order_qty
        
        if position > 0:  # 持多 → 减买增卖
            bid_qty *= max(Decimal("0"), 
                          1 - position / cfg.max_position)
            ask_qty *= min(Decimal("2"), 
                          1 + position / cfg.max_position)
        elif position < 0:  # 持空 → 增买减卖
            bid_qty *= min(Decimal("2"), 
                          1 + abs(position) / cfg.max_position)
            ask_qty *= max(Decimal("0"), 
                          1 - abs(position) / cfg.max_position)
        
        # 仓位上限硬切
        if position >= cfg.max_position:
            bid_qty = Decimal("0")
        if position <= -cfg.max_position:
            ask_qty = Decimal("0")
        
        return Quotes(
            bid_px=ideal_bid if bid_qty > 0 else None,
            bid_qty=bid_qty,
            ask_px=ideal_ask if ask_qty > 0 else None,
            ask_qty=ask_qty,
        )
    
    async def _apply_quotes(self, symbol: str, quotes: Quotes):
        """对比现有挂单，增/改/撤"""
        existing = self._get_active_orders(symbol)
        
        for side, px, qty in [
            (Side.BUY, quotes.bid_px, quotes.bid_qty),
            (Side.SELL, quotes.ask_px, quotes.ask_qty),
        ]:
            current = existing.get(side)
            
            if px is None or qty <= 0:
                # 应撤
                if current:
                    await self.mm.cancel_order(current.exchange_oid)
                continue
            
            if current:
                # 检查偏差
                deviation = abs(current.px - px) / px * 10000
                if deviation <= self.config.strategy.replace_tolerance_bp:
                    continue  # 偏差小，不重挂
                # 偏差大 → 撤旧挂新
                await self.mm.cancel_order(current.exchange_oid)
            
            # 挂新单
            client_oid = f"{symbol}_{side.value}_{int(time.time()*1000)}"
            await self.mm.place_post_only_limit(
                symbol=symbol, side=side, px=px,
                qty=qty, client_oid=client_oid
            )
```


---

## 5. 主循环与状态机

### 5.1 启动流程 (`src/main.py`)

```python
async def main():
    # 1. 加载配置
    config = load_config("config/config.yaml")
    
    # 2. 初始化客户端
    mememax = MemeMaxClient(config.exchanges.mememax)
    lighter = LighterWrapper(config.exchanges.lighter)
    
    # 3. 初始化子系统
    state = StateManager.load_or_create()
    risk = RiskEngine(state, config)
    hedger = Hedger(lighter, mememax, risk, state, config)
    quoter = QuoteManager(mememax, state, risk, config)
    monitor = MonitorService(state, config)
    
    # 4. 冷启动 reconciliation
    await reconcile(mememax, lighter, state)
    
    # 5. 启动并发 tasks
    tasks = [
        # 行情订阅
        mememax.subscribe_orderbook("BTCUSDC", state.on_mm_book),
        mememax.subscribe_orderbook("ETHUSDC", state.on_mm_book),
        lighter.subscribe_orderbook(1, state.on_lighter_book),  # BTC
        lighter.subscribe_orderbook(0, state.on_lighter_book),  # ETH
        
        # 用户事件
        mememax.subscribe_user_events(hedger.on_mememax_fill),
        
        # 挂单循环
        quoter.run_quote_loop("BTCUSDC"),
        quoter.run_quote_loop("ETHUSDC"),
        
        # 风险监控
        risk.run_monitor_loop(),
        
        # 状态持久化
        state.run_persist_loop(),
        
        # Telegram + HTTP health
        monitor.run(),
    ]
    
    # 6. 人工确认后才进入 QUOTING
    state.phase = StrategyPhase.PAUSED
    logger.info("System ready. Send /resume to start quoting.")
    
    await asyncio.gather(*tasks)
```

### 5.2 状态转换

```
BOOTSTRAPPING
    │ WS 全连通 + reconciliation 完成
    ▼
PAUSED
    │ 人工 /resume 命令
    ▼
QUOTING ◄────────────── hedge 成功
    │                         ▲
    │ MemeMax fill            │
    ▼                         │
HEDGING ─────────── ok ───────┘
    │
    │ 失败
    ▼
EMERGENCY
    │ cancel_all + 强制平仓
    ▼
PAUSED (等人工 review)
```

---

## 6. 风险处理（完整 10 项）

### 6.1 对冲失败 — CRITICAL

| 项目 | 值 |
|---|---|
| 触发条件 | Lighter market 单 3 次重试均失败 |
| 自动动作 | MemeMax taker 反向平仓 → PAUSED |
| 损失上限 | 单笔 ≈ 0.2%（MemeMax taker 0.15% + 滑点） |
| 日限制 | emergency_close > 5 次 → 永久停机 |
| 告警 | Telegram CRITICAL 立即推送 |

### 6.2 部分成交

| 项目 | 值 |
|---|---|
| 触发条件 | MemeMax 订单只成交了一部分 |
| 处理方式 | 按实际 fill qty 对冲，剩余部分继续等 |
| 去重 | fill_id 唯一标识，set 记录已处理 |
| 防重 | `hedged_qty = sum(hedged_fills) ≤ order_filled_qty` |

### 6.3 网络中断

| 项目 | 值 |
|---|---|
| WS 重连 | 退避 1→2→5→10→30s |
| 断连期 | 冻结新挂单，保留已有挂单 |
| 心跳 | 60s 无消息 → 强制重连 |
| 重连后 | 强一致性 reconciliation（§7.2） |
| REST 超时 | 全局 5s，失败重试 2 次 |

### 6.4 价格脱节 (Cross-basis)

| 项目 | 值 |
|---|---|
| 指标 | `abs(mm_mark - lighter_mark) / lighter_mark × 10000` |
| WARNING | > 20bp → 暂停挂新单 |
| EMERGENCY | > 50bp → cancel_all + 全平 |
| 恢复 | basis 回到 < 10bp 且人工 /resume |

### 6.5 Funding 暴露

| 项目 | 值 |
|---|---|
| MemeMax funding | 推测 8h 周期（00:00/08:00/16:00 UTC）|
| Lighter funding | 1h 周期（已确认） |
| 回避窗口 | 距结算前 60s 不挂新单 |
| 每日预算 | funding 净支出 > $200/日 → WARNING |
| 优化 | 若两侧 funding 持续同向，偏斜方向收 funding |


### 6.6 流动性枯竭

| 项目 | 值 |
|---|---|
| 触发 | Lighter best_bid/ask qty < 1.5× 对冲量 |
| 动作 | 该 symbol 暂停挂单，等流动性恢复 |
| 滑点保护 | 实际滑点 > 5bp → PAUSED |
| MemeMax spread | > 10bp → 暂停挂单 |

### 6.7 限频

| 项目 | 值 |
|---|---|
| MemeMax | 本地 token bucket 8 req/s（留 20% 余量）|
| Lighter | 本地 token bucket 20 req/s |
| 429 错误 | 退避 5s，连续 3 次 → PAUSED |
| 优化 | cancel_replace 单步 > cancel + place 两步 |
| 单 symbol | 每秒 ≤ 5 次挂单调整 |

### 6.8 强平风险

| 项目 | 值 |
|---|---|
| 杠杆上限 | 实际使用 ≤ 20x（虽然支持 100x）|
| WARNING | margin_ratio < 30% → 暂停挂新单 |
| EMERGENCY | margin_ratio < 20% → 全平 |
| 预防 | 双边资金 1:1，仓位对称 |
| 监控 | 每 5s 检查一次 margin |

### 6.9 进程崩溃恢复

| 项目 | 值 |
|---|---|
| 持久化频率 | Redis 每 1s / JSON 每 10s |
| 冷启动流程 | ① 取消所有挂单 ② 拉取真实仓位 ③ 检 delta ④ 进入 PAUSED |
| 守护进程 | systemd (RestartSec=5) |
| 首次恢复 | 必须人工 /resume |
| delta 修复 | 如有偏移 → Lighter market 单补齐 |

### 6.10 黑天鹅

| 项目 | 值 |
|---|---|
| 价格跳变 | `abs(new - old) / old > 5%` → PAUSED |
| 1min vol | realized vol > 2% → PAUSED |
| 日止损 | PnL < -$1000 → 永久停机 |
| 远程 kill | Telegram `/close-all` |
| 交易所宕机 | 对方所反向平仓 |

---

## 7. 状态恢复与一致性

### 7.1 正常运行时持久化

```python
class StateManager:
    async def run_persist_loop(self):
        while True:
            await self._save_to_redis()
            await asyncio.sleep(1)
    
    async def _save_to_redis(self):
        data = asdict(self.state)
        await self.redis.set("strategy_state", json.dumps(data, cls=DecimalEncoder))
    
    async def _save_to_json(self):
        """每 10s 备份到本地 JSON"""
        with open("state_backup.json", "w") as f:
            json.dump(asdict(self.state), f, cls=DecimalEncoder)
```

### 7.2 崩溃恢复 Reconciliation

```python
async def reconcile(mm: MemeMaxClient, lighter: LighterWrapper, 
                    state: StrategyState):
    """冷启动一致性修复"""
    
    # Step 1: 取消所有挂单
    for symbol in ["BTCUSDC", "ETHUSDC"]:
        await mm.cancel_all(symbol)
    logger.info("All MemeMax orders cancelled")
    
    # Step 2: 获取真实仓位
    mm_positions = await mm.get_positions()
    lighter_positions = {}
    for market_id, symbol in [(1, "BTCUSDC"), (0, "ETHUSDC")]:
        lighter_positions[symbol] = await lighter.get_position(market_id)
    
    # Step 3: 检查 delta
    for symbol in ["BTCUSDC", "ETHUSDC"]:
        mm_qty = mm_positions.get(symbol, Position()).qty
        lt_qty = lighter_positions.get(symbol, Position()).qty
        delta = mm_qty + lt_qty  # 应为 0（一多一空）
        
        if abs(delta) > Decimal("0.001"):  # BTC 容忍 0.001
            logger.warning(f"Delta mismatch {symbol}: {delta}")
            # 在 Lighter 上补齐
            if delta > 0:  # MemeMax 多 > Lighter 空
                await lighter.place_market(
                    market_id=_market_id(symbol),
                    side=Side.SELL, qty=abs(delta))
            else:
                await lighter.place_market(
                    market_id=_market_id(symbol),
                    side=Side.BUY, qty=abs(delta))
    
    # Step 4: 刷新 state
    state.positions = {
        "mememax": mm_positions,
        "lighter": lighter_positions
    }
    state.phase = StrategyPhase.PAUSED
    logger.info("Reconciliation complete. Awaiting /resume.")
```


---

## 8. 配置文件

```yaml
# config/config.yaml

global:
  log_level: INFO
  state_persist_path: ./state_backup.json
  redis_url: redis://localhost:6379/0

exchanges:
  mememax:
    rest_base_url: https://mememax.com/api/v1
    ws_public_url: wss://stream.mememax.com/public   # 待确认
    ws_private_url: wss://stream.mememax.com/private  # 待确认
    rate_limit_per_sec: 8

  lighter:
    rest_base_url: https://mainnet.zklighter.elliot.ai
    ws_url: wss://mainnet.zklighter.elliot.ai/stream
    account_type: standard   # 免费
    rate_limit_per_sec: 20

symbols:
  - mm_symbol: BTCUSDC
    lighter_market_id: 1
    tick_size: "0.10"
    step_size: "0.001"
    leverage: 20
    max_position: "0.5"       # 0.5 BTC ≈ $38k
    order_qty: "0.05"         # 0.05 BTC ≈ $3.8k per fill
    max_spread_bp: 10

  - mm_symbol: ETHUSDC
    lighter_market_id: 0
    tick_size: "0.01"
    step_size: "0.01"
    leverage: 20
    max_position: "5.0"       # 5 ETH ≈ $10.5k
    order_qty: "0.5"          # 0.5 ETH ≈ $1k per fill
    max_spread_bp: 15

strategy:
  quote_refresh_ms: 500
  replace_tolerance_bp: 1
  skew_factor: "0.3"

risk:
  # Delta
  max_delta_tolerance_btc: "0.005"
  max_delta_tolerance_eth: "0.05"

  # Cross-basis
  warning_basis_bp: 20
  emergency_basis_bp: 50

  # Hedge
  hedge_timeout_sec: 2.0
  hedge_max_retries: 3
  max_slippage_bp: 5

  # Margin
  margin_warning_ratio: 0.30
  margin_emergency_ratio: 0.20

  # Funding
  funding_avoid_sec: 60
  funding_daily_budget_usd: 200

  # Circuit breaker
  daily_stop_loss_usd: 1000
  emergency_close_max_per_day: 5
  price_jump_threshold: 0.05    # 5%
  vol_1min_threshold: 0.02      # 2%

  # Network
  ws_heartbeat_timeout_sec: 60
  rest_timeout_sec: 5
  rest_max_retries: 2

monitoring:
  telegram_bot_token: ${TG_BOT_TOKEN}
  telegram_chat_id: ${TG_CHAT_ID}
  health_check_port: 8080
  prometheus_port: 9090
```

---

## 9. 监控体系

### 9.1 Prometheus 指标

```python
# src/monitor/prometheus.py
from prometheus_client import Gauge, Counter, Histogram

# 仓位
delta_usd = Gauge('delta_usd', 'Net delta exposure', ['symbol'])
mm_position = Gauge('mm_position', 'MemeMax position', ['symbol'])
lighter_position = Gauge('lighter_position', 'Lighter position', ['symbol'])

# 资金
mm_equity = Gauge('mm_equity_usd', 'MemeMax equity')
lighter_equity = Gauge('lighter_equity_usd', 'Lighter equity')
mm_margin_ratio = Gauge('mm_margin_ratio', 'MemeMax margin ratio')

# 性能
hedge_latency = Histogram('hedge_latency_ms', 'Hedge execution latency',
                          buckets=[50, 100, 200, 500, 1000, 2000, 5000])
quote_refresh_latency = Histogram('quote_refresh_ms', 'Quote refresh latency')

# 量
volume_total = Counter('volume_total_usd', 'Total volume on MemeMax')
fees_total = Counter('fees_total_usd', 'Total fees paid')
fills_count = Counter('fills_count', 'Number of fills', ['symbol', 'side'])

# 风险事件
hedge_failures = Counter('hedge_failures_total', 'Hedge failure count')
emergency_closes = Counter('emergency_closes_total', 'Emergency close count')
basis_warnings = Counter('basis_warnings_total', 'Basis warning count')
ws_disconnects = Counter('ws_disconnects_total', 'WS disconnect count',
                         ['exchange'])

# 状态
strategy_phase = Gauge('strategy_phase', 'Current phase (enum ordinal)')
daily_pnl = Gauge('daily_pnl_usd', 'Current day PnL')
```

### 9.2 Telegram Bot 命令

| 命令 | 作用 |
|---|---|
| `/status` | 仓位 / 余额 / delta / phase |
| `/pnl` | 当日 PnL + 累计 |
| `/volume` | 当日/累计刷量 |
| `/orders` | 当前挂单列表 |
| `/pause [reason]` | 暂停挂新单 |
| `/resume` | 恢复 QUOTING |
| `/close-all` | 紧急全平 |
| `/set leverage N` | 动态调杠杆 |
| `/set qty SYMBOL N` | 动态调单笔量 |

### 9.3 告警规则

| 级别 | 条件 | 动作 |
|---|---|---|
| INFO | 正常 fill / 正常挂撤 | 仅 log |
| WARNING | basis>20bp / margin<30% / funding 超预算 | Telegram |
| CRITICAL | hedge 失败 / emergency close / margin<20% | Telegram + 暂停 |
| EMERGENCY | 日止损 / 黑天鹅 / 连续失败 | 全平 + SMS + 停机 |


---

## 10. 测试方案

### 10.1 单元测试

| 模块 | 测试点 |
|---|---|
| `mememax_signer` | HMAC 签名正确性，nonce 递增 |
| `lighter_client` | L2 签名、sendTx 格式 |
| `hedger` | fill→hedge 映射、重试逻辑、emergency close |
| `quote_manager` | 偏斜计算、仓位上限、spread 过滤 |
| `risk_engine` | 各阈值触发 + 正确进入 PAUSED |
| `reconciliation` | delta 偏移修复 |
| `rate_limiter` | 令牌桶节流 |

### 10.2 集成测试

```bash
# 1. 连通性验证（Phase 0 脚本）
python scripts/verify_connectivity.py
  → 测试 MemeMax REST + Lighter REST 是否通
  → 检查 symbol 列表、tick size、费率

# 2. 手动对冲测试
python scripts/manual_hedge_test.py
  → MemeMax 手动挂 1 单 → 成交 → 在 Lighter 手动对冲
  → 验证全流程延迟 + 费率

# 3. 全自动灰度
make run-testnet  # 如有 testnet
make run-prod-small  # $500 × 5x × $100/单
```

### 10.3 压力测试

- 模拟 WS 断连（随机 kill ws）→ 观察重连 + reconciliation
- 模拟 Lighter 超时（注入延迟 3s）→ 观察 emergency close
- 模拟 flash crash（手动打价格 5%）→ 观察 circuit breaker

---

## 11. 部署

### 11.1 环境要求

```
Python >= 3.11
Redis >= 7.0
网络: 低延迟 VPS（推荐东京/首尔/新加坡，靠近两个交易所）
内存: 512MB+
磁盘: 1GB+（日志）
```

### 11.2 Docker

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY src/ ./src/
COPY config/ ./config/
CMD ["python", "-m", "src.main"]
```

### 11.3 docker-compose

```yaml
version: '3.8'
services:
  strategy:
    build: .
    env_file: config/secrets.env
    restart: unless-stopped
    ports:
      - "8080:8080"   # health check
      - "9090:9090"   # prometheus
    depends_on:
      - redis
    
  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data

volumes:
  redis_data:
```

### 11.4 Makefile

```makefile
.PHONY: run stop emergency-stop test lint

run:
	docker-compose up -d

stop:
	# 先发 /pause，等挂单撤完再停
	curl -X POST http://localhost:8080/pause
	sleep 10
	docker-compose down

emergency-stop:
	curl -X POST http://localhost:8080/close-all
	sleep 5
	docker-compose down

test:
	pytest tests/ -v

lint:
	ruff check src/
	mypy src/
```

---

## 12. 实施时间线

| 阶段 | 天数 | 里程碑 | 交付 |
|---|---|---|---|
| Phase 0 | 1-2 | API 验证 | verify_connectivity.py 跑通 |
| Phase 1 | 3-5 | 双边 Client | 单元测试 100% pass |
| Phase 2 | 3-5 | 对冲引擎 | manual_hedge_test.py 成功 |
| Phase 3 | 3-5 | 风险引擎 | 全告警链路验证 |
| Phase 4 | 5-10 | 灰度 ($500) | 24h 无 CRITICAL 告警 |
| Phase 5 | 持续 | 全量 | 日 $1M+ 量，PnL ≈ 0 |

**总计 15-27 天到灰度完成。**

---

## 13. 运营手册

### 13.1 每日巡检

```
□ 检查 Grafana dashboard: delta / margin / PnL
□ 检查 Telegram 告警频道: 无 CRITICAL
□ 核对 MemeMax 账户交易历史 vs 本地 volume 统计
□ 核对 funding 收支
□ 检查 Lighter 账户类型仍为 Standard (0 fee)
```

### 13.2 异常处理 SOP

| 异常 | Step 1 | Step 2 | Step 3 |
|---|---|---|---|
| 收到 CRITICAL | 查 Telegram 消息详情 | 登录 Grafana 确认 | 决定 /resume 或保持 PAUSED |
| delta 偏移 | `/status` 确认数字 | 如 < $500 → `/resume` 让系统自动修 | 如 > $500 → 手动在 Lighter 补单 |
| margin 低 | 检查仓位规模 | 减小 order_qty 或追加保证金 | 如 < 20% 系统已自动全平 |
| Lighter 改费 | 立即 `/pause` | 检查新费率 | 重算经济模型后决定 |
| MemeMax 宕机 | 系统自动 WS 重连 | 如 > 5min 无恢复 → 在 Lighter 手动平仓 | 等 MemeMax 恢复后 reconcile |

### 13.3 参数调优指引

| 场景 | 调整 |
|---|---|
| 成交率太低 | ↓ spread（bid 更贴 best）或 ↑ order_qty |
| 手续费太高 | ↓ order_qty 或 ↑ 挂单间隔 |
| Delta 频繁偏移 | ↑ max_delta_tolerance 或 ↓ order_qty |
| Funding 净支出大 | 偏斜方向让仓位更常在收 funding 侧 |
| 滑点大 | ↓ order_qty 或换更活跃时段运行 |

---

## 14. 关键参考

| 资源 | URL |
|---|---|
| MemeMax API 文档 | https://mememax.gitbook.io/mememax/api/ |
| MemeMax 费率 | https://mememax.gitbook.io/mememax/basics |
| Lighter API 文档 | https://apidocs.lighter.xyz/docs |
| Lighter 费率 | https://docs.lighter.xyz/perpetual-futures/fees |
| Lighter Contract Specs | https://docs.lighter.xyz/perpetual-futures/contract-specifications |
| Lighter Python SDK | https://pypi.org/project/lighter-sdk/ |
| Lighter WS | wss://mainnet.zklighter.elliot.ai/stream |
| Lighter GitHub | https://github.com/elliottech/lighter-python |

---

## 附录：风险矩阵总表

| # | 风险 | 概率 | 影响 | 检测 | 自动响应 | 人工响应 |
|---|---|---|---|---|---|---|
| 1 | 对冲失败 | 中 | 高 | fill 后 2s 内无 hedge 确认 | emergency close + PAUSED | 排查原因后 /resume |
| 2 | 部分成交 | 高 | 低 | fill 事件 qty < order qty | 按实际量对冲 | 无需 |
| 3 | 网络中断 | 中 | 中 | WS 心跳超时 | 重连 + 冻结挂单 | 检查 VPS 网络 |
| 4 | 价格脱节 | 低 | 高 | basis > 20bp | 暂停/全平 | 等回归后 /resume |
| 5 | Funding 暴露 | 中 | 低 | funding tracker | 避开结算窗口 | 检查日累计 |
| 6 | 流动性枯竭 | 低 | 中 | book qty < threshold | 暂停挂单 | 等恢复 |
| 7 | 限频 | 中 | 低 | 429 response | 退避 5s | 降频率 |
| 8 | 强平 | 极低 | 极高 | margin ratio | 暂停/全平 | 追加保证金 |
| 9 | 进程崩溃 | 低 | 中 | systemd restart | reconcile + PAUSED | /resume |
| 10 | 黑天鹅 | 极低 | 极高 | 价格跳变/vol spike | 全平 + 停机 | 全面评估 |
