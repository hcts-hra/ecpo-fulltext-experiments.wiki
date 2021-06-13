Since the training data retrieved by [[extracting character images from manual crops|Extracting Character Images]] is limited in size – partly due to lack of more annotations, partly due to the effort of creating the crops and finding the corresponding section in the [[text ground truth|https://github.com/exc-asia-and-europe/ecpo/tree/master/jingbao/1939/04]] – more training data is created artificially. The idea is to pre-train a classifier on large amounts of artificial training data randomly augmented on the fly before actually fine-tuning it on real-life character images.

The process to synthesize character images whose distribution is as similar as possible to real-life data is as follows:

![](https://github.com/exc-asia-and-europe/ecpo-full-text/blob/main/wiki_images/character_extraction/artificial_dataset_creation.png)

<ol type="a">
  <li>Extract png images of a predefined set of glyphs from a publicly available [[traditional Chinese Song font|https://data.gov.tw/dataset/5961]].</li>
  <li>Add random noise (peppering).</li>
  <li>Use morphological opening and then closing to enlarge noise pixels, grow them to close black pixels (other noise or the actual character) and remove useless noise again.</li>
  <li>Use erosion to thicken lines.</li>
  <li>Emphasize vertical lines while blurring and staining the remaining parts:</li>
  <ol type="1">
    <li>Extract vertical elements of a certain minimum length using dilation with a vertical kernel. </li>
    <li>Separately apply the following:
    <ol type="1">
      <li>Further erode and blur the image.</li>
      <li>Generate random patches (algorithm see <a href="https://github.com/exc-asia-and-europe/ecpo-full-text/blob/main/ocr/classifier/make_synthetic_data.py#L43">here</a>).</li>
      <li>Add the patches to the image.</li>
    </ol>
    <li>Join the result and the previously extracted vertical lines back together using bitwise AND.</li>
  </ol>
  <li>Blur the image once more. Additionally, the brightness can be randomly increased or decreased before (not done in the above example image). After, linearly rescale pixel values to cover the whole range from 0 to 255, just like the real-life images.</li>
  <li>Apply randomized <a href="https://gist.github.com/chsasank/4d8f68caf01f041a6453e67fb30f8f5a">elastic transformation</a> (hardly visible in the above example).</li>
</ol>

Since adding padding to the real-life images (as described [[here|https://github.com/exc-asia-and-europe/ecpo-full-text/wiki/Extracting-Character-Images#finalparagraph]]