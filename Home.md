# Work History Documentation

Approaching the challenge of extracting full texts from the entertainment newspaper 晶報, I have looked into both rule-based and machine learning driven document segmentation approaches.

## Rule-based Approaches

The following two sections will use this crop as an example:

![](https://raw.githubusercontent.com/exc-asia-and-europe/ecpo-full-text/main/wiki_images/example_crop.jpg)

### Morphology

This approach roughly follows the description in section 2.1  in [Liu et al. (2010)](https://doi.org/10.1016/j.patrec.2010.03.015).

The original image is first binarized by [adaptive mean thresholding](https://docs.opencv.org/master/d7/d4d/tutorial_py_thresholding.html). After removing contours (connected black pixels) larger than a heuristically chosen value, we get dense text blocks separated by white space:

![](https://raw.githubusercontent.com/exc-asia-and-europe/ecpo-full-text/main/wiki_images/morphology_no_separators.png)

We can now use [morphological opening](https://docs.opencv.org/master/d9/d61/tutorial_py_morphological_ops.html) to remove smaller white space between black pixels while retaining larger white space, making the text blocks connect to a single contour. Again, we need a heuristic for the number of opening iterations:

![](https://raw.githubusercontent.com/exc-asia-and-europe/ecpo-full-text/main/wiki_images/morphology_after_opening.png)

If opening causes unwanted pixel bridges between separate text blocks to build up, additional closing might be needed to get rid of these since they would negatively impact the next step: Drawing boxes around all connected objects greater than a (again, heuristically chosen) value allows for a fairly good approximation of the location of all text blocks, including a handleable amount of noise.

![](https://raw.githubusercontent.com/exc-asia-and-europe/ecpo-full-text/main/wiki_images/morphology_result.png)

Heuristics used in this example (in px):
 - Kernel size and offset for adaptive mean thresholding: 305; 10
 - Size of contours to be removed after binarization: 100
 - Kerzel size and no. of iterations for morphological opening: 3; 5
 - size of contours to draw boxes around after opening: 200