# TiddlyWiki5 MultiWikiServer

## How the server classes work together

This implements a server that abstracts the various HTTP protocols into a single request state object which it then hands out to the routes.

- **Streamer** abstracts away the difference between HTTP/1.1 and HTTP/2 to allow both to be handled transparently. 
  - Normalizes the request and response into a single class. 
  - Currently it doesn't support push streams, but we could change that.
- **Listeners** handle the server listener and send requests they recieve to the router.
  - ListenerHTTP: Sets up and handles HTTP requests using the http module.
  - ListenerHTTPS: Sets up and handles HTTPS requests using the http2 module (with http1.1 support).
- **Router**
  - **Router**: The main server instance. Handles route matching and sets up a state object for each request.
  - **StateObject**: Contains everything routes have access to, including a database connection for the route to use. 
  - **AuthState**: Contains all authentication logic and is called at various points in the request process. It may throw at any time to abort the request.

## Thoughts on routing

Routing generally works well, but the current routes are all strictly path based. They mix various concerns into one module based on path similarities. 

I think it would be a lot more streamlined to separate the concerns into different sections. Each of those would operate as their own submodule. 

Why? Because this is how complicated permissions can get:

- **Auth** determines who the user is.
  - Auth adapters that connect third-party auth services, with fields like profile pic, display name, email, etc.
  - Auth strategies like session cookies or access tokens.
  - Login and registration forms, email and phone interactions, etc.
- **Users** contains all the code for changing what the user is allowed to do.
  - List of users, with tabs for pending, roles, etc.
  - Handle user registrations and initial setup.
  - Manage sharing and collaboration permissions: [Roles](https://github.com/Arlen22/TW5-MWS/wiki/Roles) (eventually)
- **Recipes** shows the user their available recipes and lets them create or modify.
  - Allow the user to manage their own recipes and bags.
  - Admins can define scoped bags which are added to recipes based on the user's role.
- **Wikis** contains all the code that runs when accessing the wiki itself.
  - Tiddler saving and loading based on the recipe instructions.
  - Uploads and other third-party integrations requiring server support.

## Users

see AWS Cognito (aka auth) and AWS IAM (aka roles).