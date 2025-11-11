# **AI-Powered Drug Discovery with GNN and Fingerprints**
This project demonstrates a novel approach to drug discovery using deep learning by combining Graph Neural Networks (GNNs) and molecular fingerprints (like ECFP/Morgan fingerprints) to predict molecular bioactivity. It is inspired by recent research literature, particularly on hybrid architectures like FP-GNN and DeepDDS.
   
# **Overview**
The project processes molecules in two parallel formats:

Graph Structure: Atoms and bonds are represented as graph nodes and edges.

Fingerprint Vector: A 2048-bit ECFP4/Morgan fingerprint encodes substructures.
These are fused into a hybrid model that improves generalization and predictive performance for tasks like drug toxicity or response classification.

# **Key Features**
SMILES to Graph + Fingerprint conversion
GCN-based molecular encoder
Fingerprint-based expert descriptor path
Fusion model combining both representations
Binary classification output for molecular activity
Metrics: ROC-AUC, Precision, Recall, F1-score