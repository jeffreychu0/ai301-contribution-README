# Contribution [#]: [Issue Title]

**Contribution Number: 1** 
**Student:** Jeffrey Chu
**Issue:** https://github.com/dimensionalOS/dimos/issues/1627 
**Status:** Phase 4 Complete - PR Submitted!

---

## Why I Chose This Issue

When looking for issues, this project in particular sparked my interest because of its correlation to AI and Robotics. I have worked on robotics in high school under FRC and wanted to learn more about ROS and the software behind robots in the industry. The issue is labeled good for first time contributors, albeit being slightly complex. Personally, I feel up for the challenge though!

There were a few attempts made to try and make a change, but each attempt seems to be "vibe-codey" or ignored by the developers. Overall, it seemed like a pretty complex and interesting challenge that i felt up to tackling since it was noted as a first issue and is in fields I have some exposure to.

I have a pretty good understanding of the issue and what they are hoping to accomplish. However, I will be reaching out to them on some specific issues I may face while implementing some of my robotics background.

---

## Understanding the Issue

### Problem Description

This issue highlights a key factorization change. Currently, the transform trees used in dimos only supports the ROS version of TF Trees. This becomes problematic whenever we want to use rerun, a separate library that leverages transform trees.

The workaround that was created was that the developers hard-coded the TF Trees when running a rerun-bridge TF Tree. This prevents any issues whenever dealing with the different TF Trees that are generally faced. 

In order to fix this issue, we need to design the rerun-bridge workflow to run dimos tf services (and therefore convert the ros TF to the rerun TF)

### Expected Behavior

While running the rerun-bridge workflow, the rerun-bridge should run the standard TF trees built by dimos, naturally handling both the ROS tf trees and the rerun-bridge TF Trees

### Current Behavior

instead of handling the rerun tf trees properly, the tf tree is instead hard-coded, forcing rerun-bridge to use an incorrect TF tree since the current code does not support the rerun-bridge TF trees

### Affected Components

Primarily affects the rerun-bridge workflow and how it handles transform logic. It would also remove the hard-coded transform trees that are previously used in dimos

---

## Reproduction Process

### Environment Setup

I had also initially git cloned the entire repo, and it took over an hour to clone originally. This was because they leveraged github large file storage, which downloaded very slow with the standard git clone. They note that you shouldn't install the large files that are in the repo, which was what I should have tried before

While setting up the environment, I noticed that it does not run on windows (linux only), this means that I would need to install WSL or the equivalent to effectively run dimos

Additionally, the install of WSL took over 20 minutes since I had to download the Ubuntu OS version of WSL. Theres a pretty steep learning curve to the ins and outs of linux, which has been pretty difficult so far.

After installing WSL, there was still a major learning curve in how to setup Dimos to work on my machine, While trying to run it, various commands like apt failed.

After trying to run it on my machine, a major error occurred that could either be because of WSL or another issue. 

<img width="1118" height="707" alt="image" src="https://github.com/user-attachments/assets/4a677918-74bf-4b92-8af6-7a5fad9b6200" />

This error was resolved after re-creating the repo in the WSL environment instead of an external drive. With the external drive, there were permission issues associated with modifying contents in the windows-based drive using WSL. After moving it to the WSL environment, there were no longer any issues because WSL has full permissions to its own env.

After adjusting the WSL environment, I had successfully ran DimOS for the first time using their replay script. 

<img width="1919" height="1078" alt="image" src="https://github.com/user-attachments/assets/324b2f01-23e8-4e69-a8b1-7cfd16d4c545" />

### Steps to Reproduce

1. In the dimos terminal, run the command ```dimos --transport lcm rerun-bridge``` so that the rerun-bridge utility will run
2. In order for a TF tree to be visualized, we need to send a TF tree using the dimos CLI. using the command ```dimos --transport lcm topic send /tf "TFMessage(Transform(frame_id='world', child_frame_id='base_link', translation=Vector3(0, 0, 0), rotation=Quaternion(0, 0, 0, 1)), Transform(frame_id='base_link', child_frame_id='camera', translation=Vector3(0.2, 0, 0.5), rotation=Quaternion(0, 0, 0, 1)))"```, we can send a TF tree o
3. After running, we can see that a TF object that we had sent was uploaded, but the rerun-bridge does not correctly show any TF bridge on the world. This is the exact issue we are trying to fix

### Reproduction Evidence

- **Commit showing reproduction:** https://github.com/jeffreychu0/dimos/commit/0a18b91caac55c4ee818743705619cdf53574c81
- **Screenshots/logs:** 
<img width="1916" height="1073" alt="image" src="https://github.com/user-attachments/assets/215c7e86-9d2c-4ca1-94bf-5f8b9221bbd3" />

