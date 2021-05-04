# Work History Documentation

Approaching the challenge of extracting full texts from the entertainment newspaper 晶報, I have looked into both rule-based and machine learning driven document segmentation approaches.

## Rule-based Approaches

The following two sections will use this crop as an example:

![](https://raw.githubusercontent.com/exc-asia-and-europe/ecpo-full-text/main/wiki_images/example_crop.jpg)

### Morphology


By binarizing an image and removing contours (connected black pixels) larger than a heuristically chosen value, we get text dense text blocks separated by white space:

