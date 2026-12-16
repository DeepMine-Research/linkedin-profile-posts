# LinkedIn Profile Posts

Collect posts from public LinkedIn member profiles by profile URL or public identifier. The examples call the hosted [Apify Actor](https://apify.com/deepmine/linkedin-profile-posts) and return its default dataset as JSON.

<!-- price-sync: actor=deepmine/linkedin-profile-posts -->
> **All-in price, checked December 15, 2026:** [LinkedIn Profile Posts Scraper](https://apify.com/deepmine/linkedin-profile-posts) costs $0.66 on Free and $0.49 on Business per 1,000 posts, each post charged once per run, with no start fee.
>
> **Running 100k+ rows a month?** Email [enterprise@preternix.com](mailto:enterprise@preternix.com) for a free 1,000-row side-by-side test and a Business plan cost projection.

## Copy-paste quickstart

Each snippet runs [LinkedIn Profile Posts Scraper](https://apify.com/deepmine/linkedin-profile-posts) by its permanent Actor ID, `yqnGZAgX5axjxbDse`, which stays the same even if the Actor is renamed. `maxTotalChargeUsd` stops the run at $0.05, well above what this small test costs at the price above.

Copy your `APIFY_TOKEN` from the [Apify integrations settings](https://console.apify.com/settings/integrations) first.

**Python** (`pip install "apify-client>=3"`)

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("yqnGZAgX5axjxbDse").call(  # LinkedIn Profile Posts Scraper
    run_input={
        "profileUrls": ["https://www.linkedin.com/in/neilkpatel"],
        "maxPosts": 5,
        "postedLimit": "any",
        "includeReposts": False,
    },
    max_total_charge_usd=Decimal("0.05"),
)
for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item)
```

**Node.js or TypeScript** (`npm install apify-client`, save as `quickstart.mjs` or `quickstart.ts`)

```typescript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('yqnGZAgX5axjxbDse').call( // LinkedIn Profile Posts Scraper
  {
    profileUrls: ['https://www.linkedin.com/in/neilkpatel'],
    maxPosts: 5,
    postedLimit: 'any',
    includeReposts: false,
  },
  { maxTotalChargeUsd: 0.05 },
);
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

**cURL** (waits for the run, then prints the dataset as JSON)

```bash
curl -sS -X POST "https://api.apify.com/v2/acts/yqnGZAgX5axjxbDse/run-sync-get-dataset-items?maxTotalChargeUsd=0.05" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"profileUrls":["https://www.linkedin.com/in/neilkpatel"],"maxPosts":5,"postedLimit":"any","includeReposts":false}'
```

Ready inputs in [examples/presets](examples/presets), each checked against the Actor's input schema on December 15, 2026:

- [`quickstart.json`](examples/presets/quickstart.json): the input above, the 5 newest original posts of one person.
- [`daily-watch.json`](examples/presets/daily-watch.json): posts from the last 24 hours, for a daily schedule.
- [`last-month-originals.json`](examples/presets/last-month-originals.json): original posts from the last month.

The same ID is on the Actor's **API** tab in Apify Console. The name `deepmine/linkedin-profile-posts` works too (`deepmine~linkedin-profile-posts` in REST URLs).

## Quick start

Set `APIFY_TOKEN` in your shell using your [Apify integrations settings](https://console.apify.com/settings/integrations). Run one example from the repository root. Each live invocation starts a separate run and may incur charges.

| Client | Install | Run |
| --- | --- | --- |
| [Python 3.11+](examples/python/run.py) | `python3 -m pip install 'apify-client>=3,<4'` | `python3 examples/python/run.py` |
| [Node.js 20+](examples/node/run.mjs) | `npm install --no-save --package-lock=false apify-client@2` | `node examples/node/run.mjs` |
| [curl 7.55+ and Bash](examples/curl/run.sh) | Use the system curl and Bash | `bash examples/curl/run.sh` |

Use `--dry-run` to print the input without installing the SDK, setting a token, or starting a run. To use your own input, pass its JSON file path as an argument. The SDK examples wait for the run to finish. For runs that could take more than five minutes, use an SDK or the [asynchronous runs API](https://docs.apify.com/api/v2/act-runs-post) instead of the synchronous HTTP request.

## Example input

Get up to five posts from one profile, excluding reposts. See the [Actor input form](https://apify.com/deepmine/linkedin-profile-posts/input-schema) for more options.

```json
{
  "profileUrls": [
    "https://www.linkedin.com/in/neilkpatel"
  ],
  "maxPosts": 5,
  "postedLimit": "any",
  "includeReposts": false
}
```

## Output fields

Selected dataset fields. Availability varies by record and input settings.

| Field | Meaning |
| --- | --- |
| `profileUrl` | Member profile supplied for the lookup |
| `authorName` | Post author when available |
| `postUrl` | Post link when available |
| `text` | Full post text when available |
| `postedDate` | Post publication time when available |
| `isRepost` | Whether the member reposted it |
| `source` | Whether the row came from LinkedIn or a saved archive copy |

## Pricing

Pricing checked on 2026-12-15 UTC. Prices are in USD per 1,000 events. Your Apify plan determines the tier. Check [current pricing](https://apify.com/deepmine/linkedin-profile-posts/pricing) before running at scale.

| Event | FREE | BRONZE | SILVER | GOLD | PLATINUM | DIAMOND | When charged |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Post | $0.66 | $0.59 | $0.55 | $0.49 | $0.49 | $0.49 | One LinkedIn post delivered to the dataset, charged once per run. |

## SDK examples

The [Python](examples/python/run.py) and [Node.js](examples/node/run.mjs) scripts load [the example JSON](examples/input.json) and read the token from `APIFY_TOKEN`. These are the functions they use to start a run and read its dataset.

**Python**

```python
def run_actor(payload, token):
    from apify_client import ApifyClient

    client = ApifyClient(token=token)
    run = client.actor("deepmine/linkedin-profile-posts").call(run_input=payload)
    if run is None or run.status != "SUCCEEDED" or not run.default_dataset_id:
        raise RuntimeError("Actor run did not succeed; check Apify Console.")
    return list(client.dataset(run.default_dataset_id).iterate_items())
```

**Node.js**

```javascript
export async function runActor(payload, token) {
  const { ApifyClient } = await import('apify-client');
  const client = new ApifyClient({ token });
  const run = await client.actor("deepmine/linkedin-profile-posts").call(payload);
  if (run?.status !== 'SUCCEEDED' || !run.defaultDatasetId) {
    throw new Error('Actor run did not succeed; check Apify Console.');
  }
  const dataset = client.dataset(run.defaultDatasetId);
  const records = [];
  for (let offset = 0; ; ) {
    const { items, total } = await dataset.listItems({ offset, limit: 1000 });
    records.push(...items);
    offset += items.length;
    if (items.length === 0 || offset >= total) return records;
  }
}
```

## MCP

Merge [mcp/config.json](mcp/config.json) into your MCP client configuration and replace `YOUR_APIFY_TOKEN` in your local copy. The [Apify MCP server](https://docs.apify.com/mcp) runs via `npx` with Node.js 22 or later.

```json
{
  "mcpServers": {
    "linkedin-profile-posts": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server@0.23.0",
        "--tools",
        "deepmine/linkedin-profile-posts",
        "--no-telemetry-enabled"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

Example prompt: Get up to five posts from Neil Patel’s LinkedIn profile without reposts. Return post links and dates.

## n8n

Import [n8n/workflow.json](n8n/workflow.json). In **Run Actor**, select a Header Auth credential with header name `Authorization` and value `Bearer YOUR_APIFY_TOKEN`, using your own token. Start the manual trigger to run the HTTP Request node and read the dataset.

## FAQ

**Why can older posts show different counts?**  
When `source` is `archive`, the counts are from the saved copy and may differ from current counts.

**Can I preview the input without a run?**  
Yes. Append `--dry-run` to any command in the quick start.

The example code is available under the [MIT License](LICENSE).
