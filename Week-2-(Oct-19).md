# Week 2

## Build database system
The goal is to build a database with an inverted index from words to documents. Weight the documents by tf-idf. Perform lookups of images outside of the database.

The image below shows an example of the database lookup, in the lobby of the Aloft Cupertino. The query image is shown on the left, the 5 closest images are shown on the right. It works out pretty well, but this is an ideal image.

![image](https://cloud.githubusercontent.com/assets/1175286/10931134/bdae7892-8279-11e5-83e9-22da0aaa0cd9.png)

## Reading: Wolf 2005
[Robust Vision-based Localization by Combining an Image Retrieval System with Monte Carlo Localization](http://www2.informatik.uni-freiburg.de/~burgard/postscripts/wolf-ieeetro05.pdf)

This paper describes a system very similar to what we want to build. They collect a database of images and search it to localize the robot. One interesting aspect of their approach is that it's integrated into Monte Carlo Localization (MCL). The weights of the particles are determined in part by the measurement probability of the seen images.

The measurement probability is interesting. They have a way of computing the similarity of images. But, they also integrate information about the map. They build a set of valid poses, using nearby positions from where the image was taken. Additionally, the pose has to be within 5 degrees of where the image was taken.

Their vision approach is similar, in that they are interested in features that are invariant to small changes in scale, lighting, translation, and rotation. However, they use a kernel that averages values in a circle around each pixel. I didn't quite understand it, but the overall effect seems to be to blur the image.

I also didn't quite understand the image similarity metric. They don't cluster anything into words, they just have a direct image to image similarity metric based on the features they computed above.

They presented experiments showing that their system performed well. However, it wasn't clear to me whether they were relying on only their system to do localization, or if they were also incorporating odometry or laser scans.