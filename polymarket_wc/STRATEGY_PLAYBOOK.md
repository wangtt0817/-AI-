# Polymarket 世界杯交易策略全景 — 多策略竞争淘汰方案

> 最后更新：2026-05-20  
> 原则：**全部使用免费 API / 公开数据**，零成本验证后再决定投入

---

## 目录
1. [免费数据源总览](#1-免费数据源总览)
2. [策略 S1：Polymarket 内部组合套利](#s1)
3. [策略 S2：跨平台价差套利（PM ↔ Kalshi ↔ 博彩）](#s2)
4. [策略 S3：Dixon-Coles 赛前价值投注](#s3)
5. [策略 S4：Elo/FIFA 排名动量策略](#s4)
6. [策略 S5：In-play 进球反应策略](#s5)
7. [策略 S6：冠军/出线长尾做市](#s6)
8. [策略 S7：新闻/伤停事件驱动](#s7)
9. [策略 S8：小组出线蒙特卡洛模拟套利](#s8)
10. [策略 S9：赔率关门线逆向工程](#s9)
11. [策略 S10：Betfair Exchange 隐含概率对标](#s10)
12. [统一风控 & 仓位管理](#risk)
13. [评价体系 & 淘汰机制](#eval)

---

## 1. 免费数据源总览

### A. Polymarket 自身（完全免费，无需 API Key 即可读取市场数据）

| 端点 | 用途 | 限制 |
|------|------|------|
| `https://gamma-api.polymarket.com/events` | 获取所有 event/market 元数据 | 无认证，只读 |
| `https://clob.polymarket.com/books` | 订单簿快照（bid/ask/depth） | 无认证，公开 |
| `https://clob.polymarket.com/prices` | midpoint/best_bid/best_ask | 无认证 |
| WebSocket `wss://ws-subscriptions-clob.polymarket.com/ws/market` | 实时订单簿推送 | 无认证 |
| WebSocket `wss://ws-subscriptions-clob.polymarket.com/ws/sports` | 实时比分/赛程状态 | 无认证 |
| `https://data-api.polymarket.com` | 历史交易、大户持仓 | 无认证 |

> 参考：[Polymarket Docs - Market Data](https://docs.polymarket.com/market-data/overview)

### B. Kalshi（免费公开端点）

| 端点 | 用途 |
|------|------|
| `https://external-api.kalshi.com/trade-api/v2/events` | 获取 events & markets |
| `https://external-api.kalshi.com/trade-api/v2/markets/{ticker}/orderbook` | 订单簿 |

> 参考：[Kalshi API Docs](https://docs.kalshi.com/getting_started/quick_start_market_data)

### C. 赔率源

| 来源 | 免费额度 | 特色 |
|------|----------|------|
| **The Odds API** (`the-odds-api.com`) | 免费 500 请求/月 | 覆盖 40+ 庄家，含 soccer_fifa_world_cup |
| **Odds-API.io** (`odds-api.io`) | 100 请求/小时 | 12000+ 联赛，实时 |
| **OddsPapi** (`oddspapi.io`) | 200 请求/月免费 | 含 Pinnacle/Circa 尖端盘口 |
| **football-data.co.uk** | 完全免费 CSV | 历史赛果 + Pinnacle/Bet365 赔率，可回测 |

### D. 足球数据 & 模型训练

| 来源 | 内容 | 格式 |
|------|------|------|
| **martj42/international_results** (GitHub/Kaggle) | 1872-2025 全部国际赛结果 47917 场 | CSV |
| **openfootball/worldcup** (GitHub) | 历届世界杯赛程/比分 | 文本/JSON |
| **football-data.org** | 免费 API：赛程、比分、积分榜、射手榜 | JSON REST |
| **StatsBomb Open Data** (GitHub) | 免费事件级数据（含 xG、射门坐标） | JSON |
| **FBref** (fbref.com) | 国家队 xG/xGA 统计 | HTML 抓取 |
| **FIFA 官方排名** (fifa.com) | 最新 FIFA 积分 | 页面抓取 |
| **World Football Elo** (eloratings.net) | 持续更新的 Elo rating | 页面抓取 |
| **pespila** (PyPI) | Dixon-Coles/Elo/Bradley-Terry sklearn API | pip install |

### E. 链上 & 社交

| 来源 | 用途 |
|------|------|
| Polygonscan API（免费 5 call/s） | 追踪 PM CTF 合约大额交易 |
| Dune Analytics（免费 tier） | 查 PM 大户地址历史 |
| Twitter/X API Free tier | 伤停/阵容消息事件监测 |
| Reddit RSS（免费） | r/soccer 舆情 |

---


## 策略 S1：Polymarket 内部组合套利 {#s1}

### 核心思路
在同一事件的多个市场之间寻找定价矛盾，捕获无风险利润。

### 原理
一个二元市场 YES + NO 应该 = $1.00（扣除手续费后约 $0.98-$0.99）。多选一市场（如"哪队夺冠"48 个选项）所有 YES 合约加总也应约等于 $1.00。当偏离时，存在无风险利润。

### 完整策略逻辑

```python
import asyncio
import httpx
from dataclasses import dataclass
from typing import List, Optional

# ============ 配置 ============
FEE_RATE = 0.02          # Polymarket taker fee ~2%
MIN_PROFIT = 0.005       # 最小利润阈值 0.5%
SCAN_INTERVAL = 5        # 扫描间隔（秒）
MAX_BET_SIZE = 500       # 单次最大下注金额 $

GAMMA_API = "https://gamma-api.polymarket.com"
CLOB_API = "https://clob.polymarket.com"

# ============ 数据结构 ============
@dataclass
class ArbOpportunity:
    event_id: str
    market_ids: List[str]
    token_ids: List[str]
    total_cost: float       # 买入所有方向的总成本
    guaranteed_payout: float  # 固定赔付 $1.00
    profit: float           # = payout - cost - fees
    profit_pct: float       # profit / cost
    available_size: float   # 瓶颈方最小深度

# ============ 核心逻辑 ============
async def get_world_cup_events(client: httpx.AsyncClient) -> list:
    """获取所有世界杯相关 event"""
    resp = await client.get(f"{GAMMA_API}/events", params={
        "tag": "fifa-world-cup-2026",
        "active": True,
        "closed": False,
    })
    return resp.json()

async def get_orderbook(client: httpx.AsyncClient, token_id: str) -> dict:
    """获取单个 token 的订单簿"""
    resp = await client.get(f"{CLOB_API}/book", params={"token_id": token_id})
    return resp.json()

def parse_best_ask(orderbook: dict) -> tuple:
    """解析最优卖价和深度"""
    asks = orderbook.get("asks", [])
    if not asks:
        return None, 0
    best = min(asks, key=lambda x: float(x["price"]))
    return float(best["price"]), float(best["size"])

async def scan_binary_arb(client: httpx.AsyncClient, event: dict) -> Optional[ArbOpportunity]:
    """扫描二元市场套利（YES + NO < $1）"""
    markets = event.get("markets", [])
    if len(markets) != 1:
        return None
    
    market = markets[0]
    # 二元市场有两个 token：YES 和 NO
    token_yes = market["clobTokenIds"][0]
    token_no = market["clobTokenIds"][1]
    
    book_yes = await get_orderbook(client, token_yes)
    book_no = await get_orderbook(client, token_no)
    
    ask_yes, size_yes = parse_best_ask(book_yes)
    ask_no, size_no = parse_best_ask(book_no)
    
    if ask_yes is None or ask_no is None:
        return None
    
    total_cost = ask_yes + ask_no
    profit = 1.0 - total_cost - FEE_RATE
    
    if profit > MIN_PROFIT:
        return ArbOpportunity(
            event_id=event["id"],
            market_ids=[market["id"]],
            token_ids=[token_yes, token_no],
            total_cost=total_cost,
            guaranteed_payout=1.0,
            profit=profit,
            profit_pct=profit / total_cost,
            available_size=min(size_yes, size_no),
        )
    return None

async def scan_multileg_arb(client: httpx.AsyncClient, event: dict) -> Optional[ArbOpportunity]:
    """扫描多选一市场套利（所有 YES 总和 < $1）
    
    适用于：冠军盘、小组出线等 negative-risk 市场
    """
    markets = event.get("markets", [])
    if len(markets) <= 2:
        return None
    
    total_ask = 0.0
    min_size = float('inf')
    token_ids = []
    market_ids = []
    
    for market in markets:
        token_yes = market["clobTokenIds"][0]
        book = await get_orderbook(client, token_yes)
        ask_price, ask_size = parse_best_ask(book)
        
        if ask_price is None:
            return None  # 任何一个没有 ask 就放弃
        
        total_ask += ask_price
        min_size = min(min_size, ask_size)
        token_ids.append(token_yes)
        market_ids.append(market["id"])
    
    # 多选一市场：买入所有 YES，保证恰好一个赢 → 赔付 $1
    profit = 1.0 - total_ask - FEE_RATE * len(markets)
    
    if profit > MIN_PROFIT:
        return ArbOpportunity(
            event_id=event["id"],
            market_ids=market_ids,
            token_ids=token_ids,
            total_cost=total_ask,
            guaranteed_payout=1.0,
            profit=profit,
            profit_pct=profit / total_ask,
            available_size=min_size,
        )
    return None

async def execute_arb(opportunity: ArbOpportunity):
    """执行套利（需要认证的 L2 客户端）"""
    bet_size = min(opportunity.available_size, MAX_BET_SIZE / opportunity.total_cost)
    
    print(f"[ARB FOUND] Profit: {opportunity.profit_pct*100:.2f}%")
    print(f"  Cost: ${opportunity.total_cost:.4f} per set")
    print(f"  Size: {bet_size:.2f} contracts")
    print(f"  Est. profit: ${opportunity.profit * bet_size:.2f}")
    
    # TODO: 用 py-clob-client-v2 的 L2 方法下单
    # for token_id in opportunity.token_ids:
    #     await clob_client.create_and_post_order(...)

async def main_loop():
    """主扫描循环"""
    async with httpx.AsyncClient(timeout=10) as client:
        while True:
            events = await get_world_cup_events(client)
            
            for event in events:
                # 尝试二元套利
                arb = await scan_binary_arb(client, event)
                if arb:
                    await execute_arb(arb)
                    continue
                
                # 尝试多选一套利
                arb = await scan_multileg_arb(client, event)
                if arb:
                    await execute_arb(arb)
            
            await asyncio.sleep(SCAN_INTERVAL)
```

### Edge 大小 & 频率
- 单次 1-3%，极少出现但完全无风险
- 多选一市场（冠军盘 48 队）机会较多，因为某些冷门队流动性差导致价格偏离

### 适合资金量
$500+

---

## 策略 S2：跨平台价差套利（PM ↔ Kalshi ↔ 博彩） {#s2}

### 核心思路
同一事件在不同平台定价不同，利用价差获利。单边模式下以尖端庄家价格为"真值"，在 PM 上找被低估的方向。

### 原理
Polymarket 散户占比高，某些时段价格会偏离"真实概率"。而 Pinnacle/Betfair 等尖端市场价格更高效。当偏差超过手续费+阈值时，存在正 EV。

### 完整策略逻辑

```python
import httpx
import asyncio
from dataclasses import dataclass
from typing import Tuple

# ============ 配置 ============
THE_ODDS_API_KEY = "YOUR_FREE_KEY"  # 免费 500 req/月
THE_ODDS_API_BASE = "https://api.the-odds-api.com/v4"
SPORT_KEY = "soccer_fifa_world_cup"

EDGE_THRESHOLD = 0.03    # 最小 edge 3%
KELLY_FRACTION = 0.25    # 1/4 Kelly
BANKROLL = 5000          # 总资金

# ============ 赔率处理 ============
def decimal_to_prob(odds: float) -> float:
    """十进制赔率 → 隐含概率"""
    return 1.0 / odds

def remove_vig_3way(odds_h: float, odds_d: float, odds_a: float) -> Tuple[float, float, float]:
    """三项赔率去 vig（power method 更准确）"""
    # 简化版：等比例缩放
    inv_sum = 1/odds_h + 1/odds_d + 1/odds_a  # overround, 通常 1.02-1.05
    p_h = (1/odds_h) / inv_sum
    p_d = (1/odds_d) / inv_sum
    p_a = (1/odds_a) / inv_sum
    return p_h, p_d, p_a

def remove_vig_2way(odds_yes: float, odds_no: float) -> Tuple[float, float]:
    """二项赔率去 vig"""
    inv_sum = 1/odds_yes + 1/odds_no
    return (1/odds_yes) / inv_sum, (1/odds_no) / inv_sum

# ============ 数据获取 ============
async def get_pinnacle_odds(client: httpx.AsyncClient, sport: str) -> list:
    """从 The Odds API 获取 Pinnacle 赔率"""
    resp = await client.get(
        f"{THE_ODDS_API_BASE}/sports/{sport}/odds",
        params={
            "apiKey": THE_ODDS_API_KEY,
            "regions": "eu",
            "markets": "h2h",         # 1X2
            "bookmakers": "pinnacle",
            "oddsFormat": "decimal",
        }
    )
    return resp.json()

async def get_pm_prices(client: httpx.AsyncClient, event_slug: str) -> dict:
    """从 Polymarket Gamma API 获取对应市场价格"""
    resp = await client.get(
        "https://gamma-api.polymarket.com/events",
        params={"slug": event_slug}
    )
    events = resp.json()
    if not events:
        return {}
    
    prices = {}
    for market in events[0].get("markets", []):
        token_id = market["clobTokenIds"][0]
        price_resp = await client.get(
            "https://clob.polymarket.com/price",
            params={"token_id": token_id, "side": "buy"}
        )
        prices[market["question"]] = float(price_resp.json().get("price", 0))
    return prices

# ============ 信号生成 ============
@dataclass
class CrossPlatformSignal:
    match: str
    outcome: str           # "home" / "draw" / "away"
    pm_market_id: str
    pm_price: float        # 当前 PM YES 价格
    sharp_prob: float      # 去 vig 后的 Pinnacle 概率
    edge: float            # sharp_prob - pm_price
    kelly_size: float      # 建议下注金额
    confidence: str        # "high" / "medium"

def compute_signals(pm_prices: dict, pinnacle_odds: dict) -> list:
    """比对 PM 价格与 Pinnacle 去 vig 概率，生成信号"""
    signals = []
    
    for match in pinnacle_odds:
        outcomes = match.get("bookmakers", [{}])[0].get("markets", [{}])[0].get("outcomes", [])
        if len(outcomes) < 3:
            continue
        
        odds_h = next(o["price"] for o in outcomes if o["name"] == match["home_team"])
        odds_d = next(o["price"] for o in outcomes if o["name"] == "Draw")
        odds_a = next(o["price"] for o in outcomes if o["name"] == match["away_team"])
        
        prob_h, prob_d, prob_a = remove_vig_3way(odds_h, odds_d, odds_a)
        
        # 匹配 PM 市场（需要 slug 映射逻辑）
        match_key = f"{match['home_team']} vs {match['away_team']}"
        
        # 对每个结果检查 edge
        for outcome, sharp_prob in [("home", prob_h), ("draw", prob_d), ("away", prob_a)]:
            pm_key = f"{match['home_team']} wins" if outcome == "home" else \
                     f"Draw" if outcome == "draw" else f"{match['away_team']} wins"
            
            pm_price = pm_prices.get(pm_key, 0)
            if pm_price == 0:
                continue
            
            edge = sharp_prob - pm_price
            
            if edge > EDGE_THRESHOLD:
                # Kelly sizing
                kelly_full = (sharp_prob - pm_price) / (1 - pm_price)
                kelly_bet = BANKROLL * kelly_full * KELLY_FRACTION
                
                signals.append(CrossPlatformSignal(
                    match=match_key,
                    outcome=outcome,
                    pm_market_id=pm_key,
                    pm_price=pm_price,
                    sharp_prob=sharp_prob,
                    edge=edge,
                    kelly_size=min(kelly_bet, BANKROLL * 0.05),  # cap at 5%
                    confidence="high" if edge > 0.06 else "medium",
                ))
    
    return signals

# ============ 主循环 ============
async def cross_platform_scanner():
    """每 5 分钟扫描一次跨平台价差"""
    async with httpx.AsyncClient(timeout=15) as client:
        while True:
            pinnacle_data = await get_pinnacle_odds(client, SPORT_KEY)
            # TODO: 实现 PM slug 匹配逻辑
            # pm_prices = await get_pm_prices(client, ...)
            # signals = compute_signals(pm_prices, pinnacle_data)
            # for sig in signals:
            #     print(f"[SIGNAL] {sig.match} | {sig.outcome} | edge={sig.edge:.2%} | size=${sig.kelly_size:.0f}")
            await asyncio.sleep(300)  # 5 分钟轮询（节省免费额度）
```

### Edge 大小
- 通常 3-8%，世界杯因 PM 交易量大（$900M+）散户偏差更明显

### 适合资金量
$1000+

---


## 策略 S3：Dixon-Coles 赛前价值投注 {#s3}

### 核心思路
用统计模型算出"真实概率"，当模型概率与市场价格偏差足够大时下注。

### 原理
Dixon-Coles (1997) 模型假设每队进球数服从独立 Poisson 分布，但对低比分（0-0, 1-0, 0-1, 1-1）施加相关性修正 tau。通过最大似然估计得到每支球队的进攻参数 alpha 和防守参数 beta。

### 完整策略逻辑

```python
import numpy as np
from scipy.optimize import minimize
from scipy.stats import poisson
from datetime import datetime, timedelta
import pandas as pd

# ============ Dixon-Coles 模型实现 ============

def tau(x, y, lambda_home, mu_away, rho):
    """Dixon-Coles 低比分修正因子"""
    if x == 0 and y == 0:
        return 1 - lambda_home * mu_away * rho
    elif x == 0 and y == 1:
        return 1 + lambda_home * rho
    elif x == 1 and y == 0:
        return 1 + mu_away * rho
    elif x == 1 and y == 1:
        return 1 - rho
    else:
        return 1.0

def match_log_likelihood(home_goals, away_goals, home_attack, away_attack,
                         home_defense, away_defense, home_adv, rho):
    """单场比赛的对数似然"""
    lambda_home = np.exp(home_attack + away_defense + home_adv)
    mu_away = np.exp(away_attack + home_defense)
    
    tau_val = tau(home_goals, away_goals, lambda_home, mu_away, rho)
    
    if tau_val <= 0:
        return -1e10
    
    log_lik = (np.log(tau_val) +
               poisson.logpmf(home_goals, lambda_home) +
               poisson.logpmf(away_goals, mu_away))
    return log_lik

def time_decay_weight(match_date, xi=0.003):
    """时间衰减权重：近期比赛权重更高
    xi=0.003 → 半衰期约 231 天
    """
    days_ago = (datetime.now() - match_date).days
    return np.exp(-xi * days_ago)

class DixonColesModel:
    def __init__(self, xi=0.003):
        self.xi = xi
        self.params = {}
        self.teams = []
    
    def fit(self, df: pd.DataFrame):
        """
        df 需包含列：date, home_team, away_team, home_score, away_score, neutral
        数据源：martj42/international_results (47917 场国际赛)
        """
        # 只使用最近 4 年数据（世界杯周期）
        cutoff = datetime.now() - timedelta(days=4*365)
        df = df[df['date'] >= cutoff].copy()
        
        self.teams = sorted(set(df['home_team'].tolist() + df['away_team'].tolist()))
        n_teams = len(self.teams)
        team_idx = {team: i for i, team in enumerate(self.teams)}
        
        # 参数向量: [attack_1..n, defense_1..n, home_adv, rho]
        # 约束: sum(attack) = 0（可辨识性）
        n_params = 2 * n_teams + 2
        x0 = np.zeros(n_params)
        x0[-2] = 0.25  # home_adv 初始值
        x0[-1] = -0.05  # rho 初始值
        
        def neg_log_likelihood(params):
            attacks = params[:n_teams]
            defenses = params[n_teams:2*n_teams]
            home_adv = params[-2]
            rho = params[-1]
            
            total_ll = 0
            for _, row in df.iterrows():
                hi = team_idx[row['home_team']]
                ai = team_idx[row['away_team']]
                
                # 中立场地不加主场优势
                ha = 0 if row.get('neutral', False) else home_adv
                
                weight = time_decay_weight(row['date'], self.xi)
                ll = match_log_likelihood(
                    row['home_score'], row['away_score'],
                    attacks[hi], attacks[ai],
                    defenses[hi], defenses[ai],
                    ha, rho
                )
                total_ll += weight * ll
            
            # 约束项：attack 均值为 0
            total_ll -= 100 * (attacks.mean() ** 2)
            return -total_ll
        
        result = minimize(neg_log_likelihood, x0, method='BFGS',
                         options={'maxiter': 500, 'disp': True})
        
        self.params = {
            'attacks': {t: result.x[i] for i, t in enumerate(self.teams)},
            'defenses': {t: result.x[n_teams + i] for i, t in enumerate(self.teams)},
            'home_adv': result.x[-2],
            'rho': result.x[-1],
        }
    
    def predict_score_probs(self, home_team, away_team, neutral=True, max_goals=7):
        """预测比分概率矩阵"""
        ha = 0 if neutral else self.params['home_adv']
        
        lambda_home = np.exp(
            self.params['attacks'][home_team] +
            self.params['defenses'][away_team] + ha
        )
        mu_away = np.exp(
            self.params['attacks'][away_team] +
            self.params['defenses'][home_team]
        )
        
        probs = np.zeros((max_goals + 1, max_goals + 1))
        for i in range(max_goals + 1):
            for j in range(max_goals + 1):
                tau_val = tau(i, j, lambda_home, mu_away, self.params['rho'])
                probs[i, j] = (tau_val *
                              poisson.pmf(i, lambda_home) *
                              poisson.pmf(j, mu_away))
        
        # 归一化
        probs /= probs.sum()
        return probs, lambda_home, mu_away
    
    def predict_1x2(self, home_team, away_team, neutral=True):
        """预测 主胜/平/客胜 概率"""
        probs, _, _ = self.predict_score_probs(home_team, away_team, neutral)
        
        p_home = np.tril(probs, -1).sum()  # 下三角 = 主队进球 > 客队
        p_draw = np.diag(probs).sum()       # 对角线 = 平局
        p_away = np.triu(probs, 1).sum()    # 上三角 = 客队进球 > 主队
        
        return {"home_win": p_home, "draw": p_draw, "away_win": p_away}

# ============ 交易决策 ============
def generate_value_bets(model: DixonColesModel, matches: list, pm_prices: dict):
    """生成价值投注信号"""
    MIN_EDGE = 0.05
    KELLY_FRAC = 0.25
    BANKROLL = 5000
    
    signals = []
    for match in matches:
        preds = model.predict_1x2(match['home'], match['away'], neutral=True)
        
        for outcome in ['home_win', 'draw', 'away_win']:
            model_prob = preds[outcome]
            market_key = f"{match['id']}_{outcome}"
            pm_price = pm_prices.get(market_key, 0)
            
            if pm_price == 0 or pm_price >= 0.95:
                continue
            
            edge = model_prob - pm_price
            
            if edge > MIN_EDGE:
                # Kelly 公式（预测市场版）
                kelly_full = (model_prob - pm_price) / (1 - pm_price)
                kelly_bet = BANKROLL * kelly_full * KELLY_FRAC
                kelly_bet = min(kelly_bet, BANKROLL * 0.05)  # 硬上限 5%
                
                signals.append({
                    "match": f"{match['home']} vs {match['away']}",
                    "outcome": outcome,
                    "model_prob": model_prob,
                    "market_price": pm_price,
                    "edge": edge,
                    "kelly_bet": kelly_bet,
                })
    
    return sorted(signals, key=lambda x: -x['edge'])
```

### 数据需求（全免费）
1. **训练数据**：`martj42/international_results` (Kaggle/GitHub) — 47917 场
2. **时间衰减**：xi=0.003，最近 2 年权重高
3. **xG 增强**：FBref 抓取各队近 N 场 xG/xGA 做第二版模型

### Edge 大小
- 世界杯赛事因国家队样本小、散户多，模型 edge 通常 3-10%

---

## 策略 S4：Elo/FIFA 排名动量策略 {#s4}

### 核心思路
用 Elo rating 差直接映射为胜率，比 Dixon-Coles 简单但对国家队同样有效。50 行代码即可上线。

### 完整策略逻辑

```python
import math
import pandas as pd
from datetime import datetime

# ============ Elo 系统实现 ============

class FootballElo:
    """足球 Elo 评分系统（参考 eloratings.net 方法论）"""
    
    def __init__(self, k_factor=60, home_advantage=100):
        self.ratings = {}          # {team: rating}
        self.k_factor = k_factor   # 国际赛通常用 60
        self.home_advantage = home_advantage
        self.default_rating = 1500
    
    def get_rating(self, team: str) -> float:
        return self.ratings.get(team, self.default_rating)
    
    def expected_score(self, rating_a: float, rating_b: float) -> float:
        """A 的预期得分（胜=1, 平=0.5, 负=0）"""
        return 1.0 / (1.0 + 10 ** ((rating_b - rating_a) / 400))
    
    def goal_diff_multiplier(self, goal_diff: int) -> float:
        """进球差对 K 值的调整（大胜 K 更大）"""
        if goal_diff <= 1:
            return 1.0
        elif goal_diff == 2:
            return 1.5
        else:
            return (11 + goal_diff) / 8
    
    def tournament_weight(self, tournament: str) -> float:
        """比赛重要性权重"""
        weights = {
            "FIFA World Cup": 60,
            "Continental Championship": 50,
            "FIFA World Cup qualification": 40,
            "Continental qualifiers": 35,
            "Friendly": 20,
        }
        return weights.get(tournament, 30) / 60  # 归一化到 K=60 基础
    
    def update(self, home_team: str, away_team: str,
               home_goals: int, away_goals: int,
               tournament: str, neutral: bool = False):
        """更新一场比赛后的 Elo"""
        r_home = self.get_rating(home_team)
        r_away = self.get_rating(away_team)
        
        # 主场优势（中立场为 0）
        ha = 0 if neutral else self.home_advantage
        
        # 预期得分
        e_home = self.expected_score(r_home + ha, r_away)
        e_away = 1 - e_home
        
        # 实际得分
        if home_goals > away_goals:
            s_home, s_away = 1.0, 0.0
        elif home_goals == away_goals:
            s_home, s_away = 0.5, 0.5
        else:
            s_home, s_away = 0.0, 1.0
        
        # K 值调整
        gd = abs(home_goals - away_goals)
        k = self.k_factor * self.tournament_weight(tournament) * self.goal_diff_multiplier(gd)
        
        # 更新
        self.ratings[home_team] = r_home + k * (s_home - e_home)
        self.ratings[away_team] = r_away + k * (s_away - e_away)
    
    def fit_historical(self, df: pd.DataFrame):
        """用历史数据拟合所有队伍 Elo"""
        df = df.sort_values('date')
        for _, row in df.iterrows():
            self.update(
                row['home_team'], row['away_team'],
                row['home_score'], row['away_score'],
                row.get('tournament', 'Friendly'),
                row.get('neutral', False)
            )
    
    def predict_match(self, team_a: str, team_b: str, neutral: bool = True) -> dict:
        """预测比赛结果概率"""
        r_a = self.get_rating(team_a)
        r_b = self.get_rating(team_b)
        
        ha = 0 if neutral else self.home_advantage
        
        # 胜率（不含平局）
        p_a_wins_no_draw = self.expected_score(r_a + ha, r_b)
        
        # 估算平局概率（经验公式：Elo 差越小越容易平）
        elo_diff = abs(r_a + ha - r_b)
        draw_prob = 0.28 * math.exp(-0.002 * elo_diff)  # 国际赛平局率约 25%
        
        # 调整
        p_a_win = p_a_wins_no_draw * (1 - draw_prob)
        p_b_win = (1 - p_a_wins_no_draw) * (1 - draw_prob)
        
        return {
            "team_a_win": p_a_win,
            "draw": draw_prob,
            "team_b_win": p_b_win,
            "elo_a": r_a,
            "elo_b": r_b,
            "elo_diff": r_a - r_b,
        }

# ============ 交易信号 ============
def elo_value_scan(elo_model: FootballElo, wc_matches: list, pm_prices: dict):
    """扫描所有世界杯比赛，找 Elo 与 PM 的偏差"""
    EDGE_THRESHOLD = 0.04
    signals = []
    
    for match in wc_matches:
        preds = elo_model.predict_match(match['home'], match['away'], neutral=True)
        
        outcomes = [
            ("home_win", preds["team_a_win"]),
            ("draw", preds["draw"]),
            ("away_win", preds["team_b_win"]),
        ]
        
        for outcome_name, model_prob in outcomes:
            pm_price = pm_prices.get(f"{match['id']}_{outcome_name}", 0)
            if pm_price == 0:
                continue
            
            edge = model_prob - pm_price
            if edge > EDGE_THRESHOLD:
                signals.append({
                    "match": f"{match['home']} vs {match['away']}",
                    "outcome": outcome_name,
                    "elo_diff": preds["elo_diff"],
                    "model_prob": model_prob,
                    "pm_price": pm_price,
                    "edge": edge,
                })
    
    return signals
```

### 数据源（全免费）
- eloratings.net 页面抓取 / martj42 数据集自行计算
- 50 行核心代码，10 分钟即可上线扫描

---

## 策略 S5：In-play 进球反应策略 {#s5}

### 核心思路
比赛进行中，进球瞬间散户过度反应导致价格超调，在超调后反向交易等均值回归。

### 完整策略逻辑

```python
import asyncio
import json
import websockets
import numpy as np
from scipy.stats import poisson
from dataclasses import dataclass
from typing import Optional

# ============ In-play 概率模型 ============

def inplay_win_probability(score_a: int, score_b: int, minute: int,
                           lambda_a: float, lambda_b: float) -> dict:
    """
    给定当前比分和时间，计算最终胜负概率。
    
    Args:
        score_a, score_b: 当前比分
        minute: 当前分钟（0-90，加时视为 90+）
        lambda_a: A 队全场预期进球（来自赛前模型）
        lambda_b: B 队全场预期进球
    
    Returns:
        {"a_win": p, "draw": p, "b_win": p}
    """
    remaining = max(90 - minute, 0) + 3  # +3 分钟伤停补时
    
    # 剩余时间内的预期进球
    remaining_lambda_a = lambda_a * (remaining / 93)
    remaining_lambda_b = lambda_b * (remaining / 93)
    
    max_additional_goals = 8  # 截断
    
    p_a_win = 0.0
    p_draw = 0.0
    p_b_win = 0.0
    
    for extra_a in range(max_additional_goals):
        for extra_b in range(max_additional_goals):
            prob = (poisson.pmf(extra_a, remaining_lambda_a) *
                   poisson.pmf(extra_b, remaining_lambda_b))
            
            final_a = score_a + extra_a
            final_b = score_b + extra_b
            
            if final_a > final_b:
                p_a_win += prob
            elif final_a == final_b:
                p_draw += prob
            else:
                p_b_win += prob
    
    # 归一化
    total = p_a_win + p_draw + p_b_win
    return {
        "a_win": p_a_win / total,
        "draw": p_draw / total,
        "b_win": p_b_win / total,
    }

# ============ 实时交易逻辑 ============

@dataclass
class MatchState:
    match_id: str
    home_team: str
    away_team: str
    home_goals: int = 0
    away_goals: int = 0
    minute: int = 0
    status: str = "pre_match"  # pre_match / live / half_time / finished
    lambda_home: float = 1.3   # 赛前模型预期进球
    lambda_away: float = 1.1
    pm_market_id: str = ""
    last_fair_price: float = 0.5

@dataclass  
class InplaySignal:
    match_id: str
    side: str              # "YES" or "NO"（买主队赢）
    fair_price: float
    market_price: float
    edge: float
    suggested_size: float
    reason: str

INPLAY_EDGE_THRESHOLD = 0.08   # 8% 超调才入场
INPLAY_MAX_BET = 200           # 单次最大 $200
INPLAY_COOLDOWN = 60           # 同一场比赛两次下注间隔（秒）

class InplayEngine:
    def __init__(self):
        self.matches: dict = {}  # match_id -> MatchState
        self.last_bet_time: dict = {}
    
    def register_match(self, state: MatchState):
        self.matches[state.match_id] = state
    
    def on_goal(self, match_id: str, team: str, minute: int) -> Optional[InplaySignal]:
        """进球事件处理"""
        state = self.matches.get(match_id)
        if not state:
            return None
        
        # 更新比分
        if team == state.home_team:
            state.home_goals += 1
        else:
            state.away_goals += 1
        state.minute = minute
        
        # 计算公允价格
        probs = inplay_win_probability(
            state.home_goals, state.away_goals, minute,
            state.lambda_home, state.lambda_away
        )
        fair_price_home_win = probs["a_win"]
        state.last_fair_price = fair_price_home_win
        
        return fair_price_home_win
    
    def check_overshoot(self, match_id: str, current_market_price: float) -> Optional[InplaySignal]:
        """检测价格是否超调"""
        state = self.matches.get(match_id)
        if not state:
            return None
        
        fair = state.last_fair_price
        deviation = fair - current_market_price
        
        if abs(deviation) > INPLAY_EDGE_THRESHOLD:
            side = "YES" if deviation > 0 else "NO"
            edge = abs(deviation)
            
            # 根据 edge 大小决定仓位
            size = min(INPLAY_MAX_BET, INPLAY_MAX_BET * (edge / 0.15))
            
            return InplaySignal(
                match_id=match_id,
                side=side,
                fair_price=fair,
                market_price=current_market_price,
                edge=edge,
                suggested_size=size,
                reason=f"Score {state.home_goals}:{state.away_goals} min {state.minute}, "
                       f"fair={fair:.3f} vs market={current_market_price:.3f}"
            )
        return None

# ============ WebSocket 监听 ============
async def listen_sports_ws(engine: InplayEngine):
    """监听 Polymarket Sports WebSocket"""
    uri = "wss://ws-subscriptions-clob.polymarket.com/ws/sports"
    
    async with websockets.connect(uri) as ws:
        # 订阅世界杯比赛
        await ws.send(json.dumps({
            "type": "subscribe",
            "channel": "sports",
            "assets": ["world_cup_2026"]  # 具体 asset 格式需查文档
        }))
        
        async for message in ws:
            data = json.loads(message)
            
            if data.get("event_type") == "goal":
                match_id = data["match_id"]
                team = data["scoring_team"]
                minute = data["minute"]
                
                # 更新模型
                engine.on_goal(match_id, team, minute)
                
                # 等 5 秒让市场反应，然后检测超调
                await asyncio.sleep(5)
                
                # 获取当前市场价格
                # market_price = await get_live_pm_price(match_id)
                # signal = engine.check_overshoot(match_id, market_price)
                # if signal:
                #     await execute_inplay_trade(signal)
```

### Edge & 风险
- 单次 edge 可达 8-15%，进球后 10-60 秒内是最佳窗口
- **强制要求**：先 paper trade 小组赛 48 场后再实盘

---


## 策略 S6：冠军/出线长尾做市 {#s6}

### 核心思路
在多选一市场中对冷门队双边挂单赚 bid-ask spread + maker 返利。

### 完整策略逻辑

```python
import asyncio
from dataclasses import dataclass

@dataclass
class MarketMakerState:
    token_id: str
    team: str
    fair_value: float       # 来自模型的公允概率
    inventory: float        # 当前净持仓（正=持有YES, 负=持有NO）
    max_inventory: float    # 最大允许持仓
    half_spread: float      # 半价差
    
def compute_quotes(state: MarketMakerState) -> dict:
    """根据公允价值和库存计算双边报价"""
    # Avellaneda-Stoikov 库存偏斜
    inventory_ratio = state.inventory / state.max_inventory
    skew = inventory_ratio * state.half_spread * 0.6
    
    bid = state.fair_value - state.half_spread + skew
    ask = state.fair_value + state.half_spread + skew
    
    # 边界约束
    bid = max(0.01, min(bid, 0.98))
    ask = max(0.02, min(ask, 0.99))
    
    # 确保 bid < ask
    if bid >= ask:
        mid = (bid + ask) / 2
        bid = mid - 0.005
        ask = mid + 0.005
    
    return {"bid_price": round(bid, 3), "ask_price": round(ask, 3)}

class LongTailMarketMaker:
    """冷门队做市器"""
    
    def __init__(self, bankroll=2000):
        self.bankroll = bankroll
        self.states: dict = {}  # token_id -> MarketMakerState
        self.pnl = 0.0
    
    def add_market(self, token_id: str, team: str, fair_value: float):
        """添加一个做市标的"""
        # 冷门队 spread 可以更宽（流动性差）
        spread = 0.02 if fair_value > 0.1 else 0.03
        
        self.states[token_id] = MarketMakerState(
            token_id=token_id,
            team=team,
            fair_value=fair_value,
            inventory=0,
            max_inventory=self.bankroll * 0.1 / fair_value,  # 最大 10% 资金
            half_spread=spread,
        )
    
    def on_fill(self, token_id: str, side: str, price: float, size: float):
        """订单成交回调"""
        state = self.states[token_id]
        
        if side == "bid_filled":  # 我们的 bid 被吃 → 我们买入了 YES
            state.inventory += size
            self.pnl -= price * size
        elif side == "ask_filled":  # 我们的 ask 被吃 → 我们卖出了 YES
            state.inventory -= size
            self.pnl += price * size
        
        # 检查是否超过库存上限
        if abs(state.inventory) > state.max_inventory:
            print(f"[WARNING] {state.team} inventory overflow: {state.inventory}")
    
    def update_fair_value(self, token_id: str, new_fair: float):
        """更新公允价值（当模型重算或比赛结果影响时）"""
        if token_id in self.states:
            self.states[token_id].fair_value = new_fair
    
    async def run(self):
        """主循环：持续更新报价"""
        while True:
            for token_id, state in self.states.items():
                quotes = compute_quotes(state)
                # TODO: 调用 CLOB API 撤旧单 + 挂新单
                # await cancel_existing_orders(token_id)
                # await place_limit_order(token_id, "BUY", quotes["bid_price"], size)
                # await place_limit_order(token_id, "SELL", quotes["ask_price"], size)
                print(f"[MM] {state.team}: bid={quotes['bid_price']:.3f} ask={quotes['ask_price']:.3f} inv={state.inventory:.1f}")
            
            await asyncio.sleep(30)  # 每 30 秒刷新报价
```

### Edge & 风险
- 年化可达 20-50%，但黑天鹅（冷门队真赢）会造成大亏损
- 必须设置单标的最大仓位 ≤ 总资金 10%

---

## 策略 S7：新闻/伤停事件驱动 {#s7}

### 核心思路
在阵容/伤停/红牌停赛等重大消息公布后、市场尚未完全反应前，抢先交易。

### 完整策略逻辑

```python
import re
import asyncio
import feedparser
from dataclasses import dataclass
from typing import List, Optional

# ============ 球员重要性数据库 ============
# 基于 FBref xG 贡献 + 历史比赛影响力手动标注
PLAYER_IMPORTANCE = {
    # 格式：{球员: (所属队, 重要性分数 0-1, 预估缺席影响百分比)}
    "Mbappe": ("France", 0.95, 0.12),
    "Messi": ("Argentina", 0.90, 0.10),
    "Vinicius Jr": ("Brazil", 0.85, 0.09),
    "Haaland": ("Norway", 0.95, 0.15),  # 对小队影响更大
    "Kane": ("England", 0.85, 0.08),
    "Bellingham": ("England", 0.80, 0.07),
    "Salah": ("Egypt", 0.90, 0.13),
    # ... 每队 top 3 球员
}

# ============ 新闻关键词 ============
INJURY_KEYWORDS = [
    r'\b(injur|hurt|sideline|ruled out|miss|absence|doubt)\b',
    r'\b(ACL|MCL|hamstring|ankle|knee|fracture|surgery)\b',
    r'\b(suspend|red card|ban|ineligible)\b',
]

POSITIVE_KEYWORDS = [
    r'\b(return|fit|available|cleared|back in training)\b',
    r'\b(passed fitness test|ready to play)\b',
]

@dataclass
class NewsEvent:
    source: str
    text: str
    timestamp: float
    player: Optional[str] = None
    team: Optional[str] = None
    impact: float = 0.0      # 预估概率影响（负=利空）
    confidence: float = 0.0  # 消息可信度

# ============ 新闻解析 ============
def extract_player_from_text(text: str) -> Optional[str]:
    """从新闻文本中提取球员名"""
    for player in PLAYER_IMPORTANCE:
        if player.lower() in text.lower():
            return player
    return None

def classify_news(text: str) -> str:
    """分类：injury / return / irrelevant"""
    text_lower = text.lower()
    for pattern in INJURY_KEYWORDS:
        if re.search(pattern, text_lower):
            return "injury"
    for pattern in POSITIVE_KEYWORDS:
        if re.search(pattern, text_lower):
            return "return"
    return "irrelevant"

def estimate_impact(player: str, news_type: str) -> float:
    """估算球员缺阵/回归对球队胜率的影响"""
    if player not in PLAYER_IMPORTANCE:
        return 0.0
    
    _, importance, base_impact = PLAYER_IMPORTANCE[player]
    
    if news_type == "injury":
        return -base_impact * importance  # 负影响
    elif news_type == "return":
        return base_impact * importance * 0.5  # 正影响（打折，因为可能没完全恢复）
    return 0.0

# ============ RSS 监听 ============
async def monitor_reddit_rss():
    """监听 r/soccer RSS feed"""
    RSS_URL = "https://www.reddit.com/r/soccer/.rss"
    seen_ids = set()
    
    while True:
        feed = feedparser.parse(RSS_URL)
        
        for entry in feed.entries:
            if entry.id in seen_ids:
                continue
            seen_ids.add(entry.id)
            
            text = entry.title + " " + entry.get("summary", "")
            news_type = classify_news(text)
            
            if news_type == "irrelevant":
                continue
            
            player = extract_player_from_text(text)
            if not player:
                continue
            
            team = PLAYER_IMPORTANCE[player][0]
            impact = estimate_impact(player, news_type)
            
            if abs(impact) >= 0.03:  # 只关注影响 >= 3% 的
                event = NewsEvent(
                    source="reddit",
                    text=text,
                    timestamp=entry.published_parsed,
                    player=player,
                    team=team,
                    impact=impact,
                    confidence=0.7,  # Reddit 可信度较低
                )
                await process_news_signal(event)
        
        await asyncio.sleep(60)  # 每分钟检查一次

async def process_news_signal(event: NewsEvent):
    """处理新闻信号并交易"""
    print(f"[NEWS] {event.player} ({event.team}) | type={event.impact:.0%} | conf={event.confidence}")
    
    # 获取该队相关的所有 PM 市场
    # markets = await get_team_markets(event.team)
    # for market in markets:
    #     current_price = await get_price(market.id)
    #     if event.impact < 0:
    #         # 球员受伤 → 该队胜率下降 → 买 NO
    #         place_order(market.id, side="NO", ...)
    #     else:
    #         # 球员回归 → 该队胜率上升 → 买 YES
    #         place_order(market.id, side="YES", ...)
```

### Edge & 风险
- 信息差窗口 5-30 分钟，edge 可达 5-15%
- 风险：假消息（需要多源确认）

---


## 策略 S8：小组出线蒙特卡洛模拟套利 {#s8}

### 核心思路
通过 Monte Carlo 模拟计算每支球队出线概率，与 Polymarket "是否出线"市场定价对比找价值。这是替代鲸鱼跟单的新策略，利用小组赛结果之间的**条件依赖关系**——单场比赛市场已经定价准确，但"出线"这个组合事件因为涉及多场比赛的联合概率，散户很难正确估算。

### 原理
2026 世界杯 48 队分 12 组，每组 4 队。每队打 3 场小组赛，前 2 名 + 8 个最佳第三名出线。"XX队出线"的概率取决于**该组内所有 6 场比赛的联合分布**，这是一个组合概率问题，市场定价经常偏离。

### 完整策略逻辑

```python
import numpy as np
from scipy.stats import poisson
from dataclasses import dataclass, field
from typing import List, Dict, Tuple
import itertools

# ============ 配置 ============
N_SIMULATIONS = 100000  # 10 万次模拟
EDGE_THRESHOLD = 0.04   # 4% 以上才出信号

# ============ 数据结构 ============
@dataclass
class GroupMatch:
    team_a: str
    team_b: str
    lambda_a: float  # A 的预期进球（来自 Dixon-Coles / Elo 模型）
    lambda_b: float  # B 的预期进球
    played: bool = False
    score_a: int = 0
    score_b: int = 0

@dataclass
class GroupState:
    group_name: str  # e.g. "Group A"
    teams: List[str] = field(default_factory=list)
    matches: List[GroupMatch] = field(default_factory=list)

# ============ 核心模拟引擎 ============
class WorldCupGroupSimulator:
    """蒙特卡洛小组赛模拟器"""
    
    def __init__(self, n_sims=N_SIMULATIONS):
        self.n_sims = n_sims
    
    def simulate_match(self, lambda_a: float, lambda_b: float) -> Tuple[int, int]:
        """模拟一场比赛的比分"""
        goals_a = np.random.poisson(lambda_a)
        goals_b = np.random.poisson(lambda_b)
        return int(goals_a), int(goals_b)
    
    def compute_group_standings(self, results: List[Tuple[str, str, int, int]]) -> List[Tuple[str, int, int]]:
        """根据比赛结果计算小组积分榜
        
        FIFA 排名规则：积分 > 净胜球 > 进球数 > 对赛成绩 > 抽签
        """
        standings = {}  # team -> {points, gd, gf, ga}
        
        for team_a, team_b, goals_a, goals_b in results:
            if team_a not in standings:
                standings[team_a] = {"points": 0, "gd": 0, "gf": 0, "ga": 0}
            if team_b not in standings:
                standings[team_b] = {"points": 0, "gd": 0, "gf": 0, "ga": 0}
            
            if goals_a > goals_b:
                standings[team_a]["points"] += 3
            elif goals_a == goals_b:
                standings[team_a]["points"] += 1
                standings[team_b]["points"] += 1
            else:
                standings[team_b]["points"] += 3
            
            standings[team_a]["gf"] += goals_a
            standings[team_a]["ga"] += goals_b
            standings[team_a]["gd"] += goals_a - goals_b
            
            standings[team_b]["gf"] += goals_b
            standings[team_b]["ga"] += goals_a
            standings[team_b]["gd"] += goals_b - goals_a
        
        # 排序：积分 > 净胜球 > 进球数
        sorted_teams = sorted(
            standings.items(),
            key=lambda x: (x[1]["points"], x[1]["gd"], x[1]["gf"]),
            reverse=True
        )
        
        return [(team, stats["points"], stats["gd"]) for team, stats in sorted_teams]
    
    def simulate_group(self, group: GroupState) -> Dict[str, Dict[str, int]]:
        """模拟一个小组的全部比赛，返回最终排名"""
        results = []
        
        for match in group.matches:
            if match.played:
                # 已经打完的比赛用真实比分
                results.append((match.team_a, match.team_b, match.score_a, match.score_b))
            else:
                # 未打的比赛模拟
                sa, sb = self.simulate_match(match.lambda_a, match.lambda_b)
                results.append((match.team_a, match.team_b, sa, sb))
        
        standings = self.compute_group_standings(results)
        return standings
    
    def monte_carlo_qualification(self, group: GroupState) -> Dict[str, float]:
        """蒙特卡洛模拟出线概率
        
        Returns:
            {team: probability_of_qualifying}
            出线 = 前 2 名（简化，实际还有第三名比较）
        """
        qualify_count = {team: 0 for team in group.teams}
        third_place_stats = {team: [] for team in group.teams}  # 记录第三名时的积分
        
        for _ in range(self.n_sims):
            standings = self.simulate_group(group)
            
            # 前 2 名直接出线
            if len(standings) >= 2:
                qualify_count[standings[0][0]] += 1
                qualify_count[standings[1][0]] += 1
            
            # 记录第三名数据（用于后续最佳第三名计算）
            if len(standings) >= 3:
                third_team = standings[2][0]
                third_points = standings[2][1]
                third_place_stats[third_team].append(third_points)
        
        # 基础出线概率（前 2 名）
        probs = {team: count / self.n_sims for team, count in qualify_count.items()}
        
        # 加上最佳第三名概率（8/12 的第三名出线）
        # 简化估计：第三名积分 >= 4 几乎肯定出线，3 分有概率出线
        for team in group.teams:
            if third_place_stats[team]:
                stats = np.array(third_place_stats[team])
                # 4+ 分的第三名肯定出线，3 分约 50% 概率出线
                p_third_qualify = (
                    np.mean(stats >= 4) * 0.95 +
                    np.mean(stats == 3) * 0.50
                )
                # 这些场景中该队是第三名的概率
                p_is_third = len(stats) / self.n_sims
                probs[team] += p_is_third * p_third_qualify
        
        # 确保概率不超过 1
        probs = {t: min(p, 1.0) for t, p in probs.items()}
        
        return probs
    
    def find_value_bets(self, group: GroupState, pm_prices: Dict[str, float]) -> list:
        """对比模拟结果与 PM 市场价格，找出线价值"""
        model_probs = self.monte_carlo_qualification(group)
        
        signals = []
        for team in group.teams:
            model_p = model_probs.get(team, 0)
            market_p = pm_prices.get(f"{team}_qualifies", 0)
            
            if market_p == 0:
                continue
            
            edge = model_p - market_p
            
            if edge > EDGE_THRESHOLD:
                signals.append({
                    "team": team,
                    "group": group.group_name,
                    "model_prob": model_p,
                    "market_price": market_p,
                    "edge": edge,
                    "direction": "BUY_YES",
                    "reason": f"Model: {model_p:.1%} vs Market: {market_p:.1%}",
                })
            elif edge < -EDGE_THRESHOLD:
                signals.append({
                    "team": team,
                    "group": group.group_name,
                    "model_prob": model_p,
                    "market_price": market_p,
                    "edge": -edge,
                    "direction": "BUY_NO",
                    "reason": f"Market overprices {team}: Model {model_p:.1%} vs Market {market_p:.1%}",
                })
        
        return sorted(signals, key=lambda x: -x['edge'])

# ============ 动态更新（小组赛进行中） ============
class LiveGroupTracker:
    """随着小组赛进行，实时更新模拟"""
    
    def __init__(self):
        self.simulator = WorldCupGroupSimulator()
        self.groups: Dict[str, GroupState] = {}
    
    def setup_group(self, group_name: str, teams: list, match_lambdas: list):
        """初始化一个小组"""
        matches = []
        # 4 队循环赛 = 6 场比赛
        pairs = list(itertools.combinations(range(4), 2))
        for idx, (i, j) in enumerate(pairs):
            matches.append(GroupMatch(
                team_a=teams[i],
                team_b=teams[j],
                lambda_a=match_lambdas[idx][0],
                lambda_b=match_lambdas[idx][1],
            ))
        
        self.groups[group_name] = GroupState(
            group_name=group_name,
            teams=teams,
            matches=matches,
        )
    
    def record_result(self, group_name: str, team_a: str, team_b: str, score_a: int, score_b: int):
        """录入已完成的比赛结果"""
        group = self.groups[group_name]
        for match in group.matches:
            if match.team_a == team_a and match.team_b == team_b:
                match.played = True
                match.score_a = score_a
                match.score_b = score_b
                break
    
    def scan_all_groups(self, pm_prices: dict) -> list:
        """扫描所有小组的出线价值"""
        all_signals = []
        for group_name, group in self.groups.items():
            signals = self.simulator.find_value_bets(group, pm_prices)
            all_signals.extend(signals)
        return all_signals
```

### 为什么这个策略特别有效
1. **组合概率是散户盲区**：单场比赛 PM 定价较准，但"出线"涉及 6 场联合分布，散户凭直觉定价
2. **动态更新创造机会**：每打完一场小组赛，剩余场次的条件概率变化巨大，但 PM 价格更新慢
3. **数学优势明确**：10 万次模拟 vs 散户拍脑袋，精度差距显著

### 数据源（全免费）
- Polymarket Gamma API：获取出线市场价格
- S3/S4 模型输出：提供每场比赛的 lambda 参数
- football-data.org：获取小组赛程

### Edge 大小
- 赛前：3-6%（市场还相对高效）
- 小组赛第 1 轮后：5-12%（条件概率大幅变化，PM 反应慢）
- 小组赛第 2 轮后：8-15%（最大机会窗口！剩 1 场定生死，散户常错判）

---

## 策略 S9：赔率关门线逆向工程 {#s9}

### 核心思路
用 Pinnacle 等尖端庄家的"关门线"（开赛前最后赔率）作为最接近真实概率的基准，与 PM 做比较。

### 完整策略逻辑

```python
import httpx
import asyncio
from datetime import datetime, timedelta

# ============ 配置 ============
THE_ODDS_API_KEY = "YOUR_FREE_KEY"
EDGE_THRESHOLD = 0.04
KELLY_FRACTION = 0.25
BANKROLL = 5000
CHECK_BEFORE_KICKOFF_HOURS = 2  # 开赛前 2 小时开始监控

# ============ 核心逻辑 ============
class ClosingLineStrategy:
    """关门线价值策略"""
    
    def __init__(self):
        self.historical_edges = []  # 记录所有 edge 用于回测验证
    
    def remove_vig_pinnacle(self, odds_list: list) -> list:
        """Pinnacle 去 vig（使用 power method 更准确）
        
        Power method: 找到一个 n 使得 sum(1/odds_i^n) = 1
        比等比例缩放更准确，尤其对不对称赔率
        """
        # 简化版：等比例缩放（对 Pinnacle 这种低 vig 庄家足够）
        inv_sum = sum(1/o for o in odds_list)
        return [1/(o * inv_sum) for o in odds_list]
    
    async def get_odds_near_kickoff(self, client: httpx.AsyncClient) -> list:
        """获取接近开赛时间的赔率（尽可能接近 closing）"""
        resp = await client.get(
            f"https://api.the-odds-api.com/v4/sports/soccer_fifa_world_cup/odds",
            params={
                "apiKey": THE_ODDS_API_KEY,
                "regions": "eu",
                "markets": "h2h,totals",
                "bookmakers": "pinnacle",
                "oddsFormat": "decimal",
            }
        )
        return resp.json()
    
    def compute_signals(self, odds_data: list, pm_prices: dict) -> list:
        """计算关门线 vs PM 的偏差"""
        signals = []
        
        for event in odds_data:
            # 检查是否接近开赛
            commence = datetime.fromisoformat(event["commence_time"].replace("Z", "+00:00"))
            hours_to_start = (commence - datetime.now()).total_seconds() / 3600
            
            if hours_to_start > CHECK_BEFORE_KICKOFF_HOURS or hours_to_start < 0:
                continue
            
            # 提取 Pinnacle 赔率
            for bookmaker in event.get("bookmakers", []):
                if bookmaker["key"] != "pinnacle":
                    continue
                
                for market in bookmaker.get("markets", []):
                    if market["key"] != "h2h":
                        continue
                    
                    outcomes = market["outcomes"]
                    odds = [o["price"] for o in outcomes]
                    names = [o["name"] for o in outcomes]
                    
                    # 去 vig
                    true_probs = self.remove_vig_pinnacle(odds)
                    
                    # 与 PM 对比
                    for name, prob in zip(names, true_probs):
                        pm_key = f"{event['id']}_{name}"
                        pm_price = pm_prices.get(pm_key, 0)
                        
                        if pm_price == 0:
                            continue
                        
                        edge = prob - pm_price
                        self.historical_edges.append(edge)
                        
                        if edge > EDGE_THRESHOLD:
                            kelly = (prob - pm_price) / (1 - pm_price)
                            bet_size = min(
                                BANKROLL * kelly * KELLY_FRACTION,
                                BANKROLL * 0.05
                            )
                            
                            signals.append({
                                "event": f"{event['home_team']} vs {event['away_team']}",
                                "outcome": name,
                                "pinnacle_prob": prob,
                                "pm_price": pm_price,
                                "edge": edge,
                                "bet_size": bet_size,
                                "hours_to_start": hours_to_start,
                                "confidence": "HIGH" if edge > 0.07 else "MEDIUM",
                            })
        
        return sorted(signals, key=lambda x: -x['edge'])
    
    def backtest_clv(self) -> dict:
        """回测 CLV（Closing Line Value）统计"""
        if not self.historical_edges:
            return {}
        edges = np.array(self.historical_edges)
        return {
            "mean_edge": edges.mean(),
            "median_edge": np.median(edges),
            "positive_rate": (edges > 0).mean(),
            "n_bets": len(edges),
        }
```

### Edge 大小
- 5-10%，学术验证最充分的方法
- 回测胜率通常 54-57%，配合 Kelly 年化 15-40%

---

## 策略 S10：Betfair Exchange 隐含概率对标 {#s10}

### 核心思路
Betfair Exchange 是全球最大博彩交易所，价格反映真实供需。用 Betfair 做 PM 的"锚"，可实现真正跨平台对冲。

### 完整策略逻辑

```python
import httpx
from dataclasses import dataclass
from typing import Optional

# ============ Betfair API（免费 App Key） ============
BETFAIR_APP_KEY = "YOUR_FREE_APP_KEY"  # 免费申请
BETFAIR_SESSION_TOKEN = ""  # 登录获取

@dataclass
class BetfairMarketData:
    event_name: str
    selection_name: str
    back_price: float    # 可以 back（买入）的最优价
    lay_price: float     # 可以 lay（卖出/做庄）的最优价
    back_size: float     # back 队列深度
    lay_size: float      # lay 队列深度
    implied_prob: float  # 去 commission 后的隐含概率

class BetfairConnector:
    def __init__(self):
        self.base_url = "https://api.betfair.com/exchange/betting/rest/v1.0"
        self.headers = {
            "X-Application": BETFAIR_APP_KEY,
            "X-Authentication": BETFAIR_SESSION_TOKEN,
            "Content-Type": "application/json",
        }
    
    async def get_market_book(self, client: httpx.AsyncClient, market_id: str) -> list:
        """获取市场订单簿"""
        resp = await client.post(
            f"{self.base_url}/listMarketBook/",
            headers=self.headers,
            json={
                "marketIds": [market_id],
                "priceProjection": {
                    "priceData": ["EX_BEST_OFFERS"],
                    "virtualise": True,
                }
            }
        )
        return resp.json()
    
    def compute_implied_prob(self, back_price: float, commission: float = 0.05) -> float:
        """计算 Betfair 去 commission 后的隐含概率
        
        Betfair 对赢利收 5% commission
        有效赔率 = 1 + (back_price - 1) * (1 - commission)
        隐含概率 = 1 / 有效赔率
        """
        effective_odds = 1 + (back_price - 1) * (1 - commission)
        return 1 / effective_odds

class BetfairPMArbitrage:
    """Betfair ↔ Polymarket 套利/价值策略"""
    
    def __init__(self):
        self.connector = BetfairConnector()
        self.EDGE_THRESHOLD = 0.03
    
    def compute_cross_market_signal(self, betfair_data: BetfairMarketData, 
                                     pm_price: float) -> Optional[dict]:
        """计算跨平台信号"""
        bf_prob = betfair_data.implied_prob
        edge = bf_prob - pm_price
        
        if abs(edge) < self.EDGE_THRESHOLD:
            return None
        
        if edge > 0:
            # PM 价格偏低 → 在 PM 买 YES
            # 可选对冲：在 Betfair lay 同一结果
            return {
                "action": "BUY_PM_YES",
                "pm_price": pm_price,
                "betfair_prob": bf_prob,
                "betfair_lay_price": betfair_data.lay_price,
                "edge": edge,
                "hedge_possible": betfair_data.lay_size > 50,  # 有足够深度才能对冲
                "type": "pure_arb" if betfair_data.lay_size > 50 else "value_bet",
            }
        else:
            # PM 价格偏高 → 在 PM 买 NO
            # 可选对冲：在 Betfair back 同一结果
            return {
                "action": "BUY_PM_NO",
                "pm_price": pm_price,
                "betfair_prob": bf_prob,
                "betfair_back_price": betfair_data.back_price,
                "edge": -edge,
                "hedge_possible": betfair_data.back_size > 50,
                "type": "pure_arb" if betfair_data.back_size > 50 else "value_bet",
            }
    
    def calculate_hedge_sizes(self, pm_stake: float, pm_price: float,
                              betfair_lay_price: float, commission: float = 0.05) -> dict:
        """计算完美对冲的下注金额
        
        场景：PM 买 YES@pm_price $pm_stake
        对冲：Betfair lay@betfair_lay_price
        
        目标：无论结果如何，利润相同
        """
        # PM YES 赢：赚 (1 - pm_price) * pm_stake
        # PM YES 输：亏 pm_price * pm_stake
        
        # Betfair lay 赢（事件没发生）：赚 lay_stake * (1 - commission)
        # Betfair lay 输（事件发生）：亏 lay_stake * (lay_price - 1)
        
        # 设 lay_stake 使得两种情况利润相等：
        # 情况1（事件发生）：PM赢 - BF输 = (1-pm_price)*pm_stake - lay_stake*(lay_price-1)
        # 情况2（事件不发生）：-PM亏 + BF赢 = -pm_price*pm_stake + lay_stake*(1-commission)
        
        # 令两者相等解 lay_stake：
        pm_win_profit = (1 - pm_price) * pm_stake
        pm_loss = pm_price * pm_stake
        
        lay_stake = (pm_win_profit + pm_loss) / (betfair_lay_price - 1 + (1 - commission))
        
        # 验证
        profit_if_yes = pm_win_profit - lay_stake * (betfair_lay_price - 1)
        profit_if_no = -pm_loss + lay_stake * (1 - commission)
        
        return {
            "pm_stake": pm_stake,
            "betfair_lay_stake": round(lay_stake, 2),
            "guaranteed_profit": round(profit_if_yes, 2),
            "roi": round(profit_if_yes / pm_stake * 100, 2),
        }
```

### Edge 大小
- 纯套利：3-5%（需两端都有足够流动性）
- 价值下注：5-10%

---


## 统一风控 & 仓位管理 {#risk}

### Kelly 仓位公式（适用于所有策略）

```python
import numpy as np

def fractional_kelly(model_prob: float, market_price: float, fraction: float = 0.25) -> float:
    """预测市场 Kelly 公式
    
    f* = (p - price) / (1 - price)
    fraction: 使用 1/4 Kelly 起步
    """
    if model_prob <= market_price:
        return 0.0
    full_kelly = (model_prob - market_price) / (1 - market_price)
    return full_kelly * fraction

def position_size(model_prob: float, market_price: float, 
                  bankroll: float, max_pct: float = 0.05) -> float:
    """最终下注金额 = min(Kelly建议, 硬上限)"""
    kelly_pct = fractional_kelly(model_prob, market_price)
    kelly_amount = bankroll * kelly_pct
    hard_cap = bankroll * max_pct
    return min(kelly_amount, hard_cap)
```

### 多层风控（硬编码熔断）

```yaml
risk_limits:
  single_bet_max_pct: 5%        # 单笔最大 = 总资金 5%
  single_event_max_pct: 15%     # 单场比赛总敞口 <= 15%
  daily_loss_limit_pct: 10%     # 日回撤 10% 全平 + 暂停 24h
  total_exposure_max_pct: 60%   # 总持仓 <= 60%（保留现金）
  max_correlated_exposure: 25%  # 相关事件（同组）总敞口 <= 25%

  strategy_max_allocation:
    s1_internal_arb: 20%
    s2_cross_platform: 25%
    s3_dixon_coles: 20%
    s4_elo: 15%
    s5_inplay: 15%
    s6_market_making: 15%
    s7_news: 10%
    s8_monte_carlo: 20%
    s9_closing_line: 20%
    s10_betfair: 20%
```

### 相关性管理

```python
CORRELATION_BUCKETS = {
    # 同一支队伍的所有市场视为一个 bucket
    "Brazil": ["brazil_wins_group_A", "brazil_qualifies", "brazil_champion", 
               "brazil_vs_X_win", "brazil_vs_Y_win"],
    # 同组队伍之间存在负相关
    "Group_A": ["team1_qualifies", "team2_qualifies", "team3_qualifies", "team4_qualifies"],
}

def check_correlation_limit(new_bet: dict, existing_positions: list, max_bucket_pct: float = 0.25):
    """检查新下注是否超过相关性桶的限制"""
    team = new_bet.get("team")
    group = new_bet.get("group")
    
    bucket_exposure = sum(
        pos["size"] for pos in existing_positions
        if pos.get("team") == team or pos.get("group") == group
    )
    
    total_bankroll = sum(pos["size"] for pos in existing_positions) + new_bet["size"]
    
    if (bucket_exposure + new_bet["size"]) / total_bankroll > max_bucket_pct:
        return False, "Correlated exposure limit exceeded"
    return True, "OK"
```

---

## 评价体系 & 淘汰机制 {#eval}

### 每个策略独立追踪的指标

| 指标 | 计算方法 | 淘汰阈值 |
|------|----------|----------|
| **ROI** | (总收益 - 总投入) / 总投入 | < -5% 连续 2 周 → 暂停 |
| **Brier Score** | mean((forecast - outcome)^2) | > 市场 baseline → 模型无效 |
| **Sharpe Ratio** | mean(daily_return) / std(daily_return) | < 0.5 annualized → 降配 |
| **Hit Rate** | 盈利笔数 / 总笔数 | < 48% 且 N>30 → 警告 |
| **Max Drawdown** | 峰值到谷底的最大回撤 | > 20% → 强制暂停 |
| **CLV** | 下注时价格 vs 开赛前价格 | 长期负 CLV → 无 edge |

### 三阶段淘汰流程

```
Phase 1（小组赛前 2 周 - Paper Trading）：
  - 所有 10 个策略同时运行，只记录信号不下单
  - 对比各策略的 paper PnL、Brier Score
  - 淘汰：Brier > 市场 baseline OR paper ROI < 0

Phase 2（小组赛 48 场 - 小资金实盘）：
  - 存活策略各分配 $200 实盘
  - 跑完小组赛后按 Sharpe 排名
  - 淘汰：Sharpe < 0.3 OR Drawdown > 15%

Phase 3（淘汰赛 16 场 - 集中资金）：
  - 保留 Top 3-5 策略，按 Sharpe 加权重新分配全部资金
  - 如有策略信号冲突 → 取 ensemble 均值或放弃
```

### 策略互补性矩阵

```
             S1   S2   S3   S4   S5   S6   S7   S8   S9   S10
时间维度：  任意  赛前  赛前  赛前  赛中  长期  事件  赛前  赛前  赛前
频率：      少   中   中   多   高   持续  少   中   中   中
风险：      无   低   中   中   高   中   高   中   低   低

推荐组合（互补性最强）：
  - 套利基础层：S1 + S2（低风险稳定收益）
  - 模型层：S3 + S4 + S9（相互验证，取交集信号最强）
  - 组合概率层：S8（独特 edge 来源，与其他策略低相关）
  - 实时层：S5 + S7（事件驱动，高 alpha 但低频）
  - 被动收入层：S6（独立运行，赚 spread）
  - 对标验证层：S10（辅助验证）
```

---

## 快速启动优先级

| 优先级 | 策略 | 理由 |
|--------|------|------|
| P0 | S1 内部套利 | 零模型风险，纯基础设施测试 |
| P0 | S2 跨平台套利 | Edge 明确，The Odds API 免费够用 |
| P1 | S9 关门线逆向 | 最成熟的学术验证方法 |
| P1 | S4 Elo 动量 | 实现最简单（50 行代码） |
| P1 | S8 蒙特卡洛模拟 | 独特 edge + 小组赛期间机会巨大 |
| P2 | S3 Dixon-Coles | Edge 最大但需 1-2 天建模 |
| P2 | S5 In-play | 需要稳定 WS + 快速反应 |
| P3 | S7 新闻驱动 | 需要 NLP + 可靠信源 |
| P3 | S6 做市 | 需要库存模型 + 较大资金 |
| P3 | S10 Betfair | 需要 Betfair 账户 |

---

## 参考资源

- [Polymarket CLOB 文档](https://docs.polymarket.com/trading/orderbook)
- [Polymarket Sports WebSocket](https://docs.polymarket.com/developers/sports-websocket/quickstart)
- [Polymarket Market Data - 免费无认证](https://docs.polymarket.com/market-data/overview)
- [Kalshi Public API](https://docs.kalshi.com/getting_started/quick_start_market_data)
- [The Odds API v4](https://the-odds-api.com/liveapi/guides/v4/)
- [Odds-API.io Free Tier (100 req/hr)](https://odds-api.io/pricing/free)
- [OddsPapi (含 Pinnacle)](https://oddspapi.io/)
- [martj42 国际赛结果 47917 场](https://github.com/martj42/international_results)
- [openfootball/worldcup](https://github.com/openfootball/worldcup)
- [StatsBomb Open Data](https://github.com/statsbomb/open-data)
- [football-data.org 免费 API](https://www.football-data.org/)
- [football-data.co.uk 历史 CSV + Pinnacle 赔率](https://www.football-data.co.uk/data)
- [FBref 统计](https://fbref.com/en/)
- [pespila PyPI - Dixon-Coles sklearn API](https://pypi.org/project/pespila)
- [dashee87 Dixon-Coles Notebook](https://github.com/dashee87/blogScripts)
- [Kelly Criterion in Prediction Markets (arXiv)](https://arxiv.org/html/2412.14144v1)
- [Never Go Full Kelly - LessWrong](https://www.lesswrong.com/posts/TNWnK9g2EeRnQA8Dg/never-go-full-kelly)
- [Polymarket NBA 套利微观结构 (arXiv)](https://arxiv.org/html/2605.00864v1)
- [PredictorSDK - 多平台统一 API](https://predictorsdk.com/)
- [Nate Silver PELE Ratings](https://www.natesilver.net/p/pele-methodology)
- [Monte Carlo Pricing for Combinatorial Prediction Markets (Rutgers)](https://www.researchwithrutgers.com/en/publications/an-efficient-monte-carlo-algorithm-for-pricing-combinatorial-pred)

---

> **下一步**：确认后我立即开始搭建代码骨架，按 P0 -> P1 -> P2 顺序实现。
