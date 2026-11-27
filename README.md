# DRD4 virtual screening with GNINA

This weekend project tests a QSAR-style approach to predicting the GNINA embeddings used to calculate `CNNaffinity` for docked ligands of the dopamine D4 receptor (DRD4). At prediction time, a small neural network uses only molecular fingerprints to shortlist compounds whose existing poses can then be rescored with GNINA without redocking.



**[Open the notebook in Google Colab](https://colab.research.google.com/drive/1tGChJ5DuYCaNiIEIDh3_D97a2kIqHzIJ#scrollTo=uQU9nk1yUUGL)**
<img width="2880" height="1980" alt="изображение" src="https://github.com/user-attachments/assets/3ed8684f-05cd-4d9e-ba64-9ff880df0b33" />

## Run the notebook

1. Open the notebook in Colab and select a GPU runtime for GNINA feature extraction.
2. Run the data-preparation cells to sample 5,000 compounds from the archived docked poses. The export includes one pose per ZINC ID, the prepared DRD4 receptor, and a manifest that maps poses to SMILES.
3. Run the feature-extraction cells. They build ligand-centered receptor–ligand voxel grids with libmolgrid and extract the embedding and affinity score from `crossdock_default2018`.
4. Run the modeling and evaluation cells. They generate Morgan fingerprints, train the MLPs, and report score error, rank correlation, shortlist recall, and nearest-training similarity.

The poses and receptor come from the [Irwin Lab DRD4 screening archive](https://huggingface.co/datasets/IrwinLab/LSD_D4_Lyu_2019). The archive also contains a full docking-score table and in vitro results.

## Models

Each compound is represented by a **2,048-bit Morgan fingerprint** with radius 2. The main model predicts `CNNaffinity` directly using hidden layers of **256 and 128 units**, with LayerNorm, GELU, and dropout. A one-hidden-layer MLP with 128 units serves as the baseline.

The notebook also compares two ways to compress the **27,648-value GNINA embedding**. One uses 64 PCA components. The other uses PCA to 256 components followed by a denoising autoencoder with a 64-dimensional bottleneck. Separate MLPs predict these compressed vectors from fingerprints. The reconstructed embeddings then pass through GNINA’s affinity head.

## Scaffold-held-out results

Compounds were grouped by Bemis–Murcko scaffold. The two direct MLPs were selected on a scaffold-validation split within the training data, refitted on the full training set, and compared on the same **914-compound scaffold test set**.

| Direct affinity model | Test MAE ↓ | Test Spearman ↑ | GNINA top-10% recall ↑ |
| --- | ---: | ---: | ---: |
| MLP with 128 hidden units | 0.2482 | 0.5971 | 45.65% (42/92) |
| MLP with 256 → 128 hidden units | **0.2389** | **0.6202** | **47.83% (44/92)** |

In the earlier representation comparison, fingerprint-to-PCA64 and fingerprint-to-autoencoder achieved test Spearman correlations of **0.4902** and **0.3259**, respectively. Direct affinity prediction performed best in that comparison. The wider MLP’s test MSE also decreased with increasing Tanimoto similarity to the nearest training ligand, from **0.1048** at similarity **0.2–0.4** to **0.0649** at **0.6–0.8**.

The reported metrics measure agreement with GNINA on a sample of top-ranked archived DRD4 poses. Performance on the full screening library and on experimental DRD4 binding measurements remains to be evaluated.

**IT IS STILL ON WORK. DATA NEEDS TO BE TESTED**

## References

- Lyu et al. (2019), [*Ultra-large library docking for discovering new chemotypes*](https://doi.org/10.1038/s41586-019-0917-9).
- Ragoza M, Hochuli J, Idrobo E, Sunseri J, Koes DR. [*Protein-Ligand Scoring with Convolutional Neural Networks*](https://doi.org/10.1021/acs.jcim.6b00740). J. Chem. Inf. Model. 2017, 57(4), 942–957.
- Sunseri J, Koes DR. [*libmolgrid: Graphics Processing Unit Accelerated Molecular Gridding for Deep Learning Applications*](https://doi.org/10.1021/acs.jcim.9b01145). J. Chem. Inf. Model. 2020, 60(3), 1079–1084.
- Francoeur PG, Masuda T, Sunseri J, Jia A, Iovanisci RB, Snyder I, Koes DR. [*Three-Dimensional Convolutional Neural Networks and a Cross-Docked Data Set for Structure-Based Drug Design*](https://doi.org/10.1021/acs.jcim.0c00411). J. Chem. Inf. Model. 2020, 60(9), 4200–4215.
- McNutt AT, Francoeur P, Aggarwal R, Masuda T, Meli R, Ragoza M, Sunseri J, Koes DR. [*GNINA 1.0: molecular docking with deep learning*](https://doi.org/10.1186/s13321-021-00522-2). J. Cheminform. 2021, 13, 43.
- [gnina-torch](https://github.com/RMeli/gnina-torch) for the pretrained GNINA CNN.
- [libmolgrid](https://github.com/gnina/libmolgrid) for receptor and ligand voxelization.
