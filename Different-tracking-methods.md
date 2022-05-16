# OUT DATED

## This page will describe what the current 2 different tracking methods are and what pros and cons they have to help you choose the best one.

**Method 1: InceptionNet**
This method was the first implemented model, it uses a machine learning algorithm to detect the pupil and track it. 

**Pros:**

Easier to setup

Provides decent quality tracking in varying lighting conditions and camera positions

**Cons:**

Has medium to heavy performance impact on gpu

Generally can only be run on a Nvidia GPU


**Method 2: RANSAC**
This is the second method implemented
Provides much lighter weight processing without Nvidia GPU required.

**Pros:** 

Less hardware impact

Faster to load

Provides as good as or better performance as InceptionNet

**Cons:**

Well positioned IR emmiters is needed for best result

Requires some tweaking to get the best experience


