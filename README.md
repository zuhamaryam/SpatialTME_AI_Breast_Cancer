# SpatialTME AI

A spatial transcriptomics research prototype for exploring breast-cancer tissue microenvironments using 10x Genomics Visium data.

![SpatialTME AI dashboard](assets/interactive-dashboard.webp)

**Project preview:** The dashboard brings together model settings, pipeline status, spatial-region visualization, summary metrics, and marker-gene panels.

---

SpatialTME AI is a research prototype for exploring spatial gene-expression patterns in a human breast-cancer tissue sample using 10x Genomics Visium data.

The project combines gene-expression representations learned by a PyTorch autoencoder with spatial coordinates, then applies K-means clustering to identify spatially organized tissue regions. The included Colab script also contains code for a Flask-based interactive dashboard.

> **Research prototype only:** the clusters and neighbourhood scores are computational outputs. They are not clinically validated tumour annotations, diagnostic results, or treatment recommendations.

## What the project does

The supplied script contains two related workflows:

1. **Notebook-style analysis**
   - Loads the Scanpy Visium sample `V1_Breast_Cancer_Block_A_Section_1`.
   - Performs basic quality-control filtering, normalization, log transformation, and highly-variable-gene selection.
   - Trains a PyTorch autoencoder to learn lower-dimensional gene-expression representations.
   - Combines the learned representations with scaled spatial coordinates.
   - Uses K-means clustering to group tissue spots.
   - Calculates a silhouette score and ranks marker genes by cluster.
   - Saves model artifacts and selected result tables/plots.

2. **Interactive dashboard workflow**
   - The script writes a Flask backend and frontend files into `/content/spatialtme_app`.
   - The backend can run the Visium preprocessing, autoencoder, clustering, neighbourhood-heterogeneity calculation, and marker-gene ranking pipeline.
   - The dashboard code includes spatial cluster, gene-expression, and boundary-score views, along with spot-level information and pipeline controls.

## Repository contents

```text
SpatialTME_GitHub_Package/
├── spatialtme_ai_breast_cancer.py   # Original uploaded source; unchanged
├── README.md                        # Project overview, setup, workflow, and figures
├── requirements.txt                 # Python package dependencies
├── .gitignore                       # Ignores generated data and local artifacts
└── assets/                          # Exported figures and dashboard screenshot
```

## Dataset

The code requests the following public sample through Scanpy:

- **Dataset identifier:** `V1_Breast_Cancer_Block_A_Section_1`
- **Data access:** downloaded by `scanpy.datasets.visium_sge(...)` when the workflow runs.
- **Input type:** 10x Genomics Visium spatial gene-expression data.

The script does not include a local copy of the dataset. A working internet connection is needed when the dataset is first downloaded.

## Environment

The supplied source is a **Google Colab-oriented Python script**, not a clean standalone command-line application. It contains a notebook shell command (`!pip install`) and uses `google.colab.output` to expose the dashboard. It also writes the Flask application files to `/content`, which is a Google Colab path.

### Recommended way to run

1. Open [Google Colab](https://colab.research.google.com/).
2. Create a new notebook.
3. Copy the contents of `spatialtme_ai_breast_cancer.py` into a notebook code cell. The file is a Colab-exported script; the `!pip` line is intended to run inside a notebook cell.
4. Select a runtime. A GPU may accelerate PyTorch training, but the code also contains CPU execution paths.
5. Run the cell and allow the dataset download and package installation to complete.
6. When the dashboard launch cell executes, Colab exposes the Flask app in an embedded output area.

The script itself has **not been edited** as part of this repository package. It has not been converted into a standalone local application or tested end-to-end in this packaging step.

### Dependencies

The dependencies used or imported by the supplied source are listed in `requirements.txt`. Google Colab provides the `google.colab` module; it is not a normal pip dependency for local Python environments.


## Visualization gallery

The following figures and dashboard screenshots were exported from the project's Google Colab run and are included in `assets/`.

### 1. Quality-control histograms

Distributions of total gene counts and the number of genes detected per spatial spot.

![Quality-control histograms](assets/quality-control-histograms.webp)

### 2. Spatial distribution of breast-cancer neighbourhoods

Spatial map showing the distribution of the five predicted clusters across the Visium tissue section.

![Spatial distribution of breast-cancer neighbourhoods](assets/spatial-neighbourhoods.webp)

### 3. Predicted tissue regions

Tissue image overlaid with the predicted spatial cluster labels.

![Predicted tissue regions](assets/predicted-tissue-regions.webp)

### 4. Quality-control violin plots

Violin plots showing the distributions of total counts and detected genes across spots.

![Quality-control violin plots](assets/quality-control-violin-plots.webp)

### 5. Visium tissue map

Tissue image with spatial spots displayed across the sample.

![Visium tissue map](assets/tissue-map.webp)

### 6. Interactive SpatialTME AI dashboard

Dashboard screenshot showing model settings, pipeline status, spatial map, summary metrics, and marker-gene panels.

![SpatialTME AI interactive dashboard](assets/interactive-dashboard.webp)

The screenshots document visual outputs from the supplied run. They are included as project illustrations; they do not independently establish clinical validity or diagnostic performance.

## Method overview

```mermaid
flowchart TD
    A["10x Visium breast-cancer sample"] --> B["Quality control and preprocessing"]
    B --> C["Highly variable gene selection"]
    C --> D["Gene-expression matrix"]
    D --> E["PyTorch autoencoder"]
    E --> F["Latent gene-expression features"]
    B --> G["Spatial coordinates"]
    F --> H["Combine gene and spatial features"]
    G --> H
    H --> I["K-means clustering"]
    I --> J["Spatial regions and cluster summaries"]
    I --> K["Marker-gene ranking"]
    I --> L["Neighbourhood heterogeneity score"]
    J --> M["Interactive Flask dashboard"]
    K --> M
    L --> M
```

## Main analysis settings visible in the dashboard pipeline

The embedded dashboard backend defines these defaults:

| Parameter | Default |
|---|---:|
| Number of clusters | 5 |
| Highly variable genes | 500 |
| Autoencoder latent dimension | 16 |
| Maximum training epochs | 60 |
| Spatial-coordinate weight | 0.5 |

The backend also uses an 80/20 train-validation split, Adam optimization, mean squared reconstruction error, and early stopping.

## Outputs

Depending on which portions of the script are run successfully, the code writes outputs such as:

- `data/breast_cancer_original.h5ad`
- `models/spatialtme_autoencoder.pth`
- `models/gene_scaler.pkl`
- `models/spatial_scaler.pkl`
- `models/kmeans_model.pkl`
- `results/training_loss.png`
- `results/spatial_clusters.png`
- `results/cluster_distribution.png`
- `results/spatial_predictions.csv`
- `results/evaluation_metrics.csv`

These are generated at runtime and are not included in this source-only package.

## Important interpretation notes

- K-means cluster IDs are arbitrary group labels; a cluster number is not a biological cell-type label by itself.
- The silhouette score measures separation in the chosen feature space. It does not establish biological validity.
- The neighbourhood entropy/boundary score is a computational heterogeneity measure implemented in the supplied backend. It should not be interpreted as a clinically established tumour-boundary measurement.
- Marker-gene ranking is exploratory and requires biological interpretation and independent validation.
- Results may vary with package versions, hardware, and runtime conditions.

## Current packaging scope

This package adds documentation and dependency metadata around the uploaded source file. The Python source has been copied without modification. No claims are made that the workflow has been independently reproduced or clinically validated.

## License

No license file was supplied. Add a license only after confirming the project owner's intended reuse and distribution terms.
