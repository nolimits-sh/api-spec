# NOLIMITS model measurements

Latest run: Week 52, 2026. Median of 3 requests per model with the same coding prompt, measured from a single server.
Numbers vary with load and network; treat them as a weekly snapshot, not a guarantee.

| Model | Total time (s) | Output tokens | Tokens per second |
|---|---|---|---|
| `nolimits-fast` | 3.2 | 484 | 150.5 |
| `nolimits-unrestricted` | 3.2 | 503 | 138.2 |
| `nolimits-code` | 3.6 | 139 | 38.9 |
| `nolimits-ultra` | 7.0 | 600 | 85.6 |

Prompt: "Write a Python function that checks whether a string is a valid IPv4 address, with three test cases."

Run the same models with your own key: [nolimits.sh](https://nolimits.sh/?utm_source=github&utm_medium=benchmark&utm_campaign=weekly)
