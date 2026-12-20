# Residential Attack Matrix

**Status: v0.1, early draft (December 2026). Work in progress.**

A home break-in follows the same stages as a network intrusion: recon, getting in, staying in, moving around, and leaving with something. This project maps residential crime against homes to the tactic structure of [MITRE ATT&CK®](https://attack.mitre.org/), and pairs each stage with practical defenses a homeowner or renter can use.

The goal is a shared, open reference that security people, locksmiths, crime prevention officers and homeowners can all use and improve.

![Residential Attack Matrix v0.1](assets/matrix-v0.1.png)

## Why this exists

Cyber security has a common language for attacker behavior. Physical security mostly doesn't, and homes even less so.

- A Lawrence Livermore National Laboratory study looked for an ATT&CK-style framework for physical attacks and found a need for a new one ([OSTI 2229613](https://www.osti.gov/biblio/2229613)). Its focus was critical infrastructure.
- Criminology has modeled crimes as step-by-step "scripts" since Derek Cornish's 1994 paper ([PDF](https://popcenter.asu.edu/sites/default/files/library/CrimePrevention/Volume_03/06_cornish.pdf)).
- This project puts the two side by side for the place most people care about most: their home.

More background is in [SOURCES.md](SOURCES.md).

## What's here

| File | What it holds |
| --- | --- |
| [MATRIX.md](MATRIX.md) | The matrix: tactic, what it looks like at a home, and how to break the chain |
| [SOURCES.md](SOURCES.md) | Related frameworks and research |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to suggest changes |
| `assets/` | Graphics |

## Scope

- **In:** crimes against homes and the people in them: burglary, theft from homes and vehicles at the home, package theft, and the digital access that comes with a house (smart locks, cameras, garage openers, routers).
- **Out (for now):** businesses, critical infrastructure, violent crime against people, and anything that teaches how to defeat a specific product.

This is a defensive reference. Examples stay at the level a homeowner would recognize. No step-by-step attack instructions.

## Roadmap

- [x] v0.1: tactic-level matrix with home examples and defenses
- [ ] Techniques under each tactic, with sources
- [ ] A plain-English homeowner version
- [ ] Machine-readable version (YAML or JSON)
- [ ] Mapping to crime-script stages and to CPTED / deter-detect-delay-respond

## Contributing

Ideas, corrections and sources are welcome. Open an issue or a pull request. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Maintainer

Ryan Veltman, [Silent Sentinel Consulting](https://silentsentinelconsulting.com/), Raleigh, NC. NC licensed locksmith and cybersecurity practitioner.

## License and trademarks

Content is licensed under [CC BY 4.0](LICENSE). Use it, share it, adapt it, with credit.

MITRE ATT&CK® is a registered trademark of The MITRE Corporation. Tactic names are used to show the structure this project follows. This project is not affiliated with or endorsed by MITRE.
