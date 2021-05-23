For the sake of small computational cost, the following experimental dataset was created: 256 character images from the [Song font](https://en.wikipedia.org/wiki/Ming_(typefaces)) of the [CNS11643 font set](https://data.gov.tw/dataset/5961) were extracted as png images and resized to 299x299 pixels. Randomized noise in three levels of intensity was added by random "peppering" and subsequently dilating, closing and opening* the image. Of the 15 images (5 per noise level), one image with medium noise is held out as validation data (marked in red below).

![](https://raw.githubusercontent.com/exc-asia-and-europe/ecpo-full-text/main/wiki_images/experimental_dataset.png)

An [inception net](https://pytorch.org/vision/stable/models.html#torchvision.models.inception_v3) version adapted to deal with 1-channel inputs (grayscale instead of RGB) was then trained as a classifier. 

> *since I worked with black content on white background, the operations have to be replaced by their counterparts in the actual implementation, i.e. dilation of black pixels means eroding the white ones.