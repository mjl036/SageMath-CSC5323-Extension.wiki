# How should I add changes to this repository?
## Disclaimer!
**This section is primarily for use by the graduate students working on this project while it is active. As this is a public repository, it's not impossible someone may eventually want to revive it or extend it further in the future. Obviously, that is more than welcome, but this section may be more surface level than the documentation you are looking for. There should be more in-depth documentation further in this wiki.**

## Where to work.
This repository has two primary branches (the sections where a specific version of our code is stored). These branches are 'Main' and 'Development'.

### Main
This is the primary **functional** version of our code. Nothing should ever enter main unless it has been tested as well as we can reasonably test it. This should basically represent our 'release' version, or the version of our code that we are happy with showing people. Working features, minimal bugs, that sort of thing. Naturally, it's just a direct copy of the original Sage Math (at the time of writing and start of our first sprint). This shouldn't change until we have working features to implement (ideally at the end of each sprint).

### Development
This is the primary 'working branch' that we will be making additions to. We will likely splinter off smaller branches from here to develop individual features, and merge them back in as they are completed. Ideally, Development is mostly used to combine our work, and therefore should also be *relatively* stable, but we expect some amount of issues during integration here. This branch will mostly server to give us an environment to iron out issues with out features before they are dedicated to our Main branch.

## How to work.
Of course, how we each do our work individually is mostly up to us, but we should agree on some basic systems to help ease the integration of our work. Some basic things I think are easy, but important, to implement are individual working branches, etc... (WIP)

### Separate working branches
This one is easy. Basically, when we start a new user story we should also create a new branch from Development, likely named after who's working on the branch and what feature they're working on (for example, 'Michael - GUI Foundation'). This will help us gradually add each feature to Development, integrate them, then merge them into main.

This is easy to do, you will simply navigate to the 'Code' tab under the name of the repository and find the 'branches' tab above the file list. Click on it and it will take you to a branches page. On this page you can click the green 'New Branch' button on the right to create a new branch. You will be prompted to name it, choose the repository to take from (we will use this repo, not the original SageMath repo) and the existing branch you are splitting from (we will almost always choose the 'Development' branch here). (I will try and add a video or gif to this section to help visualize this...)