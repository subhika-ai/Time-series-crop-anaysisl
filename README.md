# Time-Series Crop Growth Analysis

A computer-vision pipeline that turns a sequence of crop images into structured growth metrics over time. Each image is reduced to interpretable vegetation features, and changes between consecutive images are classified into growth trends with plain-language insights.

## How it works

1. **Feature extraction** (`src/feature_extraction.py`) — for each image in `data/`, computes:
   - **green ratio** — the share of pixels that fall in the vegetation-green range, and
   - **brightness** — mean image brightness, normalised to 0–1.

   Results are written to `outputs/crop_metrics.csv`, converting unstructured images into a clean tabular time series.
2. **Trend analysis** (`src/trend_analysis.py`) — compares green ratio between consecutive images and labels each step **Healthy**, **Stable**, or **Critical**, with a short insight (for example, flagging declining growth as possible stress or disease). Output: `outputs/crop_metrics_trend.csv`.
3. **Standalone analysis** (`src/crop_analysis.py`) — an alternative single-script version that uses HSV colour-space thresholding for green detection and prints metrics and trend classifications directly.

## Tech stack

- Python
- OpenCV (image loading, colour-space conversion, thresholding)
- NumPy, pandas, Matplotlib

## Setup and run

```bash
pip install -r requirements.txt
cd src
python feature_extraction.py
python trend_analysis.py
```

Scripts use paths relative to `src/` (`../data`, `../outputs`), so run them from inside that folder. To analyse your own sequence, replace the images in `data/` with sequentially named photos of the same crop.

## Project structure

```
data/                       # Sequential crop images (growth-1.jpg … growth-4.jpg)
src/
  feature_extraction.py     # Images → crop_metrics.csv
  trend_analysis.py         # Metrics → trend labels and insights
  crop_analysis.py          # Standalone HSV-based analysis
outputs/
  crop_metrics.csv
  crop_metrics_trend.csv
requirements.txt
```

## Notes

The emphasis is on transparent feature engineering rather than black-box modelling: every number in the output CSV can be traced back to a simple, explainable image measurement, which makes the results easy to validate and a good foundation for later ML or dashboard work.

---

**Author:** Subhika S — [GitHub](https://github.com/subhika-ai) · [Portfolio](https://subhika-ai.github.io/)
