These are thoughts on the subject. This is not implemented yet and it may end up looking a bit different. Even though it sounds like I'm expecting this to be some kind of public document sharing platform, the setup actually has multiple use-cases within a single organization that are just as complicated. For instance, in a company, department heads could be organizations, department managers as managers, and everyone else as users. Every user also has their own implicit "organization" profile.

### site-wide settings

A short list of options in a JSON file alongside the database (or with the database settings) which determines some permanent settings. 
  - Whether admins can change user email address or oauth identity and set user passwords (account takeover).
  - Whether admins can view site content unrestricted (account privacy).
  - Sets the max visibility owners and admins can set (since that shouldn't need to change).
  - Whether users or admins can create extra orgs. (every user has their own primary org)
  - Whether user role can be given permission to edit recipe (it can be abused).
  - The default default visibility (before orgs change it).


Logical groupings and definitions

- A user is a logical grouping of logins.
- Admins are users with site-wide privileges. 
- An organization is a logical grouping of users and content they interact with.
- The organization owner is a user who sets the privileges other users have in the organization.
- Every user is the owner of their own personal organization. Depending on site settings they may "own" additional organizations. 
- The owner may delegate some power to managers. 

### There are multiple roles

- **admin** - Granted site-wide permissions.
  - Can handle user problems, change site-wide settings, etc.
  - Able to set max visibility 
- **owner** - Granted organization level permissions. 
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
