## Get user data
`wasteof.getUserData(username)` Gets data about a user. Parameters:
* `username` Username to get

## Get the posts made by a user
`wasteof.getPostsOfUser(username, page)` Gets the posts made by a user. Parameters:
* `username` The user who is following the other user
* `page` The page of posts to get

## Get the feed of a user
`wasteof.getFeedOfUser(username)` Gets the feed that a user sees. Parameters:
* `username` Username to get

## Toggle following a user
`wasteof.toggleFollow(username)` Toggle following a user. Parameters:
* `username` Username to follow/unfollow

## Get followers of a user
`wasteof.getFollowersOfUser(username)` Gets the followers of a user. Parameters:
* `username` Username to get

## Get following of a user
`wasteof.getFollowingOfUser(username)` Gets the users a user is following. Parameters:
* `username` Username to get

## See if a user is following another user
`wasteof.seeIfUserIsFollowingOtherUser(username1, username2)` See if a user is following another user. Parameters:
* `username1` The user who is following the other user
* `username2` The user who is followed by the other user

## Get profile picture of a user
`wasteof.getProfilePicture(username)` Gets the profile picture of a user. Parameters:
* `username` Username to get

## Get the banner of a user
`wasteof.getBanner(username)` Gets the banner of a user. Parameters:
* `username` Username to get

## Make wall comment
`wasteof.makeWallComment(content, username, parent)` Gets data about a user. Parameters:
* `content` Can be html or plain text
* `username` User page to post on
* `parent` Comment to reply to. Set to null for none

## Get wall comments
`wasteof.getWallComments(username, page)` Gets the comments on a user's wall. Parameters:
* `username` User page to get
* `page` Page of comments to get

## Set bio
`wasteof.setBio(content)` Sets your bio. Parameters:
* `Content` Text to set your bio to.

## Get username from id
`wasteof.getUsernameFromId(id)` Gets a username from an id. Parameters:
* `id` The id of the user to get

## Check if a username is available
`wasteof.checkUsername(username)` Checks if a username is available and if it's allowed. Parameters:
* `username` The username to check