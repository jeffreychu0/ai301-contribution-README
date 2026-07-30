# Contribution [#]: [Issue Title]

**Contribution Number: 1** 
**Student:** Jeffrey Chu
**Issue:** https://github.com/dimensionalOS/dimos/issues/1627 
**Status:** Phase 2 Complete - Phase 3 in progress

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
Commit 2: 

**Review:** [Self-review checklist - does it follow the project's contribution guidelines?]

**Evaluate:** [How will you verify it works?]

---

## Testing Strategy

### Unit Tests

- [ ] Test case 1: [Description]
- [ ] Test case 2: [Description]
- [ ] Test case 3: [Description]

### Integration Tests

- [ ] Integration scenario 1
- [ ] Integration scenario 2

### Manual Testing

[What you tested manually and results]

---

## Implementation Notes

### Week [X] Progress

[What you built this week, challenges faced, decisions made]

### Week [Y] Progress

[Continue documenting as you work]

### Code Changes

- **Files modified:** [List]
- **Key commits:** [Links to important commits]
- **Approach decisions:** [Why you chose certain approaches]

---

## Pull Request

**PR Link:** [GitHub PR URL when submitted]

**PR Description:** [Draft or final PR description - much of the content above can be adapted]

**Maintainer Feedback:**
- [Date]: [Summary of feedback received]
- [Date]: [How you addressed it]

**Status:** [Awaiting review / Iterating / Approved / Merged]

---

## Learnings & Reflections

### Technical Skills Gained

[What you learned technically]

### Challenges Overcome

[What was hard and how you solved it]

### What I'd Do Differently Next Time

[Reflection on your process]

---

## Resources Used

- [Link to helpful documentation]
- [Tutorial or Stack Overflow post that helped]
- [GitHub issues or discussions that helped]
