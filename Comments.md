## New comment
`wasteof.postComment(id, content, parent)` Posts a new comment. Parameters:
* `id` Id of post to comment on
* `content` Can be html or plain text
* `parent` Id of comment to reply to. Set to `null` for none

## Delete comment
`wasteof.deleteComment(id)` Deletes a comment. Parameters:
* `id` Id of comment to delete

## Get comment data
`wasteof.getCommentData(id)` Gets data about a comment. Parameters:
* `id` Id of comment to get

## Get comments on a post
`wasteof.getCommentsOfPost(id, page)` Gets comments on a post. Parameters:
* `id` Id of post to get
* `page` Page of comments to get

## Get replies to comment
`wasteof.getRepliesToComment(id, page)` Gets replies to a comment. Parameters:
* `id` Id of comment to get
* `page` Page of replies to get