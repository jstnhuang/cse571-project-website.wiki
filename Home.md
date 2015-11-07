# CSE 571 project

Team members: Justin Huang

## Project description

This project is about using vision to mitigate mislocalizations on the Savioke Relay robot in hotels and other indoor environments. I am interested in both tracking the robot's location over time, and globally localizing the robot when needed (the "kidnapped robot" problem). My initial investigation focused on place recognition with visual bag of words techniques, but now I am focusing on using features from a convolutional neural network to represent the images.

Because the robot already has a system for localization, the applications for this system would include:

- Detecting mislocalizations (lost odometry due to the robot being picked up, pushed, slipping, or driving over elevator thresholds)
- Detecting anomalous locations (the robot is taken outdoors or is covered)
- Rough localization when the robot is turned on
- Providing user-friendly pose suggestions when the robot is mislocalized

## Project updates and milestones
- [Week 1 (Oct 12)](https://github.com/jstnhuang/cse571-project-website/wiki/Week-1-(Oct-12))
- [Week 2 (Oct 19)](https://github.com/jstnhuang/cse571-project-website/wiki/Week-2-(Oct-19))
- [Week 3 (Oct 26)](https://github.com/jstnhuang/cse571-project-website/wiki/Week-3-(Oct-26))
- [Week 4 (Nov 2)](https://github.com/jstnhuang/cse571-project-website/wiki/Week-4-(Nov-2))

### Nov 20 milestone
The goal for the November 20 milestone is to demonstrate the feasibility of a visual localization system that takes the robot's previous position into account, as well as the visual information. I also want to show a demonstration of one of the applications for the system, such as mislocalization detection. We have recordings where the robot became mislocalized, and so it would be interesting to see if our system could help the robot recover.

## Links
- [Related work](https://github.com/jstnhuang/cse571-project-website/wiki/Related-work)