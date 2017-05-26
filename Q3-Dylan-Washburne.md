Week 2:

In the previous week, we had a good number of new developments.  We were able to make the object tracking perform correctly for objects with the color red, and we have begun implementing that alongside the depthmap.  The implementation to make it coincide with the depthmap is not yet complete, but quite frankly at this point the progress we have made is good enough for me.

The main difficulty here is that we are still moving slower than we should, for our point in the term.  We have accepted that and been working hard to try and approach where we need to be.

Coming up, we are preparing to update our poster for expo (and the assignment where we need to update it), as well as once again sending a message to our client on how we are modifying the project requirements.

Week 3:

This week we received some small red stress balls to work with as objects for the video to focus on.  They appear to work well enough, although there are still some issues inherent in the program.  We are hoping to resolve them well enough for our expo presentation to be workable.

We also did poster reviews for extra credit in Kirsten's office.  To be frank, we knew our poster was a bit terrible going in.  That said, we got extremely good feedback from the other group on how specifically to improve the poster.  I feel we can make it look good by expo, so I am happy with the meeting.

I am still worried that we may not be able to fix everything by expo.  I don't exactly have a plan for us being unable to do this, but it is my largest current concern for this project.

Week 4:

This week, we completed a method to take the xy coordinates in the color image, the image which does the object recognition and tracking, and use those coordinates to look up the z distance away from the camera through the corresponding coordinates in the depthmap.  This allows us to automatically locate the center of an object, and determine its precise point in space every frame.

From there, I was able to integrate some formulas to calculate velocity, half through knowing the Pythagorean theorem, and half through fiddling with data of a tracked ball at various depths to understand how many pixels it translates horizontally, based on its distance from the camera.  Naturally, an object farther away travels fewer pixels horizontally than an object up close, when translating the same distance in the real world.

Coming up, we still need to hammer out a few issues before the code freeze.  We are also actively working on touching up the poster before it gets turned in.  We have already gained client approval, but we are looking for more minor isues at this point like visual spacing of text boxes (and only to a minor degree, nothing that would change the poster in any significant manner).

Week 5:

Code freeze hit on Monday.  We were working nearly until the deadline to submit what we felt could be a "complete" product.  Granted, we completed most everything before this point, but the last-minute things were more of the small-scale issues which we felt should be featured in a "release".

We also submitted the poster and completed all the individual paperwork required to present at the expo.  It was really just busywork, so it was completed in good time.

Since the code freeze hit and we have essentially "submitted" our project, we have actually let ourselves not meet up as often this week.  I believe this to be a temporary measure, partially because there are also midterms, but we will be working again to complete the grading assessment paperwork before that is due.  We plan to meet over the weekend to bang most of that out.

Week 6:

No major breakthroughs have happened this week.  To be brutally concise, we have not worked on the actual project in any significant capacity.  This is mostly because of other events in each of our lives, notably midterms.  It is also notably because we have been working on the "midterm" progress report.

The midterm still has to be completed.  We are catching back up on the paperwork to reflect our actual state of affairs, relative to the previous progress report last quarter.  Unlike the last 6 months, we actually have a product to show off for this.  This will likely lead to more time spent making the video, to represent what has been completed.

Week 7:

Expo happens this week.  I think we are as prepared as we will ever be, and I'm honestly just waiting for it to be over.  I am sure within 90% tolerance that it will go smoothly, with probably a couple of people causing minor trouble, but nothing showstopping.

Week 8:

Expo was last week.  Overall I would say it went about as well as expected, though I do wish in retrospect I had packed some different shoes, more aligned to standing in place.  Since then, we have not met up in any major capacity regarding capstone, even though we still meet for other class projects.  I don't know about Alex and Ben, but I think we are all fairly satisfied with how the expo went.

Looking back, there are a number of things I would have done differently this term.  For whoever is reading this, this is where I am beginning the retrospective questions.

If I were to redo this from the fall term, I wouldn't change much from the fall term until we hit the requirements document.  There, I would say that we should have promised way less.  Of course, we slashed it down to a moderate size as time passed, which I would also say is the biggest thing I learned.  I never before realized how often people in the industry would have to go back and tell the client they were cutting features.

In the future, I can see myself using a number of the delegation skills I honed over this term.  My programming skills weren't really the largest factor over the project, though I did learn a few new things.  Rather, the ability to work with the team and figure out the work loads was the most important skill I had to use nearly every time we met.  I suppose you can also say this is what I learned from my teammates, because I can confidently say that all of my notable gains in skill from this project came from interacting with the team.

I liked that the project was truly us building an application from the ground up, with no preexisting code base, though that's a double edged sword because I know any job I acquire will want me to implement on an existing system instead of building my own, and I would have preferred to work on something existing so I could get more real experience.

If I were the client for the project, I am not sure if I would be satisfied with the work done.  On the one hand, we delivered a working proof-of-concept at the quality you might expect from recruiting random college undergrads who have never had a job, but simultaneously we could have created something of higher quality that runs better with better market applications.  Though, I also think the project itself wasn't exactly that aimed at top-end market applications anyway.

Were this project to be continued next year, I think they could get good progress by optimizing the object recognition algorithm because that's where all the processing is going, and from there expanding the objects it can recognize.  They could even scale up to a higher quality camera with higher range to expand the applications the product would be viable in.