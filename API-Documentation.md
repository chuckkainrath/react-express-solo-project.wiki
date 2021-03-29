# API-Route
## MessageBoard
An authorized user can access and create messages as well as replies.

    * GET    /api/groups/:groupId/message-board
    * POST   /api/groups/:groupId/message-board
    * GET    /api/groups/:groupId/message-board/:messageId
    * POST   /api/groups/:groupId/message-board/:messageId


## Calendar
An authorized user can access, edit and create entries.

    * GET    /api/groups/:groupId/calendar
    * POST   /api/groups/:groupId/calendar
    * PUT    /api/groups/:groupId/calendar/:id

## To-Do
An authorized user can access and create to-do groups and items as well as complete tasks and delete them.

    * GET    /api/groups/:groupId/todo
    * POST   /api/groups/:groupId/todo
    * POST   /api/groups/:groupId/todo/:todoGroupId
    * PUT    /api/groups/:groupId/todo/:todoGroupId
    * PUT    /api/groups/:groupId/todo/:todoGroupId/:taskId
    * DELETE /api/groups/:groupId/todo/:todoGroupId
    * DELETE /api/groups/:groupId/todo/:todoGroupId/:taskId

## Group Create And Invite
An authorized user can create a new group

    * POST   /api/groups/
    * GET    /api/groups/:groupId
    * DELETE /api/groups/:groupId/:inviteId