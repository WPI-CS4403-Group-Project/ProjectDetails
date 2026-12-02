# ProjectDetails

For this project, we decided to look at AI created websites. We gave 3 Claude AI models (Sonnet 5.5, Opus 5.5, Fable 5.2) the same prompt:

Create a commercial messaging platform called FishMessaging. 
Features:
- Users can create an account.
- Users can message other users they are friends with.
- Users can send friend requests to other users.
- Users can search for other users by username.
- Messages logs between users are saved.
- Users can only message one user at a time.
- Messages can be edited or deleted after they are sent.
- Users can see if their most recent message has been read by the other user.
- Users have profile pictures, which they can upload from their device.


We wanted to see if there was any difference between the models, if there were worse security problems on lower tier models and what the differences would be.
We didn't want to let Claude know we were testing, and so we made sure our accounts didn't have anything about us in memory and we acted like what we believed a user might, someone who knows nothing about coding but wants to create a commercial website. We also used a Claude pro subscription so it could write code directly into the folder, without us having any input.
We also then asked it to analyze the websites and find any potential security vulnerabilities. 

Findings:
There were differences in the results, but a few vulnerabilities were common across 2 or all of the sites. We did not find a noticeable difference in the severity of vulnerabilities between lower and higher tiers. There were also a couple that appeared in Sonnet and Fable, the lowest and highest tiers which also indicates that the model doesn't matter as much when it comes to bugs.  

The attack we chose to demonstrate:

A possible defense:
