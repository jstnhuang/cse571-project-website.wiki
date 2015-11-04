# Week 3

## Evaluation
The goal is to build an experimentation system to evaluate how well the image matching system will work. First, we will build a small database of images from previous deliveries. Then, from a separate set of deliveries, we will sample images and compute the most likely locations, based on image matching.

Because the system will most likely be integrated using MCL, we will evaluate the system based on the closest match in the top K results. This assumes that if one of the results is close, we can localize the robot successfully using other means. Using just the top result is a special case, K=1.

This is still a small-scale experiment.

### Results
In this first experiment, I took a bag file of a delivery, and had the system estimate the top 5 poses for each image from the forward camera. The estimates were then compared to the pose from the bag file. I computed both the mean error and the min error from the 5 poses. The min error could be useful in the context of a particle filter.

The training set was small - 4 deliveries in the Aloft Cupertino, 1 delivery per floor. The test bag file was from a delivery to the 3rd floor, in a room that was close to the 3rd floor delivery in the training set.

Because all the upper floors are identical, we don't try to estimate which floor we're on, and we don't consider it to be an error if the estimated floor is on a different floor, as long as the estimated floor is identical to the ground truth floor.

When the estimated position was on a different floor, I just set the error to be 10 meters. The error measure does not take orientation into account.

The mean error of the most likely pose that was estimated throughout the entire delivery was 2.45 meters.

An annotated graph of the mean and min position errors (in meters, x/y coordinates only) is shown below. The system is either close to 0 error, or it gets it completely wrong.

![image](https://cloud.githubusercontent.com/assets/1175286/10931227/9a527000-827a-11e5-954e-c54457317b27.png)

Delivery start: not surprising, since someone is standing in front of the robot.
Entering elevator: The system has an error of 10 meters for some time, which means it thinks it's on the wrong floor. The ground truth floor flips from 1 to 3 sometime while the robot is in the elevator.

Turning around in the hallway: I expected the system to get lost in the hallways, but it seemed to work fairly well. However, when the robot turns around quickly, it seems to get mislocalized. This might be due to blurring, I need to check.

Guest door open: It's not surprising that it gets lost here.

Entering elevator: Need to check on this, could be due to darkness / blurriness

In elevator: Probably has the right position, but wrong floor. 

Near the front desk: I was very surprised by the fact that the system gets lost near the front desk on the way back. It has very distinctive features and it should be seen in every delivery. This definitely needs more investigation.

A crude visualization of the ground truth and estimated paths is also included. The ground truth is shown in green, the estimated pose shown in blue. The blue dots often track the green dots closely. However, often, the blue dots go off into the corner of the first floor, or other locations.

![image](https://cloud.githubusercontent.com/assets/1175286/10931257/c6a6fc2a-827a-11e5-8b83-9f2604394030.png)

Filtering based on the robot's previous location should help remove outliers easily. There's no reason for the robot's position to jump by several meters, even if odometry information is off.

## More insight into vocabulary
The goal is to understand a little bit more about the vocabulary.

- What does it look like?
- How is it affected by vocabulary size?
- Can we do better clustering methods?

The image below shows a visualization of 300 words from a vocabulary of 10,000 words. There should be an "ideal" vocabulary size: too small and the words aren't coherent, too large and it will overfit words. A vocabulary size of 10,000 looks better than 100, but there are still a few words that are a little incoherent. The image is resized for bandwidth / privacy reasons.

![image](https://cloud.githubusercontent.com/assets/1175286/10931320/3c93d548-827b-11e5-9410-52cce8235091.png)

[Nister 2006](http://www-inst.eecs.berkeley.edu/~cs294-6/fa06/papers/nister_stewenius_cvpr2006.pdf) showed that having a very large vocabulary (e.g., 1M words) improved performance more than other factors. They also use a hierarchical k-means algorithm to do clustering.

## Reading: Nister 2006
[Scalable Recognition with a Vocabulary Tree](http://www-inst.eecs.berkeley.edu/~cs294-6/fa06/papers/nister_stewenius_cvpr2006.pdf)

This paper presents a method for indexing a vocabulary and a database. Currently, our unoptimized implementation of the database is slow to train, even at a relatively small scale, and it's worthwhile looking at alternative methods before the implementation gets too mature.

The method is to do a hierarchical k-means clustering. Instead of clustering a large group of descriptors into 10,000 words directly, it will cluster the descriptors into 10 sub-clusters. Then, for each sub-cluster, it will cluster the descriptors again into sub-sub-clusters, and so on.

In practice, they used a branch factor of 10, and stopped after 6 levels, for a total of 1 million leaf nodes. Their results show that having a large vocabulary size was an important factor to performance. All the variants of their system with a vocabulary size of 1M scored 86.5 - 90.6 in their evaluation, while all variants with a vocabulary size of 10K scored 70.1 - 86.

They consider other factors like distance metrics and IDF weighting. However, as previously noted, the main factor affecting performance was vocabulary size.

They note that their implementation was much more efficient than Sivic et al. It did take them 2.5 days in 2006 to build a database with all the frames of several movies, and they discuss databases with a million images.

I'm concerned about the hierarchical method, especially at the top level of the tree. If the entire dataset is clustered into 10 centers initially, I'm not sure if those clusters will really turn out to be meaningful. And if you go down the wrong path at the beginning, then you will not find a good match.

## Reading: Sunderhauf 2015
[Place Recognition with ConvNet Landmarks: Viewpoint-Robust, Condition-Robust, Training-Free](http://www.roboticsproceedings.org/rss11/p22.pdf)

This paper was suggested by Dieter. In this paper, they build on their [previous work](http://arxiv.org/pdf/1501.04158.pdf), showing that the 3rd layer of an off-the-shelf CNN trained on ImageNet provide good features for place recognition.

Their system involves the following steps:

1. Extract subsets of the image (aka landmarks) based on likelihood of being a useful object ([Edge Boxes](http://research.microsoft.com/en-us/um/people/larryz/ZitnickDollarECCV14edgeBoxes.pdf))
1. Extract 3rd layer ConvNet features from each landmark
1. Use random projections to reduce the dimensionality (optional)
1. Find matches in the database based on cosine similarity

They don't provide much detail into how they evaluate the images. However, if it is like the evaluation in their previous work, they have parallel videos of approximately the same thing, but with some appearance changes (day/night, seasons, viewpoint shift). For each frame in the test video, they look up the corresponding frame in the training video and see if it's within 5 frames of the ground truth. Even this is somewhat inferred from their writing, they aren't very explicit about the evaluation.

They found that their paper improves upon FAB-MAP, a visual vocabulary based system. Other dimensions they compared included:

- Extracting features from the entire image, or just the subsets from step 1.
- Extracting 50 subsets of the image or 100 subsets of the image.
- Using random projections or not

Generally speaking, using the subsets helped, having 100 subsets was best, and using random projections decreases performance, but not too badly.