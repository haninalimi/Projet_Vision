# Détection de défauts de surface sur l'acier avec YOLOv8

Projet de Vision par Ordinateur Avancée, 3e année du cycle ingénieur en informatique.

On donne au modèle une image de tôle d'acier laminée (200×200, niveaux de gris). Il **localise chaque défaut** avec une boîte englobante et le **classe** parmi 6 types : crazing, inclusion, patches, pitted_surface, rolled-in_scale et scratches.

## Contenu du dépôt
| Fichier | Description |
|---|---|
| `Projet_Defauts_YOLOv8.ipynb` | Notebook Colab complet et exécuté : données, entraînement, évaluation, démo Gradio |
| `figures/` | Schéma d'architecture, matrice de confusion, courbes d'entraînement, prédictions |

## Reproduire
1. Ouvrir le notebook dans [Google Colab](https://colab.research.google.com).
2. Choisir *Exécution > Modifier le type d'exécution > GPU T4*.
3. Lancer *Tout exécuter* (environ 40 minutes).

Le dataset se télécharge automatiquement avec `kagglehub`.

## Dataset
- **NEU Surface Defect Database (NEU-DET)** : [kaggle.com/datasets/kaustubhdikshit/neu-surface-defect-database](https://www.kaggle.com/datasets/kaustubhdikshit/neu-surface-defect-database). Usage académique (K. Song, Y. Yan, Northeastern University).
- 1 800 images, soit 300 par classe, avec des annotations Pascal VOC que nous avons converties au format YOLO.
- Découpage 70 / 15 / 15 (train / val / test), seed 42.

## Résultats (jeu de test, 270 images)
| Modèle | Précision | Rappel | mAP50 | mAP50-95 | Inférence |
|---|---|---|---|---|---|
| **YOLOv8n (retenu)** | 0,688 | 0,742 | **0,752** | **0,445** | 5 ms |
| YOLOv8s + augmentations | 0,684 | 0,690 | 0,744 | 0,423 | 10 ms |

Le modèle YOLOv8s, plus grand, ne fait pas mieux que YOLOv8n : avec seulement 1 260 images d'entraînement, il surapprend. La classe la plus difficile est **crazing** (AP50 de 0,46) : ses fissures sont diffuses et sans bord net.

## Environnement
Python 3.13 · PyTorch 2.14 (CUDA 13) · Ultralytics 8.4.224 · OpenCV · Gradio · GPU Tesla T4 (Colab)

> Ultralytics 8.3.40 plante avec NumPy 2.x (`AttributeError: module 'numpy' has no attribute 'trapz'`). Il faut utiliser une version récente.

## Références
- Ultralytics YOLOv8 : https://docs.ultralytics.com (AGPL-3.0)
- Redmon et al., *You Only Look Once*, CVPR 2016
- Song & Yan, *A noise robust method based on completed local binary patterns for hot-rolled steel strip surface defects*, Applied Surface Science, 2013
