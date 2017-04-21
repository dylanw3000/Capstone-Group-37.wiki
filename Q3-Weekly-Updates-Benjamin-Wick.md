**Week 1**

This week we're able to start tracking red objects and recording their X and Y coordinates using a webcam. We don't really know the units of these coordinates. We will need to do further research on this so we can figure out how to do the speed calculations. We are now trying to implement a speed algorithm that will help us calculate the velocity of the red ball we are tracking.

**Week 2**

So far this week we combined our depth map and our tracking into one main program. We ran into some issues where we needed to convert the bitmap image to a EmguCV MAT object so we can apply the tracking onto the image being captured from the Kinect. We figured this out and now we have Dylan doing some more research on the speed calculations. We split up roles to revamp the tracking, maybe using haar cascades, and we also have Alex and Dylan working on the speed algorithm.

**Week 3**

This week I worked on trying to use haar cascades but after more research I read that for simple objects, like a ball that is it not the best method. So for the lagging issue I'm going to try and draw rectangles instead of circles because the problem was with drawing circles. We also ran into problems where the development environment isn't working for Alex and Dylan and only my machine. As far as requirements go we are thinking we might not be able to finish the file saving and are shooting to just get the speed calculation working.