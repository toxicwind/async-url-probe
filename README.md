# ⚡ Async URL Probe

[![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-blue.svg)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)]()

> **High-performance async URL validator with retry, caching, and health checks.**

## Features
- 🚀 100+ concurrent probes via aiohttp
- 🔄 Exponential backoff retry
- 💾 In-memory cache with TTL
- 📊 Latency tracking per endpoint
- ✅ Content-type validation

## Usage

```python
import asyncio
from url_probe import UrlValidator

async def main():
    v = UrlValidator(concurrency=100, timeout=8.0)
    results = await v.validate_batch(["https://example.com"])
    for r in results:
        print(r.url, r.ok, r.latency_ms)

asyncio.run(main())
```
