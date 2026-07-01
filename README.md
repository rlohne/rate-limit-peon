# ⚒️ The Peon Rate Limiter

An interactive, single-page visualizer for **API rate-limiting algorithms** — in the spirit of the classic sorting-algorithm demos, but the axis is *throttle pressure* instead of sortedness.

Every request is a **poke** at a Peon. Each algorithm is fed the **exact same** stream of pokes, so you can watch them react side by side. A happy Peon serves your request (200); a furious one swats it away (429).

## Algorithms

| Algorithm | What it teaches |
|---|---|
| **Token Bucket** | Tolerates bursts (banked tokens), then throttles |
| **Leaky Bucket** | Smooths any input into a constant drain; overflow dropped |
| **Fixed Window** | Simple — but shows the boundary-burst flaw (2× at the edges) |
| **Sliding Window Log** | Exact & fair, no boundary burst — but memory grows with traffic |
| **Sliding Window Counter** | Cheap approximation that smooths the fixed-window jump |
| **Concurrency Limit** | A different axis: caps *simultaneous* in-flight, not rate/sec |

## Controls

- **👉 Poke once** — one request
- **💥 Burst ×10** — ten rapid pokes (where the algorithms visibly diverge)
- **🌊 Flood** — sustained hammering
- **Drip rate** — steady background load, N req/s
- **↺ Reset**

## Running it

No build step, no dependencies. Open `index.html` in a browser — or visit the [live version](https://rlohne.github.io/rate-limit-peon/).

## License

MIT
