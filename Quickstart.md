# Quickstart for BqInsights Desktop

BqInsights Desktop groups a folder of biometric images into clusters by quality, so you can see where a dataset is strong, where it's weak, and which images are unusual. In this guide, you'll load a folder of face images, run a quality analysis, and read the clusters it produces.

![Animated walkthrough of BqInsights Desktop, from opening a folder to viewing labelled clusters](openbq-desktop/assets/quick-start/walkthrough.gif)

> **Privacy:** face thumbnails in this guide have their eyes covered with a black bar.

## In this article

- [Introduction](#introduction)
- [Prerequisites](#prerequisites)
- [Loading your images](#loading-your-images)
- [Running an analysis](#running-an-analysis)
- [Reading the results](#reading-the-results)
- [Summarising and naming clusters](#summarising-and-naming-clusters)
- [Looking inside a cluster](#looking-inside-a-cluster)
- [Next steps](#next-steps)

## Introduction

BqInsights Desktop scores every image in a folder with a quality algorithm, such as OFIQ or BIQT, then places images with similar quality close together on a map. Groups of similar images become clusters, and images that don't fit any group are marked as outliers.

## Prerequisites

- A folder of images of a single biometric type, for example only face photos.
- Docker and Ollama running on your computer. BqInsights Desktop checks both when it starts.

## Loading your images

1. Open BqInsights Desktop. The home screen shows:

   ![Screenshot of the BqInsights Desktop home screen with four numbered callouts: 1 Open Directory, 2 Settings, 3 Help, 4 Docker and Ollama status.](openbq-desktop/assets/quick-start/01-home.png)

   1. **Open Directory:** loads a folder of images.
   2. **Settings:** app preferences.
   3. **Help:** documentation and support.
   4. **Service status:** shows whether Docker and Ollama are running.

2. Check the service status (callout 4). Docker and Ollama should both show ✓. If one doesn't, start it, then click ↻ to check again. Ollama powers the AI summary and cluster labels.
3. Click **Open Directory** (callout 1).
4. Select the folder that holds your images, then click **Open**.

   ![Screenshot of the folder picker. The "Images copy" folder and the Open button are outlined in red.](openbq-desktop/assets/quick-start/02-select-folder.png)

## Running an analysis

1. Under **Biometric Modality**, choose the type of image, for example `Face`.
2. Under **Quality Algorithm**, choose the engine that scores each image, for example `OFIQ` or `BIQT`.
3. Check that the file count, for example `100 files selected`, shows the number of relevant files in the folder.
4. Click **Start Analysis**.

   ![Screenshot of the analysis settings. Biometric Modality, Quality Algorithm, the file count and Start Analysis are outlined in red and numbered 1 to 4.](openbq-desktop/assets/quick-start/03-configure.png)

While the analysis runs, the logo animates. To stop it, click **Cancel**.

**Advanced Settings (DBSCAN)** are optional. You can skip them and come back later.

![Screenshot of the expanded Advanced Settings (DBSCAN) panel, labelled as optional.](openbq-desktop/assets/quick-start/04-advanced-optional.png)

## Reading the results

When the analysis finishes, each image appears as a dot on the map. Images with similar quality sit close together.

![Screenshot of the results screen. Three clusters are circled and labelled Cluster 0, 1 and 2, outliers are ringed in white, and five controls are outlined in red and numbered.](openbq-desktop/assets/quick-start/05-results.png)

- **Coloured circles** show clusters: groups of images with similar quality characteristics.
- **Grey dots** are outliers: images that don't fit any group.

Use the numbered controls to explore:

1. Under **Cluster Sensitivity**, choose *Balanced*, or make it stricter or looser, then click **Apply** to regroup. You don't need to re-run the analysis.
2. Use **Color by** to recolour the dots by a different attribute.
3. In the cluster list, check the size and share of each cluster.
4. Click **AI Summary** for a plain-language report on the dataset.
5. Click **AI Label Clusters** to give each cluster a descriptive name.

To inspect an individual image, select its dot on the map.

## Summarising and naming clusters

1. Click **AI Summary**. BqInsights Desktop writes an overview of quality issues per cluster, such as low sharpness or poor illumination.
2. To save the report as a PDF, click **Export PDF**.

   ![Screenshot of the AI Analysis panel showing a generated summary. AI Summary and Export PDF are outlined in red and numbered 1 and 2.](openbq-desktop/assets/quick-start/06-ai-summary.png)

3. Click **AI Label Clusters**. The cluster names change from "Cluster 0, 1, 2" to descriptive names.

   ![Animation showing the cluster list before and after clicking AI Label Clusters.](openbq-desktop/assets/quick-start/ai-labels.gif)

   ![Screenshot of the cluster list after labelling, with each cluster showing its AI-generated name.](openbq-desktop/assets/quick-start/07-ai-labels.png)

## Looking inside a cluster

1. In the cluster list, click **▼** next to a cluster to expand it.

   ![Screenshot of three expanded clusters. On the first cluster, the card, sample images and key metrics are outlined in red and numbered 1 to 3.](openbq-desktop/assets/quick-start/08-cluster-details.png)

2. Review the cluster card. It shows the AI name, the cluster size and its share of the dataset.
3. Look at the sample images to see what the group looks like.
4. Read the key metrics: the measures that set this cluster apart. Each line reads `cluster average vs dataset average`, for example `Sharpness %: 29.47 vs 82.26`.

For example, the three clusters above can be read like this:

| Cluster | What stands out | Meaning |
|---|---|---|
| Expression Neutrality Significantly Low | Expression neutrality 17% vs 52% | Images are sharp, but people are smiling or showing expressions |
| Neutral Expression Quality High | Expression neutrality 95%, quality score 71% vs 57% | Could be your best images: neutral faces, closed mouths |
| Eye Distance & Sharpness – Significant Issues | Sharpness 29% vs 82%, luminance 36% vs 73% | Blurry, dark or badly framed images to recapture or remove |

## Next steps

You've loaded a dataset, run a quality analysis, and read its clusters. From here, you can:

- **Compare algorithms:** run the same folder with OFIQ and then BIQT to see how the clusters change.
- **Share findings:** export the AI summary as a PDF for your team.
- **Analyse the raw data:** choose **File → Export Analysis Bundle**. The bundle includes `data.csv`, which holds the per-image quality scores that the clusters are built from. Open it in Excel, Python or any other tool to run your own analysis.
- **Get help:** use **Support or Issues** in the bottom-left corner of the app, or visit [openbq.io](https://openbq.io).



## 📊 Data Attribution & Sources

This document relies on third-party datasets. Below is the attribution and provenance information for all data used in creating this document.

| Dataset Name | Source / Provider | Version / Date | Modifications |
| :--- | :--- | :--- | :--- |
| **Human Faces Dataset** | [Kaustubh Dhote (Kaggle)](https://www.kaggle.com/datasets/kaustubhdhote/human-faces-dataset) | v1 (2024) | None |
| **GFIQA-20k** (Generic Face Image Quality Assessment) | [Su, S., Lin, H., Hosu, V., Wiedemann, O., Sun, J., Zhu, Y., Liu, H., Zhang, Y., Saupe, D. — University of Konstanz MMSP](https://database.mmsp-kn.de/gfiqa-20k-database.html) | 2023 | Subset of the validation split |

### Detailed Citations & Provenance

#### 1. Human Faces Dataset
* **Original Source:** [kaggle.com/datasets/kaustubhdhote/human-faces-dataset](https://www.kaggle.com/datasets/kaustubhdhote/human-faces-dataset)
* **Author / Maintainer:** Kaustubh Dhote
* **Description:** Approximately 9.6k face images: about 5k real and about 4.6k AI-generated.
* **Citation:**
  > Dhote, K. (2024). *Human Faces Dataset* (Version 1) [Data set]. Kaggle. https://www.kaggle.com/datasets/kaustubhdhote/human-faces-dataset
* **Summary of Changes:** Used raw without modification.

#### 2. GFIQA-20k
* **Original Source:** [database.mmsp-kn.de/gfiqa-20k-database.html](https://database.mmsp-kn.de/gfiqa-20k-database.html)
* **Author / Maintainer:** Shaolin Su, Hanhe Lin, Vlad Hosu, Oliver Wiedemann, Jinqiu Sun, Yu Zhu, Hantao Liu, Yanning Zhang, Dietmar Saupe (University of Konstanz, University of Dundee, Northwestern Polytechnical University, Cardiff University)
* **Description:** 20,000 in-the-wild face images (512×512) sourced from YFCC100M, each annotated with a Mean Opinion Score (MOS) for perceptual quality.
* **Citation:**
  > Su, S., Lin, H., Hosu, V., Wiedemann, O., Sun, J., Zhu, Y., Liu, H., Zhang, Y., & Saupe, D. (2023). Going the extra mile in face image quality assessment: A novel database and model. *IEEE Transactions on Multimedia*. https://arxiv.org/abs/2207.04904
* **Summary of Changes:** From the 2,000-image validation split, 100 images were selected: 70 with MOS above 0.6 and 30 with MOS below 0.2. Image content was not altered.

> **Note:** Each dataset remains subject to the terms set by its original provider. Refer to the source links above before reuse.

---

[Back to top](#quickstart-for-bqinsights-desktop)
