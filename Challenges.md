### Challenge #1:

 The most challenging part of the project was constructing the friendships system.

I needed to create two different tables (friend requests and friendships) and create many through associations to grab information such as friend requesters, requested friends, and friends. An accept or decline of a friend request would result in the friend request entry getting deleted. On accept, I needed to perform an active records transaction to create the friendship entry and it’s inverse, and then delete the friend request entry. Creating the backend for this was also only half the work; creating the dynamic (add friend, remove friend, send request, request sent, confirm request, add/deny friend request) proved to take just as much time. In order to get the button to rerender and display the correct information, I needed the users state to have the ids for friend requesters, requested friends, and friends, and create boolean relationships for each button action.

After spending 3 days working out the system and polishing the button, I was able to get it to fully work.

### Challenge #2:

Another challenge was getting the dynamic session errors when signing up.

In the back end, I needed to create custom messages for each of the fields, and then send them back as errors rather than errors with full messages because I needed to key into each specific error to target the correct field. In the front end, I tried to make this work using purely react. I needed to have a touched and errors state for every single field (12 states total) and onBlur and onTouch listeners. I also needed to interpolate all of the class names to make them display dynamically and conditionally. Finally, once the errors were able to be displayed I needed to style them inside arrowed bubbles and have each of them absolutely positioned relative to the input fields.

It took a lot of work but I was able to get it to be fully functional.

### Challenge #3:

The third challenge was grabbing the information that I needed to get the post and comments to work properly and prevent n+1 queries.

Grabbing the posts in the timeline meant needing to grab all of the posts that were created in that user’s timeline whether it was made by the own user or a friend. I needed to query all of the posts that belonged to that user’s timeline, grab the authors information for the post/comments, reverse them so that the latest post/comment comes first, and construct the jbuilder where there would be a payload for posts and comments. To improve efficiency, the posts would only have an array of comment_ids so that the comments would all be keyed in during the mapping. In the feed, I needed to query all of the posts that belonged to the current user, including the current user’s posts and display them by reusing the timeline’s component.

I was also able to fully implement this feature and it also took a lot of time to get it to work.