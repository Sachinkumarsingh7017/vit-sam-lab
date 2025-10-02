Test different patch_sizes (4 vs 8): Smaller patches capture details but increase computation.
Depth/width: More blocks (depth=8) helps but risks overfitting—monitor validation loss.
Augmentations: Flipping + cropping boosted my accuracy by 10%.
Optimizer: Adam > SGD for ViT.
