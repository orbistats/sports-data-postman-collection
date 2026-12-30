![Orbistats Sports Data Postman Collection](assets/banner.svg)

# Sports Data Postman Collection

[Quickstart](#quickstart) · [Requests](#requests) · [Command line](#command-line) · [Security](#security) · [Resources](#resources)

A Postman collection for exploring the [Orbistats Sports Data API](https://orbistats.com/api/sports-data-api.html) without writing code.

## Quickstart
1. [Request access](https://orbistats.com/request-access.html) to get your key and host.
2. In Postman, **Import** both JSON files from `collections/` and `environments/`.
3. Select the **Orbistats** environment and set `ORBISTATS_BASE_URL` (no trailing slash) and `ORBISTATS_API_KEY`.
4. Run **Ping**, then **Feed: first page**.

## Requests
| Request | Path |
| --- | --- |
| Ping | `/api/customer/ping` |
| Feed pages and filters | `/api/customer/provider-data` |
| Stream | `/api/customer/provider-data/stream` |

The key is sent in the `X-Customer-Key` header, set once at collection level. Page requests save `cursor` for the next call. WebSocket is not part of this file: see the [WebSocket Sports Data API](https://orbistats.com/api/websocket-api.html).

## Command line
```bash
npx newman run collections/orbistats.postman_collection.json \
  --folder "Feed: first page" \
  --env-var ORBISTATS_BASE_URL="$ORBISTATS_BASE_URL" \
  --env-var ORBISTATS_API_KEY="$ORBISTATS_API_KEY"
```

## Security
Never commit a filled-in environment file or share a collection export containing your key.

## Resources
- [Orbistats API Documentation](https://docs.orbistats.com/) · [Quickstart](https://docs.orbistats.com/getting-started/quickstart.html)
- [Live Sports Scores API](https://orbistats.com/api/live-scores-api.html)
- [Sports Odds API](https://orbistats.com/api/odds-api.html) · [Pricing](https://orbistats.com/pricing.html)

## License
MIT. Feed data follows [Orbistats data licensing](https://orbistats.com/data-licensing.html).
