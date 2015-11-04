# Week 4

## Try convnet features
The goal is to use convolutional neural network features to represent an image or parts of an image, as in [Sunderhauf 2015](http://www.roboticsproceedings.org/rss11/p22.pdf).

Because of some implementation details, I didn't run an experiment that produces all the same charts as in the previous experiment. However, the experiments are identical otherwise.

I did an initial trial where I extracted the conv3 features from the entire image and found the closest one in a database by cosine distance, as in the Sunderhauf paper. I found that the mean position error was not better than the bag of words matching in an identical experiment:  2.48 meters for the conv3 features instead of 2.45 for the bag of words features.

Using features from another layer, fc6, we get better performance (mean position error of 2.04). The plan is to keep both the bag of words vocabulary and the convnet features around, until we can run more large-scale experiments.

More work is needed to investigate the best layer to represent the image, see where the convnet representation fails, and see how performance is affected by more training data. One benefit of using convnet features is that the model is pre-trained, so there is no need to spend time to build a vocabulary.

## More insight into database matching
The goal is to gain more insight into how well database matching is working:

- What's the bag of words for each image? Can we visualize the lookup?
- What happens when we search for a view on the upper floors (where the floors are identical)
- Where are localization errors actually occurring? Can we test the system against data from actual mislocalizations?

## Reading: Cummins 2008

[FAB-MAP: Probabilistic Localization and Mapping in the Space of Appearance](http://www.robots.ox.ac.uk/~mjc/Papers/IJRR_2008_FabMap.pdf)