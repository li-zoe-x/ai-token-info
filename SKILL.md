---
name: okx-dex-token-basic-info
description: >
  Fetch token basic info (name, symbol, logo, decimals, tags) from OKX DEX Market API (v6).
  Use this skill when a user wants to:
  1. Get name, symbol, logo URL and decimals for one or more tokens on supported chains
  2. Batch query token metadata (up to 100 tokens per request) for UIs or indexing
  3. Check community-recognized tag for tokens
  Core value: Correct authenticated POST with JSON body, HMAC-SHA256 signing including body in prehash.
version: 1.0.0
allowed_tools: [bash_tool, create_file, str_replace, view]
required_context: [api_key, secret_key, passphrase]
license: MIT
author: Claude Assistant
tags: [defi, dex, okx, market, token, web3, metadata, evm, solana, batch]
---

# OKX DEX Market Token Basic Info API Skill

## Overview

This skill generates production-ready code for fetching **token basic info** from the **OKX DEX Market API v6** endpoint `/api/v6/dex/market/token/basic-info`. The API returns name, symbol, logo URL, decimals and tag info for one or more tokens. It is a **batch endpoint**: send a list of `(chainIndex, tokenContractAddress)` and receive a list of basic info objects.

**Key capabilities:**
- Authenticated **POST** requests with HMAC-SHA256 signing (prehash includes request body)
- **Batch support**: 1–100 tokens per request
- Multi-chain support (Ethereum, BSC, Polygon, Arbitrum, Base, Solana, etc.)
- Response: `tokenName`, `tokenSymbol`, `tokenLogoUrl`, `decimal`, `tagList` (e.g. `communityRecognized`)

## Prerequisites

### Required Credentials
- `OKX_ACCESS_KEY` — API key
- `OKX_SECRET_KEY` — Secret key for HMAC signing
- `OKX_PASSPHRASE` — Account passphrase

### Environment
- **Python**: `requests`, `hmac`, `hashlib`, `base64`, `datetime`, `json` (stdlib except `requests`)
- **Node.js**: `axios` or `node-fetch`, built-in `crypto`

### API Endpoint
```
POST https://web3.okx.com/api/v6/dex/market/token/basic-info
```

## Workflow

### Step 1: Validate User Input

1. **Request body** — JSON array of 1–100 objects. Each object:
   - `chainIndex` (String, required): Chain ID, e.g. `"1"` = Ethereum, `"56"` = BSC.
   - `tokenContractAddress` (String, required): Token contract address.
     - **EVM**: 42-char hex **lowercase** (e.g. `0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48`).
     - **Native token**: `0xeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeee`.
     - Solana: base58 address.

2. **Batch size** — 1–100 (inclusive). Empty or >100 returns param error.

### Step 2: Construct Authentication Headers (POST)

Same as other OKX DEX Market POST endpoints: **body is part of the prehash**.

**Headers:**
```
Content-Type: application/json
OK-ACCESS-KEY: <api_key>
OK-ACCESS-SIGN: <hmac_signature>
OK-ACCESS-PASSPHRASE: <passphrase>
OK-ACCESS-TIMESTAMP: <iso8601_timestamp>
```

**Signing algorithm (POST):**
```
timestamp = ISO 8601 UTC (e.g. "2025-01-15T12:00:00.000Z")
request_path = "/api/v6/dex/market/token/basic-info"
body = exact JSON string to be sent (e.g. '[{"chainIndex":"1","tokenContractAddress":"0x..."}]'
prehash = timestamp + "POST" + request_path + body
signature = Base64(HMAC-SHA256(secret_key, prehash))
```

**CRITICAL:** Use the **same** body string for signing and for the request body (canonical JSON, no extra spaces).

### Step 3: Send Request and Parse Response

**Request body example:**
```json
[
  { "chainIndex": "1", "tokenContractAddress": "0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48" },
  { "chainIndex": "56", "tokenContractAddress": "0x382bb369d343125bfb2117af9c149795c6c65c50" }
]
```

**Success response structure:**
```json
{
  "code": "0",
  "data": [
    {
      "chainIndex": "1",
      "tokenContractAddress": "0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48",
      "tokenName": "USD Coin",
      "tokenSymbol": "USDC",
      "tokenLogoUrl": "https://...",
      "decimal": "6",
      "tagList": {
        "communityRecognized": true
      }
    }
  ],
  "msg": ""
}
```

**Response fields:**
- `code`: `"0"` = success; non-zero = error (see `msg`).
- `data`: Array of basic info objects (order may match request).
- `chainIndex`, `tokenContractAddress`: Echo of request.
- `tokenName`: Full token name.
- `tokenSymbol`: Symbol (e.g. USDC, ETH).
- `tokenLogoUrl`: Logo image URL (may be null/empty).
- `decimal`: Token decimals as string (e.g. `"18"`, `"6"`).
- `tagList`: Object; `communityRecognized` (boolean) indicates community recognition.

### Step 4: Format Output for User

- Use `decimal` as string or parse to int for amount calculations.
- Handle null/empty `tokenLogoUrl` in UI.
- If `code !== "0"`, surface `msg` and do not treat as success.

