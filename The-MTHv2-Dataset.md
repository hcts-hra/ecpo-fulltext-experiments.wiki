In order to make the readily trained [HRCenterNet](https://arxiv.org/abs/2012.05739) usable for the Jingbao, we have to make sure the size ratio between input image and character bounding boxes match. The HRCenterNet was trained on the [MTHv2 Dataset](https://github.com/HCIILAB/MTHv2_Datasets_Release), were random crops of 500x500 px were used as input for the first layer.

This is a histogram of the heights and widths occuring in the 1,077,632 character-level bounding boxes annotated in the MTHv2 dataset: 

![](https://raw.githubusercontent.com/exc-asia-and-europe/ecpo-full-text/main/wiki_images/character_segmentation/bounding_box_sizes_histogram.png)

The medians are 74.0 for the width and 71.7 for the height.
