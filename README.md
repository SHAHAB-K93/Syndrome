# Syndrome-Specific Metric Learning for Facial Phenotypic Classification

### Deep Metric Learning, Few-Shot Learning, and Multi-Region Facial Analysis

This research project presents a deep learning framework for facial phenotypic classification across nine congenital and genetic syndromic conditions. The framework combines pretrained FaceNet representations, syndrome-specific metric learning, supervised contrastive learning, batch-hard triplet loss, few-shot classification, and multi-region facial analysis.

The primary objective is to learn discriminative facial representations that improve the separation of syndrome-specific facial phenotypes, particularly in settings where the number of available clinical images is limited.

---

## Research Overview

Automated recognition of syndromic facial phenotypes is a challenging computer vision problem due to substantial inter-individual variability, overlapping craniofacial characteristics, and limited availability of annotated clinical images.

This project investigates whether adapting pretrained facial representations through syndrome-specific metric learning can improve phenotypic discrimination.

Rather than relying exclusively on conventional classification, the proposed framework focuses on learning an embedding space in which images belonging to the same syndrome are represented closely, while images from different syndromic groups are separated.

## Target Conditions

The framework currently includes nine diagnostic categories:

1. Angelman Syndrome
2. Cleft
3. Craniosynostosis
4. Fetal Alcohol Syndrome
5. Hemifacial Microsomia
6. Noonan Syndrome
7. Smith–Magenis Syndrome
8. Treacher Collins Syndrome
9. Williams Syndrome

## Methodological Framework

### 1. Facial Image Processing

Facial images undergo automated processing and standardization using:

- MediaPipe Face Detection
- MediaPipe Face Mesh
- Facial localization and cropping
- Square cropping with anatomical padding
- Facial alignment
- Image quality assessment

Patient-level partitioning is supported through subject identifiers to minimize data leakage between training, validation, and test sets.

### 2. Pretrained FaceNet Feature Extraction

A pretrained FaceNet model is employed as the feature extraction backbone.

- Original embedding dimensionality: 512
- L2-normalized facial representations
- Frozen pretrained feature extractor
- Consistent feature extraction across experimental approaches

### 3. Syndrome-Specific Metric Learning

A trainable projection head is developed to transform the original 512-dimensional FaceNet representations into a 128-dimensional syndrome-specific embedding space.

**Architecture:**

- Input: 512-dimensional FaceNet embedding
- Fully connected layer: 256 units
- Batch Normalization
- ReLU activation
- Dropout: 0.20
- Output layer: 128 dimensions
- L2 normalization

The projection head is optimized using a hybrid metric learning objective.

**Supervised Contrastive Loss**

Encourages representations from the same diagnostic category to become more similar while separating different categories.

**Batch-Hard Triplet Loss**

Selects the hardest positive and hardest negative samples within each training batch to improve inter-class discrimination.

**Combined Objective**

The training objective combines supervised contrastive and batch-hard triplet losses.

### 4. Balanced P-K Batch Sampling

A class-balanced sampling strategy is implemented to construct informative training batches.

- Classes per batch: 9
- Samples per class: 4
- Batch size: 36

This strategy facilitates the formation of positive and negative pairs required for metric learning.

### 5. Few-Shot Learning

An additional few-shot classification framework investigates performance under limited labeled training examples.

The experimental configuration includes:

- 1-shot learning
- 3-shot learning
- 5-shot learning

Episodic validation and independent test evaluation are incorporated into the workflow.

### 6. Multi-Region Facial Analysis

To investigate the contribution of different facial anatomical regions, a complementary multi-region FaceNet approach is implemented.

Four facial regions are analyzed independently:

| Region | Description |
|---|---|
| Full Face | Complete aligned facial image |
| Eyes | Orbital and periorbital region |
| Midface | Nasal and central midfacial region |
| Lower Face | Mouth, jaw, and chin region |

Each region is represented using an independent 512-dimensional FaceNet embedding.

Separate RBF-SVM classifiers are trained for each region. Their outputs are subsequently combined using validation-based weighted late fusion.

### 7. Comparative Model Evaluation

The framework incorporates a comparative evaluation of three approaches:

