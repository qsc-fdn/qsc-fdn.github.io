# QSC Website

Marketing and technical website for **QSC (Quantum Safe Coin)**, a
quantum-resistant Layer 1 blockchain.

## Pages

- `index.html` — overview, signature tiers, consensus, tokenomics, roadmap
- `technology.html` — architecture, finality, P2P encryption, benchmarks, quick start
- `about.html` — mission, principles, stewardship, team
- `contact.html` — foundation contact details

## Stack

Static HTML, CSS and vanilla JavaScript. No build step. Served directly by
GitHub Pages from the `main` branch.

## Local preview

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Content source

Protocol details are based on the
[QSC Node](https://github.com/qsc-fdn/QSC-Node) documentation and changelog.
