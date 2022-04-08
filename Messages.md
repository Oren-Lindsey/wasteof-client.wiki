## Get read messages
`wasteof.getReadMessages()` Gets your read messages. Parameters:
* None

## Get unread messages
`wasteof.getUnreadMessages()` Gets your unread messages. Parameters:
* None
## Get admin messages
`wasteof.getAdminMessages()` Gets admin messages, read and unread. Parameters:
* None

## Get messages count
`wasteof.getMessagesCount()` Gets the number of your messages. Parameters:
* None

## Mark messages as read
`wasteof.markMessagesAsRead(ids)` Marks messages as read. Parameters:
* `ids` An object containing message ids to mark as read. Ids can be obtained from `getUnreadMessages()`

## Mark messages as unread
`wasteof.markMessagesAsUnread(ids)` Marks messages as unread. Parameters:
* `ids` An object containing message ids to mark as unread. Ids can be obtained from `getReadMessages()`