## Configuration for Single Stage FPN Training with OHEM

This documentation describes the configuration options available for using Online Hard Example Mining (OHEM) with ResNet as the backbone. The configuration is defined using the `argparse` library in Python.

## Required Arguments:

### DATA_ROOT
- **Type:** String
- **Description:** Location to the root directory for dataset reading.
- **Example:** `/mnt/mars-fast/datasets/`

### SAVE_ROOT
- **Type:** String
- **Description:** Location to the root directory for saving checkpoint models.
- **Example:** `/mnt/mars-alpha/`

### MODEL_PATH
- **Type:** String
- **Description:** Location to the root directory where Kinetics pretrained models are stored.

## Optional Arguments

### ANNO_ROOT
- **Type:** String
- **Default:** `''`
- **Description:** Location to the directory where annotations are stored.
- **Example:** `/mnt/mars-fast/datasets/`

### MODE
- **Type:** String
- **Default:** `'train'`
- **Description:** Mode of operation. Can be `train`, `gen_dets`, `eval_frames`, or `eval_tubes`. Defines subsets accordingly to build tubes.

### ARCH
- **Type:** String
- **Default:** `'resnet50'`
- **Description:** Name of the backbone network (e.g., `resnet18`, `resnet34`, `resnet50`, `resnet101`, `resnet152` are supported).

### MODEL_TYPE
- **Type:** String
- **Default:** `'I3D'`
- **Description:** Base model type.

### ANCHOR_TYPE
- **Type:** String
- **Default:** `'RETINA'`
- **Description:** Type of anchors to be used in the model.

### SEQ_LEN
- **Type:** Integer
- **Default:** `8`
- **Description:** Number of input frames.

### TEST_SEQ_LEN
- **Type:** Integer
- **Default:** `8`
- **Description:** Number of input frames for testing.

### MIN_SEQ_STEP
- **Type:** Integer
- **Default:** `1`
- **Description:** Difference of gap between the frames of the sequence.

### MAX_SEQ_STEP
- **Type:** Integer
- **Default:** `1`
- **Description:** Maximum difference of gap between the frames of the sequence.

### HEAD_LAYERS
- **Type:** Integer
- **Default:** `3`
- **Description:** Number of shared layers in the model.

### NUM_FEATURE_MAPS
- **Type:** Integer
- **Default:** `5`
- **Description:** Number of feature maps to be used.

### CLS_HEAD_TIME_SIZE
- **Type:** Integer
- **Default:** `3`
- **Description:** Temporal kernel size of the classification head.

### REG_HEAD_TIME_SIZE
- **Type:** Integer
- **Default:** `3`
- **Description:** Temporal kernel size of the regression head.

### DATASET
- **Type:** String
- **Default:** `'road'`
- **Description:** Name of the dataset being used (only `voc` or `coco` are supported).

### TRAIN_SUBSETS
- **Type:** String
- **Default:** `'train_3,'`
- **Description:** Training subsets separated by commas.

### VAL_SUBSETS
- **Type:** String
- **Default:** `''`
- **Description:** Validation subsets separated by commas.

### TEST_SUBSETS
- **Type:** String
- **Default:** `''`
- **Description:** Testing subsets separated by commas.

### MIN_SIZE
- **Type:** Integer
- **Default:** `512`
- **Description:** Input size for the FPN (only `600` is supported at the moment).

### BATCH_SIZE
- **Type:** Integer
- **Default:** `4`
- **Description:** Batch size for training.

### TEST_BATCH_SIZE
- **Type:** Integer
- **Default:** `1`
- **Description:** Batch size for testing.

### NUM_WORKERS
- **Type:** Integer
- **Default:** `8`
- **Description:** Number of workers used in data loading.

### OPTIM
- **Type:** String
- **Default:** `'SGD'`
- **Description:** Optimizer type.

### RESUME
- **Type:** Integer
- **Default:** `0`
- **Description:** Resume from a given epoch.

### MAX_EPOCHS
- **Type:** Integer
- **Default:** `30`
- **Description:** Number of training epochs.

### LR
- **Type:** Float
- **Default:** `0.004225`
- **Description:** Initial learning rate.

### MOMENTUM
- **Type:** Float
- **Default:** `0.9`
- **Description:** Momentum value.

### MILESTONES
- **Type:** String
- **Default:** `'20,25'`
- **Description:** Epoch milestones for changing the learning rate.

### GAMMA
- **Type:** Float
- **Default:** `0.1`
- **Description:** Gamma update for SGD.

### WEIGHT_DECAY
- **Type:** Float
- **Default:** `1e-4`
- **Description:** Weight decay for SGD.

### FREEZE_BN
- **Type:** Boolean
- **Default:** `True`
- **Description:** Freeze batch normalization layers if true, else keep updating them.

### FREEZE_UPTO
- **Type:** Integer
- **Default:** `1`
- **Description:** Layer group number in ResNet up to which layers need to be frozen.

### POSTIVE_THRESHOLD
- **Type:** Float
- **Default:** `0.5`
- **Description:** Minimum threshold for Jaccard index for matching.

### NEGTIVE_THRESHOLD
- **Type:** Float
- **Default:** `0.4`
- **Description:** Maximum threshold for Jaccard index for matching.

### EVAL_EPOCHS
- **Type:** String
- **Default:** `'30'`
- **Description:** Evaluation epochs to test the network on these epoch checkpoints.

### VAL_STEP
- **Type:** Integer
- **Default:** `1`
- **Description:** Number of training epochs before evaluation.

### IOU_THRESH
- **Type:** Float
- **Default:** `0.5`
- **Description:** Evaluation threshold for validation and frame-wise mean Average Precision (mAP).

### CONF_THRESH
- **Type:** Float
- **Default:** `0.025`
- **Description:** Confidence threshold to remove detection below the specified number.

### NMS_THRESH
- **Type:** Float
- **Default:** `0.5`
- **Description:** Non-Maximum Suppression (NMS) threshold to apply during validation.

### TOPK
- **Type:** Integer
- **Default:** `10`
- **Description:** Top-K detections to keep for evaluation.

### GEN_CONF_THRESH
- **Type:** Float
- **Default:** `0.025`
- **Description:** Confidence threshold during generation and dumping.

### GEN_TOPK
- **Type:** Integer
- **Default:** `100`
- **Description:** Top-K at the time of generation.

### GEN_NMS
- **Type:** Float
- **Default:** `0.5`
- **Description:** NMS threshold during generation.

### CLASSWISE_NMS
- **Type:** Boolean
- **Default:** `False`
- **Description:** Apply class-wise NMS.

### JOINT_4M_MARGINALS
- **Type:** Boolean
- **Default:** `False`
- **Description:** Generate scores of joints using marginals (e.g., agents and actions scores).

## Paths Hyperparameters

### COMPUTE_PATHS
- **Type:** Boolean
- **Default:** `False`
- **Description:** If set true, overwrite existing paths.

### PATHS_IOUTH
- **Type:** Float
- **Default:** `0.5`
- **Description:** IoU threshold for building paths to limit neighborhood search.

### PATHS_COST_TYPE
- **Type:** String
- **Default:** `'score'`
- **Description:** Cost function type to use for matching (options: `'score'`, `'length'`, etc.).

### Usage example:

`python main.py /mnt/mars-fast/datasets/ /mnt/mars-alpha/ /path/to/model/ --ANNO_ROOT /mnt/mars-fast/datasets/ --MODE train --ARCH resnet50 --BATCH_SIZE 4`
