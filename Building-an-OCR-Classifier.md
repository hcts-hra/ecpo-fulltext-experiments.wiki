First, some basic experiments on feasibility are conducted. For the sake of small computational cost, the following experimental dataset was created: 256 character images from the [Song](https://en.wikipedia.org/wiki/Ming_(typefaces)) typeface of the [CNS11643 font set](https://data.gov.tw/dataset/5961) were extracted as png images and resized to 299x299 pixels. Inspired by an (equally scaled up) binarized image of a character cropped from the actual newspaper scans (green box in the top-right corner), randomized noise in three levels of intensity was added by random "peppering" and subsequently dilating, closing and opening* the image. Of the 15 images (5 per noise level), one image with medium noise is held out as validation data (marked in red below).

> *since I worked with black content on white background, the operations have to be replaced by their counterparts in the actual implementation, i.e. dilation of black pixels means eroding the white ones.

![](https://raw.githubusercontent.com/exc-asia-and-europe/ecpo-full-text/5be5af36034b73eaa1b116bc870974c2484dc685/wiki_images/experimental_dataset.png)

An [inception net](https://pytorch.org/vision/stable/models.html#torchvision.models.inception_v3) version adapted to deal with 1-channel inputs (grayscale instead of RGB) was then trained for 100 epochs as a classifier. A first glance at the training error looks promising, the model quickly converges:

![](https://raw.githubusercontent.com/exc-asia-and-europe/ecpo-full-text/main/wiki_images/nn_experiments/exp_plot_01.png)

Next, further experiments will include the validation set.