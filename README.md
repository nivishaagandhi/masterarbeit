# Multi-Modal Mask-Based Panoptic Segmentation

LiDAR measures distance precisely, but its point clouds are sparse. Cameras see rich detail, but no depth. This master thesis **fuses both in one network** to segment LiDAR point clouds, and improves panoptic quality by **4.6 points** over the LiDAR-only baseline.

| | |
|---|---|
| **Author** | Nivisha Gandhi |
| **Context** | Master thesis, University of Bonn, 2024, with BMW Group |
| **Supervisors** | Prof. Dr. Cyrill Stachniss, Rodrigo Marcuzzi, Matteo Sodano (University of Bonn), Dr. Tobias Buerger (BMW Group) |
| **Task** | Panoptic segmentation of LiDAR point clouds |
| **Input** | LiDAR point cloud and images from 6 cameras |
| **Dataset** | nuScenes |
| **Baseline** | MaskPLS (LiDAR only) |

**Documents:** [Thesis](MasterThesis.pdf) · [Paper](paper.pdf) · [Poster](poster.pdf)

**Contents:** [The problem](#the-problem) · [Main contributions](#main-contributions) · [Method](#method) · [Results](#results) · [What the experiments show](#what-the-experiments-show) · [Limitations](#limitations) · [References](#references)

---

## The problem

A self-driving car has to know what is around it, and which objects are separate from each other. **Panoptic segmentation** does both at once:

| Task | What it answers | Example |
|---|---|---|
| **Semantic segmentation** | Which class is this point? | Road, car, pedestrian |
| **Instance segmentation** | Which object does it belong to? | Car 1, car 2 |
| **Panoptic segmentation** | Both, for every point | Car 1, car 2 and the road |

Countable objects such as cars and people are called *things*. Uncountable areas such as road and vegetation are called *stuff*.

## Main contributions

- A network that fuses camera and LiDAR features in a transformer decoder
- A comparison of four ways to link image features to 3D points
- End-to-end training, with no post-processing needed

---

## Method

The model builds on MaskPLS [1] and adds a second input: camera images.

![Network architecture with an image branch, a point cloud branch and four decoder layers](images/architecture.png)

*Images (top) and point cloud (bottom) each pass through their own backbone. The decoder layers combine their features.*

1. **Extract features.** ResNet-50 processes the images and MinkowskiNet processes the point cloud.
2. **Add positions.** Positional encodings tell the decoder where each feature comes from.
3. **Fuse.** 100 learnable queries pass through four decoder layers. The layers look at image and point features in turn.
4. **Predict.** Each query becomes one mask with one class. Together, the masks give every point a class and an object ID.

### Decoder layer

<img src="images/decoder_layer.png" alt="Decoder layer with masked attention, self-attention and feed-forward network" width="480">

*Each layer refines the queries with masked attention, self-attention and a feed-forward network. Figure based on Marcuzzi et al. [1]*

### Linking images and points

An image is 2D and a point cloud is 3D, so the network has to learn how they relate. I implemented and compared four positional encodings for the image features:

| Encoding | Idea |
|---|---|
| **Sinusoidal** | Fixed sine and cosine patterns |
| **Learnable** | The network learns its own vector for each image feature |
| **Absolute** | Each pixel takes the encoding of the LiDAR point projected onto it |
| **Spatial binning** | The image is split into patches, and each patch takes the encoding of the points inside it |

<img src="images/lidar_on_image.png" alt="LiDAR points projected onto a camera image of a street" width="640">

*LiDAR points projected onto the camera image: drivable surface in green, cars in orange.*

### Training setup

| Setting | Value |
|---|---|
| Decoder layers | 4 |
| Queries | 100 |
| Points per scan | 50,000, randomly sampled |
| Optimiser | AdamW |
| Epochs | 25 |
| Learning rate | 10⁻⁴ for 15 epochs, then 10⁻⁵ for 10 epochs |
| Loss | Classification, Dice and binary cross-entropy |

---

## Results

**How to read the metrics:** panoptic quality (PQ) is the main score. It combines how well objects are recognised (RQ) with how exactly they are outlined (SQ). *Th* stands for things and *St* for stuff. Higher is better for all of them.

### Compared with the LiDAR-only baseline

| | MaskPLS (LiDAR) | Ours (LiDAR + camera) | Change |
|---|---|---|---|
| **PQ** | 57.7 | **62.3** | +4.6 |
| **PQ, things** | 64.4 | **71.3** | +6.9 |
| **PQ, stuff** | 52.2 | **53.3** | +1.1 |
| **RQ** | 66.0 | **71.3** | +5.3 |
| **SQ** | 71.8 | **86.0** | +14.2 |
| **mIoU** | **62.5** | 61.6 | −0.9 |

### Compared with other methods

nuScenes validation set, best value in bold:

| Method | PQ | PQ+ | RQ | SQ | PQ Th | RQ Th | SQ Th | PQ St | RQ St | SQ St | mIoU |
|---|---|---|---|---|---|---|---|---|---|---|---|
| EfficientLPS | 62.0 | 65.6 | 73.9 | 83.4 | 56.8 | 68.0 | 83.2 | 70.6 | 83.6 | 83.8 | 65.6 |
| Panoptic-PolarNet | 63.4 | 67.2 | 75.3 | 83.9 | 59.2 | 70.3 | 84.1 | 70.4 | 83.5 | 83.6 | 66.9 |
| Panoptic-PHNet | **74.7** | **77.7** | **84.2** | **88.2** | **74.0** | **82.5** | **89.0** | **75.9** | **86.9** | **86.8** | **79.7** |
| MaskPLS-M | 57.7 | 60.2 | 66.0 | 71.8 | 64.4 | 73.3 | 84.8 | 52.2 | 60.7 | 62.4 | 62.5 |
| **Ours** | 62.3 | 64.8 | 71.3 | 86.0 | 71.3 | 80.6 | 87.6 | 53.3 | 62.0 | 84.3 | 61.6 |

### Example outputs

![Four LiDAR scans with coloured segmentation results](images/qualitative_results.png)

*Segmentation results on nuScenes validation scenes.*

### Ablation studies

**Positional encoding** (nuScenes mini):

| Encoding | PQ | RQ | IoU |
|---|---|---|---|
| Sinusoidal | 78.02 | 78.13 | 84.29 |
| **Learnable** | **85.34** | **85.42** | **84.78** |
| Absolute | 60.89 | 65.63 | 63.91 |
| Spatial binning | 60.09 | 66.67 | 61.19 |

**Order of the decoder layers** (*i* = image layer, *p* = point layer):

| Order | PQ | RQ | IoU |
|---|---|---|---|
| pipi | 56.26 | 66.12 | 55.10 |
| **ipip** | **60.94** | **70.04** | **58.23** |
| ppii | 59.22 | 67.72 | 56.63 |

**Image backbone:**

| Backbone | PQ | RQ | IoU |
|---|---|---|---|
| ResNet-18, pre-trained | 66.50 | 66.67 | 66.03 |
| ResNet-50, pre-trained | 77.44 | 78.13 | 77.25 |
| **ResNet-50, fine-tuned on nuImages** | **84.05** | **84.38** | **84.35** |

Each ablation compares settings with each other. The values are not comparable with the main results, or across the three tables.

## What the experiments show

- **Camera images help most with objects.** PQ for things rises by 6.9 points. Only Panoptic-PHNet scores higher on things.
- **Letting the network learn the link works best.** The learnable encoding beats all fixed ones. Spatial binning uses only pixels with a LiDAR point, so it ignores much of the image.
- **Switching between the two sensors pays off.** Starting with the image and then alternating gave the best result.
- **A stronger image backbone matters.** Fine-tuning ResNet-50 on driving images added 6.6 points in PQ.

## Limitations

- mIoU is 0.9 points below the baseline, so the gain is in separating objects, not in classifying every point.
- For stuff classes, the model is still well behind the methods not based on masks.
- Panoptic-PHNet remains ahead overall. Its hierarchical feature extraction could be a useful next step.

## References

1. R. Marcuzzi, L. Nunes, L. Wiesmann, J. Behley and C. Stachniss, *Mask-Based Panoptic LiDAR Segmentation for Autonomous Driving* (MaskPLS), IEEE RA-L, 2023
2. B. Cheng et al., *Masked-Attention Mask Transformer for Universal Image Segmentation* (Mask2Former), CVPR 2022
3. C. Choy, J. Gwak and S. Savarese, *4D Spatio-Temporal ConvNets: Minkowski Convolutional Neural Networks*, CVPR 2019
4. K. He et al., *Deep Residual Learning for Image Recognition* (ResNet), 2015
5. H. Caesar et al., *nuScenes: A Multimodal Dataset for Autonomous Driving*, 2020
6. K. Sirohi et al., *EfficientLPS: Efficient LiDAR Panoptic Segmentation*, 2022
7. Z. Zhou, Y. Zhang and H. Foroosh, *Panoptic-PolarNet: Proposal-Free LiDAR Point Cloud Panoptic Segmentation*, CVPR 2021
8. J. Li et al., *Panoptic-PHNet: Towards Real-Time and High-Precision LiDAR Panoptic Segmentation via Clustering Pseudo Heatmap*, CVPR 2022
