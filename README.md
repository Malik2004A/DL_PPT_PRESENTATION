# Inside the Gearbox: Autoencoder-Based Anomaly Detection at Bonfiglioli

Deep Learning (MBTC3202) — Module 6: Autoencoders  
CA2 Group Case-Study Presentation | Academic Year 2026–2027  
Group 11

## Overview

This repository contains the presentation and primary research paper for our case study, **“Inside the Gearbox: How Autoencoders Detect Hidden Anomalies on Bonfiglioli’s Factory Floor.”** The case study examines how autoencoder-based methods can help identify unusual patterns in multivariate sensor time-series data from a gear-cutting process.

The presentation is based primarily on the research paper by Colombi et al., *Embedding Models for Multivariate Time Series Anomaly Detection in Industry 5.0*. The paper evaluates Time2Vec-based and Discrete Wavelet Transform (DWT)-based embedding models, alongside anomaly-detection methods, using a public benchmark and an industrial Bonfiglioli use case.

**Important scope note:** This is an academic case-study presentation of an experimental research study. It does not claim that the evaluated models were deployed in Bonfiglioli's live production environment.

## Repository contents

```text
Inside_the_Gearbox_Repository/
├── README.md
├── presentation/
│   └── Inside_the_Gearbox_Bonfiglioli_Autoencoders.pptx
└── research-paper/
    └── Colombi_et_al_Embedding_Models_for_MTS_Anomaly_Detection.pdf
```

- **Presentation:** The group case-study slide deck.
- **Research paper:** The primary source used to prepare and support the case study.

## Case-study focus

- Industrial context: Bonfiglioli's gear-cutting process at the Forlì plant.
- Machine discussed: Gleason P800 hobbing machine.
- Problem: detecting irregularities in multivariate sensor time-series data while limiting costly false alarms.
- Autoencoder concepts: encoder, latent representation (bottleneck), decoder and reconstruction loss.
- Approaches discussed: conventional convolutional autoencoder baseline, Time2Vec-based autoencoder, and DWT-based autoencoder variants.
- Evaluation themes: reconstruction error, embedding-based anomaly detection, noise robustness, precision, recall and F-scores.

## Primary research source

L. Colombi, M. Vespa, N. Belletti, M. Brina, S. Dahdal, F. Tabanelli, F. Resca, E. Bellodi, M. Tortonesi, C. Stefanelli, and M. Vignoli, “Embedding Models for Multivariate Time Series Anomaly Detection in Industry 5.0,” *Data Science and Engineering*, vol. 11, pp. 378–394.

- DOI: https://doi.org/10.1007/s41019-025-00295-w
- Published online: 24 June 2025
- The journal issue citation shown in the paper is *Data Science and Engineering* (2026), 11:378–394.

## Important research limitations

The presentation distinguishes reported findings from our own analysis and recommendations. Among the limitations discussed are the small processed industrial dataset, the absence of original anomaly labels, the use of synthetic anomalies for evaluation, and the need for validation against real faults. The study should therefore be understood as experimental evidence, not proof of live production impact or deployment.

The Bonfiglioli industrial dataset is proprietary and is not included in this repository. The included PDF is the research paper used as the primary source; please cite the authors and DOI when referring to the work.

## Authors / Group members

- Malik Ahmad Khan (24MT7059)
- Soham Shivaji Kakade (24MT7057)

Department of MBATECH, Ramrao Adik Institute of Technology (RAIT), Navi Mumbai, under D. Y. Patil Deemed to be University.

## Academic use

Prepared for the Deep Learning (MBTC3202) CA2 group case-study presentation, Module 6 — Autoencoders. This repository is intended for academic reference and presentation purposes.
