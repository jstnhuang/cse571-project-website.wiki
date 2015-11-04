# Week 1

## Visual vocabulary matching

## Reading: Sivic 2009
[Efficient visual search of videos cast as text retrieval](http://www.di.ens.fr/~josef/publications/sivic09a.pdf)

This paper describes an approach to finding a query object in one video frame in other video frames. Their approach mimics text retrieval engines. Their main method is:

- Find regions using two different methods: a keypoint descriptor and an image segmentation algorithm
- Cluster the regions using kmeans, and treat each cluster as a "word"
- Do text retrieval using tf-idf weighted bag of words

They also introduce additional features: a stop-list (common in text retrieval), and spatial consistency checks. The stop list is designed to eliminate the most common words, which carry little information. I didn't fully understand their spatial consistency algorithm, because they only dedicated a few sentences to describing it. However, the general idea was that matching features have to be close to each other.

They did their evaluation by hand-labeling 5,740 images to say whether any of 6 objects were in the image. Using this data set, they did a systematic analysis of the effect of vocabulary size, tf-idf weighting, having a stop list, and spatial consistency. They also compared against a baseline system, which stores raw descriptors for each image, instead of quantizing them into a vocabulary.

It seems from their results that the vocabulary size should be chosen empirically. They found an improvement to tf-idf weighting, but only by a small margin.