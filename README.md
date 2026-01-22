# ADL Project — AE vs VAE (MVTec AD)

Ce projet compare un **AutoEncoder (AE)** et un **Variational AutoEncoder (VAE)** pour la **détection d’anomalies par reconstruction** sur le dataset **MVTec Anomaly Detection**.

## Contenu

- `ADL_Projet.ipynb` : notebook principal (préparation des données, entraînement, évaluation, figures)
- `runs_ae_vae_mvtec/` : sorties (checkpoints, CSV de résultats, figures)

## Prérequis

- Python 3.10+ (recommandé)
- GPU CUDA (optionnel mais fortement recommandé)

## Installation (Windows / PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```
