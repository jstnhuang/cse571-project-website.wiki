# CSE 571 project

Team members: Justin Huang

## Project description

This project is about using vision to mitigate mislocalizations on the Savioke Relay robot in hotels and other indoor environments. I am interested in both tracking the robot's location over time, and globally localizing the robot when needed (the "kidnapped robot" problem). My initial investigation focuses on place recognition with visual bag of words techniques.

Because the robot already has a solution for localization, the applications for this system would include:

- Detecting mislocalizations (lost odometry due to the robot being picked up, pushed, slipping, or driving over elevator thresholds)
- Detecting anomalous locations (the robot is taken outdoors or is covered)
- Rough localization when the robot is turned on
- Providing user-friendly pose suggestions when the robot is mislocalized

## Links
- [Related work](https://github.com/jstnhuang/cse571-project-website/wiki/Related-work)