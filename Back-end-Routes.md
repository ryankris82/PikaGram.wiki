# USER ROUTES
- GET /api/users - Get list of all users
- GET /api/users/:userId - Get a single user #userId
GET /api/users/:userId/followers - Get the followers of a user
GET /api/users/:userId/following - Get the following of a user
POST /api/users/:userId/following/:followingId - Follow a user
DELETE /api/users/:userId/following/:followingId - Unfollow a user

POST /api/users/ - Sign up at new user
PUT /api/users/:userId - Edit new user
DELETE /api/users/:userId - Delete User

# POST ROUTES
GET /api/posts/postId - Get a post
POST /api/posts/ - Create a post
PUT /api/posts/postId - Edit a post
DELETE /api/posts/postId - Delete a post

GET /api/posts/user/:userId/- Get the posts of a user
GET /api/posts/followers/userId - Get the posts of people you follow

POST /api/posts/postId/comments - Create a comment
DELETE /api/posts/postId/comments/commentId - Delete a comment

POST /api/posts/postId/likes - Create a like
DELETE /api/posts/postId/likes/likeId - Delete a like








HTML
GET / - Root element at StaticPagesController#root

API
Users (users)
Api::UsersController

GET /api/users - Get list of users at #index
GET /api/users/:user_id - Get a single user at #show
POST /api/users - Sign up at #create

Sessions
Api::SessionsController

POST /api/session - Sign in at #create
DELETE /api/session - Sign out at #destroy

Servers (servers)
Api::ServersController

GET /api/servers - Get list of servers at #index
GET /api/servers/:server_id - Get a single server at #show
POST /api/servers - Create server at #create
DELETE /api/servers/:server_id - Delete owned server at #destroy
PATCH /api/servers/:server_id - Update owned server at #update

Server Sessions (server_users)
Api::ServerSessionsController

POST /api/server_sessions - Join server at #create
DELETE /api/server_sessions/:server_session_id - Leave server at #destroy

Channels (channels)
Api::ChannelsController

GET /api/channels - Get list of channels at #index
GET /api/channels/:channel_id - Get a single channel at #show
POST /api/channels - Create channel on server at #create
DELETE /api/channels/:channel_id - Delete channel on server at #destroy
PATCH /api/channels/:channel_id - Update channels at #update

Messages (messages)
Api::MessagesController

POST /api/channels/:id/messages - Create message at #create
DELETE /api/channels/:id/messages - Delete message at #destroy
PATCH /api/channels/:id/messages - Update message at #update

Reactions (reactions)
Api::ReactionsController

POST /api/react - Create reaction at #create
DELETE /api/react/:id - Delete reaction at #destroy
PATCH /api/react/:id - Update reaction at #update

Message Reactions (message_reactions)
Api::MessageReactionsController

POST /api/messages/:id/react - Create message react at #create
DELETE /api/messages/:id/react - Delete message react at #destroy









Server Roles (roles)
Api::RolesController

GET /api/server/:server_id/roles - Get list of roles at #index
GET /api/server/:server_id/roles/:role_id - Get a single role at #show
POST /api/server/:server_id/roles - Create role at #create
DELETE /api/server/:server_id/roles - Delete role at #destroy
PATCH /api/servers/:server_id/roles - Update roles at #update

User Roles (user_roles)
Api::UserRolesController

GET /api/server/:server_id/users/:user_id/roles - Get list of user roles at #index
GET /api/server/:server_id/users/:user_id/roles/:role_id - Get a single user role at #show
POST /api/server/:server_id/users/:user_id/roles - Create user role at #create
DELETE /api/server/:server_id/users/:user_id/roles - Delete user role at #destroy
PATCH /api/servers/:server_id/users/:user_id/roles - Update user roles at #update