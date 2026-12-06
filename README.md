# ARKTOS

**Arctic Risk Assessment System**
Team project · Presented at ÜYEK 2026 (May 2026)

ARKTOS is a probabilistic model of navigation risk in polar waters. It rebuilds the IMO POLARIS sea ice framework so that
risk is reported as a probability distribution instead of a single number.

> **Repository status.** This repository currently holds the project description and license only. The model code and
> data pipeline are not published here yet. The live demo and the full report are linked below.

## The problem

IMO POLARIS rates a ship's operating risk in ice by adding up fixed scores for each ice type in a region. That gives one
number per situation and hides how uncertain the ice conditions really are. ARKTOS keeps that uncertainty by treating
ice conditions as distributions and propagating them through the risk calculation.

## What the model does

- **Fuzzy set classification** of ice conditions, so a cell can belong partly to more than one ice class.
- **Breaking resistance physics** (Lindqvist) for the force a ship needs to break through the ice.
- **Monte Carlo simulation** that turns the uncertain inputs into a distribution of risk.
- **Reanalysis data:** PIOMAS v2 sea ice thickness (1980–2025) and ERA5 weather data.

## Validation

The model was validated against the January 2021 Northern Sea Route besetting incident.

## Links

- Live demo: <https://arktos.quasacode.com>
- Report (ÜYEK 2026): [`uyek2026rapor.pdf`](https://github.com/kaanilker/kaanilker.r/blob/main/site/pdf/uyek2026rapor.pdf)
- Project page: <https://kaanilker.github.io/kaanilker.r/>

## Built with

Python, fuzzy logic, Monte Carlo simulation, PIOMAS v2 and ERA5 data.

## License

GPL-2.0. See [`LICENSE`](LICENSE).
