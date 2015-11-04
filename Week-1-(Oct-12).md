# Week 1

## Visual vocabulary matching
The goal is to build a simple bag of words representation of images.

The image below shows a vocabulary of 100 words, trained from 3908 images from 4 deliveries at the Aloft Cupertino. Each row represents a word, and there are 100 image patches shown for each word, representing examples of that word. The patches are sorted in order of closeness to the central word.

![Vocabulary with 100 words](https://cloud.githubusercontent.com/assets/1175286/10931084/53968aa8-8279-11e5-8847-b4da33d06a73.png)

There were 640K descriptors found in those images, so 100 words is probably far too little. Many rows have patches that seem like they don't belong, suggesting that we need more words. I tried finding the vocabulary of a single image and it does seem like having more words increases the cohesiveness of the clusters. We will want to choose the number of words to optimize classification performance later on.

## Reading: Sivic 2009
[Efficient visual search of videos cast as text retrieval](http://www.di.ens.fr/~josef/publications/sivic09a.pdf)

This paper describes an approach to finding a query object in one video frame in other video frames. Their approach mimics text retrieval engines. Their main method is:

- Find regions using two different methods: a keypoint descriptor and an image segmentation algorithm
- Cluster the regions using kmeans, and treat each cluster as a "word"
- Do text retrieval using tf-idf weighted bag of words

They also introduce additional features: a stop-list (common in text retrieval), and spatial consistency checks. The stop list is designed to eliminate the most common words, which carry little information. I didn't fully understand their spatial consistency algorithm, because they only dedicated a few sentences to describing it. However, the general idea was that matching features have to be close to each other.

They did their evaluation by hand-labeling 5,740 images to say whether any of 6 objects were in the image. Using this data set, they did a systematic analysis of the effect of vocabulary size, tf-idf weighting, having a stop list, and spatial consistency. They also compared against a baseline system, which stores raw descriptors for each image, instead of quantizing them into a vocabulary.

It seems from their results that the vocabulary size should be chosen empirically. They found an improvement to tf-idf weighting, but only by a small margin.