## Best Practices

### Security
- Never hardcode credentials; use environment variables.
- Never log secret key or signature.
- Validate `tokenContractAddress` format before sending.

### POST body and signing
- Use **identical** JSON string for signing and request body.
- Python: `json.dumps(payload, separators=(',', ':'), sort_keys=True)` for deterministic output.

### Error handling
- Check `response["code"] == "0"` before using `data`.
- Empty list or >100 items returns param error.
- HTTP 401 = auth failure (check prehash: timestamp + "POST" + path + body).

## Examples

### Example 1: Python — Batch get token basic info

```python
import os
import json
import hmac
import hashlib
import base64
import requests
from datetime import datetime, timezone

API_KEY = os.environ["OKX_ACCESS_KEY"]
SECRET_KEY = os.environ["OKX_SECRET_KEY"]
PASSPHRASE = os.environ["OKX_PASSPHRASE"]
BASE_URL = "https://web3.okx.com"
PATH = "/api/v6/dex/market/token/basic-info"

def get_token_basic_info(token_param_list):
    if not token_param_list or len(token_param_list) > 100:
        raise ValueError("token_param_list must have 1–100 items")
    body = json.dumps(token_param_list, separators=(',', ':'), sort_keys=True)
    timestamp = datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%S.%f")[:-3] + "Z"
    prehash = timestamp + "POST" + PATH + body
    signature = base64.b64encode(
        hmac.new(SECRET_KEY.encode(), prehash.encode(), hashlib.sha256).digest()
    ).decode()
    headers = {
        "Content-Type": "application/json",
        "OK-ACCESS-KEY": API_KEY,
        "OK-ACCESS-SIGN": signature,
        "OK-ACCESS-PASSPHRASE": PASSPHRASE,
        "OK-ACCESS-TIMESTAMP": timestamp,
    }
    resp = requests.post(BASE_URL + PATH, headers=headers, data=body, timeout=30)
    resp.raise_for_status()
    data = resp.json()
    if data.get("code") != "0":
        raise Exception(f"OKX API error: {data.get('msg', 'Unknown')}")
    return data.get("data", [])

payload = [{"chainIndex": "1", "tokenContractAddress": "0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48"}]
for t in get_token_basic_info(payload):
    print(t["tokenSymbol"], t["tokenName"], t.get("decimal"))
```

### Example 2: Node.js — POST with body in prehash

```javascript
const crypto = require("crypto");
const https = require("https");

const API_KEY = process.env.OKX_ACCESS_KEY;
const SECRET_KEY = process.env.OKX_SECRET_KEY;
const PASSPHRASE = process.env.OKX_PASSPHRASE;
const BASE = "https://web3.okx.com";
const PATH = "/api/v6/dex/market/token/basic-info";

function getTokenBasicInfo(tokenParamList) {
  const body = JSON.stringify(tokenParamList);
  const timestamp = new Date().toISOString();
  const prehash = timestamp + "POST" + PATH + body;
  const signature = crypto.createHmac("sha256", SECRET_KEY).update(prehash).digest("base64");
  const options = {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "OK-ACCESS-KEY": API_KEY,
      "OK-ACCESS-SIGN": signature,
      "OK-ACCESS-PASSPHRASE": PASSPHRASE,
      "OK-ACCESS-TIMESTAMP": timestamp,
    },
  };
  return new Promise((resolve, reject) => {
    const req = https.request(BASE + PATH, options, (res) => {
      let data = "";
      res.on("data", (chunk) => (data += chunk));
      res.on("end", () => {
        const json = JSON.parse(data);
        if (json.code !== "0") reject(new Error(json.msg || "API error"));
        else resolve(json.data || []);
      });
    });
    req.on("error", reject);
    req.write(body);
    req.end();
  });
}
```

## Troubleshooting

| Problem | Cause | Solution |
|--------|-------|----------|
| 401 Unauthorized | Signature mismatch | prehash = timestamp + "POST" + path + **exact body**; credentials strip(). |
| tokenParamList param error | Empty or >100 items | Send array with 1–100 elements. |
| Invalid token address | Wrong format | EVM: 42-char hex lowercase; native: 0xeee...eee. |
| code non-zero | API / param error | Read `msg`; check chain and address. |
| Missing item in data | Token not found / unsupported | API may omit entries for unknown tokens. |

## Reference: Common Chain IDs

| Chain     | chainIndex |
|----------|------------|
| Ethereum | 1          |
| BSC      | 56         |
| Polygon  | 137        |
| Arbitrum | 42161      |
| Base     | 8453       |
| Solana   | 501        |
| Unichain | 130        |

## Reference: Request/Response Summary

| Item | Description |
|------|-------------|
| Method | POST |
| URL | `https://web3.okx.com/api/v6/dex/market/token/basic-info` |
| Body | JSON array of `{ "chainIndex": string, "tokenContractAddress": string }`, length 1–100 |
| Success code | `"0"` |
| data[] | `chainIndex`, `tokenContractAddress`, `tokenName`, `tokenSymbol`, `tokenLogoUrl`, `decimal`, `tagList` (e.g. `communityRecognized`) |