- **My findings:** After analyzing the rerun-bridge without any TF tree support, it's clear that the TF trees that are originally supposed to show up on the world just aren't working at all, even if they are send directly via dimos. Will have to take a look into how other workflows implement the tf trees and implement it in a similar way that they do.

---

## Solution Approach

### Analysis

So far, The biggest note on the root cause that I have recognized is that previously, a band-aid fix was used to solve issues cited in the issue. Particularly, the TF tree that is formed when running rerun-bridge, under dimos/robot/unitree/go2/blueprints/basic/unitree_go2_basic.py, is fabricated to be a "placeholder" and is not being updated, which was what I had seen when I began debugging the specific issue. 

### Proposed Solution

Instead of leaving placeholders for the TF tree under dimos/robot/unitree/go2/blueprints/basic/unitree_go2_basic.py, I should update the file to leverage the TF tree service and update everything under dimos/protocol/tf/tf.py. I would import it, update all of the commands so that it would use the items inside of tf.py, and then test to ensure that the TF tree will show up if I upload one via dimos.

### Implementation Plan

Using UMPIRE framework (adapted):

**Understand:** As it stands, the Dimos rerun-bridge service by itself does not update the TF trees automatically because of a mismatched configuration within the rerun-bridge service.

**Match:** Analyzing the other files within the system and how they leverage the TF service would be great, taking the way that they use the TF service and implementing that into the rerun-bridge standalone.

**Plan:** 
1. Remove any hard-coded TF trees that were previously added by the developers
2. Analyze the rerun.io implementation of TF trees, see how other services have implemented the TF tree service so that I could update it on the unitree_go2_basic blueprint
3. Determine if there are any tests that need to be created to ensure that this works, either by manually testing or creating tests that can be run to ensure it all works.

**Implement:** 
Branch: https://github.com/dimensionalOS/dimos/compare/main...jeffreychu0:dimos:feat/rerun-bridge-tf-reconstruction
Commit 1: Remove scaffolding for the hard coded TF trees that were formerly placed. https://github.com/jeffreychu0/dimos/commit/0a18b91caac55c4ee818743705619cdf53574c81
Commit 2: Implemented logic to fix the TF Chain based on TF messages. https://github.com/dimensionalOS/dimos/commit/568e11adec8d82b881515bf5b50ee82eb3a73dbb
Commit 3: Added vector visualization for standard rerun to debug code. https://github.com/dimensionalOS/dimos/commit/56cd3d2454891c5e57f72e956249395b9fe3e07c
Commit 4: Created test cases for running rerun-bridge https://github.com/dimensionalOS/dimos/commit/e414c4208ebe07f0c40ebbabb1f5b33a1e54c56b
Commit 5: merge to main (prevent merge conflicts) https://github.com/dimensionalOS/dimos/commit/580869d9d5bb45446b9088cabce82c6b6d014893
Commit 6: AI simplification of code https://github.com/dimensionalOS/dimos/commit/e81a2f14693190cb1521967028dbe51e77e7f348

**Review:** Overall, the commits follow the contribution guidelines. The big thing that they require is that you're able to describe the key changes and why they were made. As I analyzed each commit, I h

**Evaluate:** Through Commit 3, I had made a slight visual change that would make debugging the specific TF trees in rerun bridge easier to analyze as I made code changes. Now, whenever we run the code with an external TF script, the TFs will show up as vectors instead of not showing up at all in the original experiment

---

## Testing Strategy

### Unit Tests

- [X] test_tfmessage_logs_tree_shaped_entity_paths: Feed an TFMessage and determine if they read out the whole TF Tree including all parent frames
- [X] test_tfmessage_reanchors_when_parent_arrives_late: Can we connect a child TF to the parent TF if the parent comes after the child
- [X] test_tf_chain_stops_on_cycle: will a cyclic graph cause issues for the TF trees
- [X] test_tfmessage_throttling_keeps_feeding_the_tree: Prev there was a throttle created on the TF messages, will that throttle prevent issues when finding tf trees?

### Integration Tests

- [X] With the new implemented rerun-bridge code, does any of the integration tests in functional workflows have issues? (all tests passed)

### Manual Testing

By running dimos rerun-bridge and creating an external TF communication pipeline, I determined if the TF trees were being drawn in rerun as the messages were being received. After running, I confirmed that they were being drawn properly.

---

## Implementation Notes

### Week [8] Progress

Removed the blueprint's go2 interface, assumed that by removing it, there would be nothing else using it. (This was later proven wrong in testing)

### Week [9] Progress

- Leveraged AI to begin scaffolding a general solution. While developing, it ended up making a bunch of unnecessary changes (it was trying to own the project with its own optimizations).

Ex: it completely modified the workflow for the throttling into a bunch of new methods since it thought that was optimal. 

