# LDRMCC

Abstract：In class-incremental semantic segmentation (CISS), models face the dual challenges of catas-
trophic forgetting and background shift, leading to severe semantic confusion among old classes,
new classes, and the background, as well as feature representation bias. Existing intermediate-
layer feature distillation methods typically enforce consistency only on old-class and back-
ground regions through regularization, overlooking the interactive relationships between old-
class, new-class, and background features; meanwhile, insufficient classifier optimization often
results in classifier collapse. Additionally, traditional pseudo-labeling techniques, which com-
monly employ entropy minimization or high-probability thresholding, are prone to overfitting
and sensitivity to dataset class distributions. These issues are the root causes of model class
confusion and feature bias. To address this, we propose a comprehensive framework: Learning
Discriminative Representations to Mitigate Class Confusion in Class-Incremental Semantic
Segmentation (LDRMCC), which incorporates three innovative components: first, Neighbor-
hood Relationship Knowledge Distillation (NRKD), which explicitly models and distills spatial-
semantic relationships among old-class, new-class, and background features by constructing
affinity graphs from old and new models; second, Semantic Prototype Cross-Entropy Loss
(SPCE), which uses inter-prototype similarity computation and a dynamic threshold weighting
mechanism to focus on optimizing hard-to-separate classifiers, effectively alleviating class
confusion; finally, Normalized Variance Pseudo-Labeling algorithm (NVPL), which integrates
top-1 and top-2 prediction confidences, sets an ignore index, and employs a normalized pseudo-
variance metric (in the range [0,1]) to adapt to different datasets, thereby generating high-quality
pseudo-labels to guide the training of the new model. Extensive experiments on the Pascal VOC
2012 and ADE20K datasets demonstrate that LDRMCC achieves state-of-the-art performance
across various incremental settings, validating its effectiveness in CISS tasks.


The full work will be published soon.

