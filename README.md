# claude-price-tools

Claude Code plugin for **Korean-friendly product price comparison**. Drop in a product URL or model number, get back a ranked table of the cheapest legitimate sellers across AliExpress KR, Coupang, 11st, Gmarket, Amazon, and eBay.

## Commands

### `/price-compare <URL or product name>`

Identifies the product (via URL fetch when given) and searches multiple regions in parallel. Returns a KRW-ranked comparison table with:

- 가성비 1위 (best value)
- 신뢰성 1위 (most trusted / OEM)
- 피하세요 (listings to skip, with reasons)

Flags suspicious listings — fake capacity claims, no-review sellers, prices that look too good to be true.

**Example**

```
/price-compare https://www.newlaptopaccessory.com/c12p1602-...-p-3309.html
```

```
/price-compare ASUS C12P1602 battery
```

## Install

### Option A — install as a marketplace plugin

```
/plugin marketplace add airforce1226/claude-price-tools
/plugin install claude-price-tools@airforce1226/claude-price-tools
```

### Option B — clone locally

```
git clone https://github.com/airforce1226/claude-price-tools.git ~/.claude/plugins/claude-price-tools
```

Restart Claude Code and `/price-compare` will be available.

## Search scopes

| Region | Sources |
|---|---|
| 한국 직배송 | AliExpress 한국몰 (ko.aliexpress.com) |
| 국내 | Coupang, 11번가, G마켓 |
| 해외 | Amazon, eBay |
| 동일/호환 | Specialty battery & parts retailers, third-party brands (vhbw, Synergy Digital, Cameron Sino, Subtel) |

## Requirements

- Claude Code with `WebFetch` and `WebSearch` enabled
- No external API keys required

## License

MIT
