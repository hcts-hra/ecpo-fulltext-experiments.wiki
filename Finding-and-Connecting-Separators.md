While the bottom-up approach described before removes separators and then relies on [[connecting text blocks through morphological operations |Morphological Opening to Connect Text Blocks]], this approach works top-down by finding and connecting the page separators to create closed mask areas for text blocks. This is done by the following steps:

1. Binarization
2. Removing everything except certain contours that are likely to be separators
3. Extending vertical separators to connect with contours above and/or below them
4. Applying RLSA to close other small gaps
5. Detecting line endings and corners to make final connections
6. Finding, filtering and smoothing contours

A representative crop from 06/12/1923 shall serve to illustrate both the effectiveness and problems of the above procedure:

![](https://raw.githubusercontent.com/exc-asia-and-europe/ecpo-full-text/main/wiki_images/separator_approach/binarized.png)

### 1. Binarization

Binarization is done by adaptive mean thresholding using a very small region (e.g. 21x21 px) to compute the mean and a small positive constant c to prevent some of the noise (threshold = mean - c, lower threshold means less black pixels). The small kernel 

### 2. 

### 5. Corner Detection

[Harris & Stephens (1988)](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.434.4816&rep=rep1&type=pdf)