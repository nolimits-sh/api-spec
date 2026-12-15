# NOLIMITS model measurements

Latest run: Week 51, 2026. Median of 3 requests per model with the same coding prompt, measured from a single server.
Numbers vary with load and network; treat them as a weekly snapshot, not a guarantee.

| Model | Total time (s) | Output tokens | Tokens per second |
|---|---|---|---|
| `nolimits-fast` | 3.3 | 474 | 146.8 |
| `nolimits-unrestricted` | 5.0 | 782 | 164.7 |
| `nolimits-code` | 3.3 | 118 | 32.2 |
| `nolimits-ultra` | 6.9 | 600 | 87.5 |

Prompt: "Write a Python function that checks whether a string is a valid IPv4 address, with three test cases."

Run the same models with your own key: [nolimits.sh](https://nolimits.sh/?utm_source=github&utm_medium=benchmark&utm_campaign=weekly)
