# Technovex (TVX) — Mini Explorer

A single-file, static explorer UI for the TVX chain.
- **No backend**, no secrets. The UI fetches from read-only endpoints **/rpc** (Tendermint) and **/lcd** (Cosmos SDK REST) that you proxy with Nginx.
- Shows height, validators, supply, inflation, governance, recent blocks, **live transactions**, **TPS**, **PoS ratio/APR**, and optional **PoW** metrics (if exposed by LCD).
- Optional wallet balance via Keplr. No private keys or seed phrases are in this repo.

## How it works
The UI (index.html) calls:
- `/rpc/status`, `/rpc/net_info`
- `/lcd/cosmos/...` REST endpoints
- optional: `/lcd/tvx/pow/status` or `/lcd/pow/status` returning `{ hashrate, difficulty, algorithm }`

## Deploy (self-host)
1. Serve these static files at `/tvx` (e.g., `/var/www/explorer/tvx`).
2. Nginx proxies:
   - `/rpc` → `http://127.0.0.1:26657/`
   - `/lcd` → `http://127.0.0.1:1317/`
3. Use the Nginx template in `nginx/explorer.conf.template` and adapt paths.

> This repo intentionally contains **no IPs, API keys, or credentials**.

## License
MIT (see `LICENSE`).
