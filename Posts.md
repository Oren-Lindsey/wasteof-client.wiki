## New post
`wasteof.post(content, repost)` Make a new post. Parameters:
* `content` Can be html or plain text
* `repost` Id of post to repost

## Edit post
`wasteof.editPost(id, content)` Edits one of your posts. Parameters:
* `id` Id of post to edit
* `content` Can be html or plain text

## Report post
`wasteof.reportPost(id, reason)` Reports a post. Parameters:
* `id` Id of post to report
* `reason` Reason why the post should be reported

## Delete post
`wasteof.deletePost(id)` Deletes one of your posts. Parameters:
* `id` Id of post to delete

## Love post
`wasteof.toggleLove(id)` Toggles whether or not a post is loved. Parameters:
* `id` Id of post to love

## Post and love
`wasteof.postAndLove(content, repost)` Make a new post and then love it. Parameters:
* `content` Can be html or plain text
* `repost` Id of post to repost

## Pin a post
`wasteof.pinPost(id)` Pins a post. Parameters:
* `id` Id of post to pin

## Unpin a post
`wasteof.unpinPost(id)` Unpins a post. Parameters:
* `id` Id of post to unpin

## Get post data
`wasteof.getPostData(id)` Get data about a post. Parameters:
* `id` Id of post to get

## Check if a user loved a post
`wasteof.checkIfUserLovedPost(id, user)` Checks if a certain user loved a post. Parameters:
* `id` Id of post to check
* `user` User to check