# NOLIMITS model measurements

Latest run: Week 53, 2026. Median of 3 requests per model with the same coding prompt, measured from a single server.
Numbers vary with load and network; treat them as a weekly snapshot, not a guarantee.

| Model | Total time (s) | Output tokens | Tokens per second |
|---|---|---|---|
| `nolimits-fast` | 5.2 | 577 | 111.6 |
| `nolimits-unrestricted` | 3.7 | 523 | 132.0 |
| `nolimits-code` | 3.5 | 123 | 38.6 |
| `nolimits-ultra` | 6.7 | 600 | 89.8 |

Prompt: "Write a Python function that checks whether a string is a valid IPv4 address, with three test cases."

Run the same models with your own key: [nolimits.sh](https://nolimits.sh/?utm_source=github&utm_medium=benchmark&utm_campaign=weekly)
