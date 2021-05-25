As described at the end of the [[last section|First Experiments]], there is a dire need for a validation set containing character images from the corpus. Their extraction was approached from manually cropped rectangular text blocks. After binarization, horizontal and vertical projection profiles are computed for skew correction.

![](https://github.com/exc-asia-and-europe/ecpo-full-text/blob/main/wiki_images/character_extraction/projections.png)

The same profiles can be used to build a grid, which works well in many cases since columns are generously spaced and thus easily separable by the vertical projections (first image). However, wherever rows are not perfectly aligned the method fails (second image, e.g. in the third row):

![](https://github.com/exc-asia-and-europe/ecpo-full-text/blob/main/wiki_images/character_extraction/grid-03.png)  
![](https://github.com/exc-asia-and-europe/ecpo-full-text/blob/main/wiki_images/character_extraction/grid-49.png)

If horizontal projection profiles are computed column-wise, this seems to solve the problem (second image) but causes other problems where characters contain white space (first image, in the third column the character 二 is split up):

![](https://github.com/exc-asia-and-europe/ecpo-full-text/blob/main/wiki_images/character_extraction/borders-03.png)  
![](https://github.com/exc-asia-and-europe/ecpo-full-text/blob/main/wiki_images/character_extraction/borders-49.png)