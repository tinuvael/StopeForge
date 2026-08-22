# StopeForge

[![Release](https://img.shields.io/github/v/release/Tinuvael/StopeForge?display_name=tag)](https://github.com/Tinuvael/StopeForge/releases/latest)
[![Build](https://github.com/Tinuvael/StopeForge/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/Tinuvael/StopeForge/actions/workflows/build.yml)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Platforms](https://img.shields.io/badge/platform-Windows%20%7C%20macOS-555555)
[![License](https://img.shields.io/github/license/Tinuvael/StopeForge)](LICENSE)

**StopeForge** is an open-source desktop application for empirical open-stope stability assessment using the Mathews–Potvin stability graph.

It calculates stability parameters for stope surfaces, stores project and case-history data, and visualizes results against editable stability boundaries.

## Features

- Stability Number `N = Q' × A × B × C` and hydraulic-radius calculations
- Crown, hanging-wall, footwall, and end-wall assessment
- Stable / unstable / caving classification on an interactive stability graph
- Project → Domain → Surface organization with a calculation log
- Case-history database with filtering and Excel import/export
- Custom stability boundaries for site calibration

## Download

Download the latest packaged version from **[GitHub Releases](https://github.com/Tinuvael/StopeForge/releases/latest)**.

The repository also builds Windows and macOS Intel artifacts through GitHub Actions.

## Run from source

Use Python 3.12:

```bash
python -m pip install -r requirements.txt
python run.py
```

## Engineering note

StopeForge implements published empirical methods as an engineering decision-support tool. Results should be checked against site-specific conditions, applicable design criteria, and professional engineering judgement.

## License

Distributed under the [GNU General Public License v3.0](LICENSE).