1. **Raw FaceNet:** Original 512-dimensional FaceNet embeddings with cosine-based class prototypes.
2. **Syndrome-Specific Metric Learning:** 128-dimensional learned embeddings with cosine-based class prototypes.
3. **Multi-Region FaceNet:** Four independent regional RBF-SVM classifiers with weighted late fusion.

All three approaches are evaluated using the same independent test subjects.

### 8. Model Explainability

Occlusion-based saliency analysis is implemented to investigate the facial regions contributing to model predictions.

The comparative explainability analysis examines:

- Original FaceNet representations
- Syndrome-specific metric learning representations
- Multi-region facial classification

The same facial image, alignment, target class, occlusion patches, and masking strategy are used for comparative visualization.

---

## Evaluation Metrics and Statistical Analysis

The evaluation framework includes:

**Classification Performance**
- Accuracy
- Balanced Accuracy
- Macro Precision
- Macro Recall
- Macro F1-score
- Weighted F1-score
- Matthews Correlation Coefficient (MCC)
- Cohen's Kappa

**Statistical Evaluation**
- Bootstrap confidence intervals
- Paired bootstrap comparisons
- Paired permutation tests
- Exact McNemar tests
- Holm correction for multiple comparisons

**Additional Analyses**
- Per-class performance
- Confusion matrices
- ROC curves
- Precision-recall curves
- Calibration analysis
- Multi-region ablation analysis

The comprehensive statistical analysis is designed to compare the three approaches on the same independent test set.

---

## Dataset Organization

The expected input directory structure is:

```text
images/
│
├── Angelman syndrome/
├── Cleft/
├── Craniosynostosis/
├── Fetal alcohol syndrome/
├── Hemifacial microsomia/
├── Noonan syndrome/
├── Smith-Magenis syndrome/
├── Treacher Collins syndrome/
└── Williams syndrome/
```

An optional `metadata.csv` file can provide patient identifiers for patient-level data partitioning.

Expected metadata columns:

```text
path,subject_id
```

When valid subject identifiers are available, GroupShuffleSplit is used to prevent images from the same subject from appearing in different data partitions.

### Data Partitioning

The initial partitioning configuration is:

- Training: 60%
- Validation: 20%
- Independent Test: 20%

Partitioning is performed separately within each diagnostic category.

Actual sample counts may differ slightly because group-based partitioning operates on independent subjects rather than individual images.

---

## Repository Contents

```text
.
├── Syndrome-specific Metric Learning2.ipynb
├── README.md
├── images/
│   ├── Angelman syndrome/
│   ├── Cleft/
│   ├── ...
│   └── Williams syndrome/
│
└── hybrid_fewshot_results/
```

The notebook contains the implementation of facial preprocessing, feature extraction, metric learning, few-shot evaluation, multi-region analysis, model saving and loading, explainability, and comparative statistical analysis.

---

## Main Technologies

- Python
- TensorFlow
- PyTorch
- FaceNet
- Keras-FaceNet
- OpenCV
- MediaPipe
- Scikit-learn
- NumPy
- Pandas
- Matplotlib
- Seaborn
- SciPy

## Reproducibility

A fixed random seed is used throughout the experimental pipeline where applicable.

The notebook includes functionality for:

- Saving and loading trained metric learning models
- Saving model configurations and class information
- Exporting prediction and evaluation results
- Generating statistical comparison tables
- Producing explainability visualizations

## Intended Application

This research explores computational analysis of syndrome-associated facial phenotypes and the development of machine learning methods for phenotype-based classification.

The framework is intended as a research-oriented tool for investigating facial representation learning and computational phenotyping. It is not designed to replace clinical assessment, genetic testing, or expert diagnosis.

## Data Availability and Ethics

The repository does not include identifiable patient photographs.

Clinical images should only be used under appropriate institutional ethical approval, informed consent where applicable, and data-sharing permissions.

Users should ensure that their datasets comply with applicable privacy and data protection regulations before running the experiments.

## Citation

If you use this framework in your research, please cite this repository.

A formal citation can be added when the associated research manuscript or DOI becomes available.

## Acknowledgment

This project explores the intersection of artificial intelligence, facial representation learning, computational phenotyping, and clinical research.

