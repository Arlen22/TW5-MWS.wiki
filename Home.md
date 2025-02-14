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

- **Auth** determines who the user is.
  - Auth adapters that connect third-party auth services, with fields like profile pic, display name, email, etc.
  - Auth strategies like session cookies or access tokens.
  - Login and registration forms, email and phone interactions, etc.
- **Users** contains all the code for changing what the user is allowed to do.
  - List of users, with tabs for pending, roles, etc.
  - Handle user registrations and give starting permissions.
  - Manage sharing and collaboration permissions (owners, editors, viewers, etc).
- **Recipes** shows the user their available recipes and lets them create or modify.
  - Allow the user to manage their own recipes and bags.
  - Admins can define scoped bags which are added to recipes based on the user's role.
- **Wikis** contains all the code that runs when accessing the wiki itself.
  - Tiddler saving and loading based on the recipe instructions.
  - Uploads and other third-party integrations requiring server support.

## Roles

These are thoughts on the subject. This is not implemented yet and it may end up looking a bit different. Even though it sounds like I'm expecting this to be some kind of public document sharing platform, the setup actually has multiple use-cases within a single organization that are just as complicated. For instance, in a company, department heads could be organizations, department managers as managers, and everyone else as users. Every user also has their own implicit "organization" profile.

### Groups

A short list of options in a JSON file alongside the database (or with the database settings) which determines some permanent settings. 
  - Whether admins can change user email address or oauth identity and set user passwords (account takeover).
  - Whether admins can view site content unrestricted (account privacy).
  - The max visibility that admins can set.
  - Enable manager role (some people don't need this much complication).
  - Whether user role can be given permission to edit recipe (it can be abused).
  - The default default visibility (before orgs change it).
  - Decide whether users can create extra orgs or only admins.

### There are multiple roles

- **admin** - Can handle user problems, change site-wide settings, etc.
  - Despite being able to set the max visibility, they cannot force a change in visibility. 
- **organization** - A user account which wants to delegate access. Can set manager permissions, and do manager stuff.
  - This could be an IT administrator, a game streamer with an org, or just a normal user. 
- **manager** - Can create recipes, assign users, etc. Can set user permissions.
  - Department managers, stream moderators, org officers, or anyone else who is helping to manage.
- **user** - Can access wikis according to their defined permissions. See the four visibility levels below.
  - Everyone else who has a known identity and has been added to the user list. 
- **auth visitor** - Visitor not in the org's user list.
- **anon visitor** - Visitor not signed into the site.

At each level there are visibility settings which determine how widely a recipe is allowed to be shared. Admin, org, manager, and user each have their own **max** visibility set by the level above them. **Organizations** can set the **default** visibility.

### There are four permission levels within the wiki

- **admin** - can modify the recipe
- **writer** - can edit the tiddlers in the recipe
- **reader** - can view the tiddlers in the recipe
- **none** - access denied.

## TypeScript

Everything needs to be strongly typed. When done right, bugs are rare, and code usually just works. There are many times where I've spent days writing a massive amount of code to implement a new feature or rearchitect something, and it runs the first time. 

At first the temptation is always to try to make Typescript allow all of Javascript's dynamic typing, but not everything that can be done in Javascript always should be done. I've found that it is much simpler to just work with Typescript's typing the way it prefers. That tends to be a lot of objects and interfaces, clear separation of concerns, and strictly rigid type signatures.

- Null is the negative of an object. False is the negative of true. If you want to indicate the absence of an object, use null. You can also make some properties optional, or use a union type to indicate two possible scenarios.  
- Rather than trying to put optional arguments in the middle of a function, for instance, it's better to have an options object at the end, or second to last if you need a callback, and then just always leave it there. Don't make options optional and then put the callback there instead if you don't specify options. It doesn't work well. 
- Speaking of callbacks: **Promises!**
- It often works better to have a separate function for each call signature. Javascript doesn't police overloads at all, and Typescript isn't very flexible with all the things people try to shove into their functions. If you need to loop over an array or an object, it's usually better to have loopArray and loopObject. If you actually need it to support both, you probably want to use `(Array.isArray(e) ? e : Object.entries(e))`.

But while it may be less flexible, it is a lot more readable and reliable. When you look at a function, you don't have to guess what is supposed to be going in there, or depend on Javascript coercing values around. 