After making sure everything worked, I modified the code back to minimum changes necessary to make the specific issue resolved. 

### Code Changes

- **Files modified:** 
    dimos/msgs/tf2_msgs/TFMessage.py, 
    dimos/visualization/rerun/bridge.py, 
    dimos/visualization/rerun/test_tf_bridge.py
- **Key commits:** 
    Commit 2: logical fix impl. https://github.com/dimensionalOS/dimos/commit/568e11adec8d82b881515bf5b50ee82eb3a73dbb, 
    Commit 3: Vector visualization fix: https://github.com/dimensionalOS/dimos/commit/56cd3d2454891c5e57f72e956249395b9fe3e07c, 
    Commit 4: test case creation: https://github.com/dimensionalOS/dimos/commit/e414c4208ebe07f0c40ebbabb1f5b33a1e54c56b, 
    Commit 6 Simplification using AI tools https://github.com/dimensionalOS/dimos/commit/e81a2f14693190cb1521967028dbe51e77e7f348]
- **Approach decisions:** 
    There were a few specific approaches I had done to make this PR finalized. First, as an initial test, I had used AI to understand exactly what it is I needed to accomplish. I needed to figure out the exact bridge file that needed to be modified, the specific changes that needed to be made so that the code would work, etc. After coding with the Ai agent, I ended up getting lost in some of the specific details it created since it became very verbose. One of the contributing guidelines is to be able to explain every line of code in the repo, which was why I asked AI to simplify it down to the bare minimum points. Instead of making premature optimizations, it'd be better to take steps one at a time and follow the code conventions prev. developers have built up themselves. 

---

## Pull Request

**PR Link:** https://github.com/dimensionalOS/dimos/pull/3371

**PR Description:** 

## Contribution path

- Linked issue or discussion: DIM-721 / #1627  / https://github.com/dimensionalOS/dimos/issues/1627

## Problem

Within the rerun-bridge standalone workflow, the TF trees that are generated are hard-coded based on the unitree blueprints. They don't leverage the TF tree service and lead to broken TF trees that aren't generated whenever the rerun-bridge is ran by itself

## Solution

<!-- What you changed and why this approach -->
<!-- Key design decisions / tradeoffs -->
<!-- Keep it high-signal; deep planning belongs in the issue. -->

- Created a variable for axis-length within rerun-bridge to visualize TF changes (invisible otherwise)
- Setup rerun-bridge to connect chaining TF paths from TF messages together to formulate the final TF tree
    -> Within the TODO / issue, it stated that the TF service has a function to rebuild the TF trees. However, it was missing functionality to find the parent through directed ancestry, The new methods in rerun-bridge are there to perform that missing functionality
- Created tests to verify TF trees are created properly even with throttling or chaining issues

## How to Test

GUI Test: 
dimos rerun-bridge

NOTE: the GUI test will only showcase the TF trees if another process (a script, for example) is publishing it to the rerun service. 

Test Suite: 
.venv/bin/pytest dimos/visualization/rerun/test_tf_bridge.py -q

## AI assistance

Claude Code with Opus 5, Wrote all code while being supervised on the changes it made

## Checklist

- [X] I have read and approved the [CLA](https://github.com/dimensionalOS/dimos/blob/main/CLA.md).


**Maintainer Feedback:**
- [Date]: [Summary of feedback received]
- [Date]: [How you addressed it]

**Status:** Awaiting Review

---

## Learnings & Reflections

### Technical Skills Gained

I learned a lot about setting up open source projects and working with code that I have never seen before, primarily having to understand the key elements of a code base I've never used before and trying to implement them into a workflow that I am developing with.

### Challenges Overcome

Getting the project started and the repo setup was personally the hardest thing for me, felt like I was running into issue after issue trying to setup WSL properly. 

Getting a lot of feedback from peers on how to use WSL and other stuff really helped for this specific scenario

Additionally, using AI to try and understand the code base while letting it write out a majority of the code felt really tricky for me, particularly determining what outputs are good or bad based on the level of stuff it adds. While developing, I had a lot of bloating issues where the AI system would create brand new methods for no reason. 

I think that as I do more open source contributions, getting a good flow of working with AI tools will be increasingly important so that I don't end up having to backtrack in the commits as often

### What I'd Do Differently Next Time

1. Leverage AI to understand the problems, while making as many minimal changes as possible. It'd be better if AI doesn't generate a bunch of new functions for something that was already implemented
2. Creating a more succinct plan before coding: While developing, it was hard for me to follow with the Ai since my plan wasn't very strong. I should know what I want to have changed before AI changes it all. 

---

## Resources Used

- PR's from prev. developers that had failed or were not pushed of the first contributions
- Youtube videos on how to use WSL
- rerun documentation
- WSL documentation
