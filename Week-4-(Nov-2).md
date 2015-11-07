# Week 4

## Updated experiments
I made the evaluation experiments elevator-aware. Because the map frame is different for different floors, the elevator is in a different position for each floor group. Now, the experiments know that a pose is in the elevator, no matter what floor it's on.

## Try convnet features
The goal is to use convolutional neural network features to represent an image or parts of an image, as in [Sunderhauf 2015](http://www.roboticsproceedings.org/rss11/p22.pdf).

### Elevator unaware trials
I did an initial trial where I extracted the conv3 features from the entire image and found the closest one in a database by cosine distance, as in the Sunderhauf paper. I found that the mean position error was not better than the bag of words matching in an identical experiment:  2.48 meters for the conv3 features instead of 2.45 for the bag of words features.

Using features from another layer, fc6, we get better performance (mean position error of 2.04). The plan is to keep both the bag of words vocabulary and the convnet features around, until we can run more large-scale experiments.

More work is needed to investigate the best layer to represent the image, see where the convnet representation fails, and see how performance is affected by more training data. One benefit of using convnet features is that the model is pre-trained, so there is no need to spend time to build a vocabulary.

### Elevator-aware trials
After accounting for elevators, we get the following results with the fc6 features:
- Average position error of the top result: 0.9422 meters
- Average position error of the best result out of the top 5: 0.6492 meters

With the visual vocabulary from 1-2 weeks again, we get:
- Average position error of the top result: 1.46 meters
- Average position error of the best result out of the top 5: 0.729.

An image of the fc6 performance on a test delivery file is shown below. The red spike on the right is due to a bug with the test data extraction - the elevator pose is in the wrong frame.
![image](https://cloud.githubusercontent.com/assets/1175286/11017043/bf7c5e34-8547-11e5-8e59-cf7630c19433.png)

## More insight into database matching
I wrote a utility that allows me to step through each query and see the lookup results, along with various stats about each. The image matching with fc6 convnet features is working well. In almost all the queries, the 5 matching images were nearly identical-looking.

The image below shows some of the places where the system had trouble doing visual localization. The database included 4 deliveries to the Aloft Cupertino (one to each floor), and the test data was a delivery to the 3rd floor.

![image](https://cloud.githubusercontent.com/assets/1175286/11017079/df7459ca-8548-11e5-9cc4-31ed8a15ab98.png)

Luckily, the image lookup is working very well. The challenges are what one might expect from doing a naive association between images and poses.

**Delivery start**
A person standing very close to the robot will look the same no matter where the robot is. In this case, the robot did a delivery to the first floor and captured images very similar to when the staff member started a delivery. These images were more similar to when the staff member started other deliveries in the database.

**Map switch in the elevator**
When the robot rides the elevator, it switches the map from one floor to another. The map switch can occur at any time in the elevator. In the test data, the map switch occurred before the elevator doors had closed on the first floor.

**Waiting at the door**
All doors look the same, especially when the door takes up the entire camera frame.

**In the hallway**
All the hallways on the upper floors look the same. This hotel also has 1st floor rooms, with similar looking hallways. The image matching worked quite well, but I picked an example where the matches looked the worst.

**Door open**
When the door opens, every guest will look different. And even if we pull up other images of guests opening doors, that doesn't mean that the pose estimate is correct, because those will all be at different doors.

**Docking**
The system localized the robot well during docking. However, this was another rare case where the images sometimes didn't match. The 4th and 5th results are images of the elevator, and not of the front desk. The 3rd image is a very good match, but the cosine similarity was hampered by the person standing at the desk.

These problems can be mitigated through the following methods:

- Collect more training data. We would capture more images of the lobby or other places with people in it and match the images appropriately
- Have a special case for the elevator. As long as the robot knows it's in the elevator, it doesn't matter what floor it's on.
- Initialize pose at the dock. Since someone will always be standing in front of it when they start a delivery, we don't want to get confused
- Track the robot's position over time. This allows us to get better estimates in places like hallways, which look the same from many different positions.

We can also aim for higher precision through two metrics:
- Cosine similarity threshold: this will help with people standing in front of the robot, since they won't look too alike.
- Ambiguity: If the top result and the 2nd result have similar cosine similarities, that suggests there's some ambiguity in the results. This would help with static environments where things are identical. For example, when looking at a door, the cosine similarities will be high, but so will the ambiguity.