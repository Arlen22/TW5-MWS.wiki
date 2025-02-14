These are thoughts on the subject. This is not implemented yet and it may end up looking a bit different. 


## Logical groupings and definitions

- A user is a logical grouping of logins.
- An organization ("content space") is a logical grouping of users and content they interact with.
  - If enabled, every user is the owner of their own personal organization. 
  - If enabled, they may own additional organizations. 
- The organization owner is a user who sets the privileges other users have in the organization.
  - The organization owner has all privileges in the organization except those they explicitly deny themself. 
  - They cannot deny themself the ability to change privileges in the organization. 
  - They may delegate to managers. 
- Admins are users with site-wide privileges. 
  - Admins can make anyone the owner of an "extra organization" (they cannot change ownership of a user's primary organization)


Even though it sounds like I'm expecting this to be some kind of public document sharing platform, the setup actually has multiple use-cases within a single organization that are just as complicated. For instance, in a company, department heads could be organizations, department managers as managers, and everyone else as users. 

### To recap the various roles in an organization

- **admin** - Granted site-wide permissions.
- **owner** - Granted organization level permissions. 
- **manager** - Delegated permission from owners.
- **user** - Explicitly invited and added to the organization user list by owners or managers.
- **auth** - Visitor signed in and not in the user list.
- **anon** - Visitor not signed into the site.

### There are two permission levels within the wiki

- **writer** - can edit tiddlers, optionally filtered
- **reader** - can view tiddlers, optionally filtered

Notes: 

- The owner can set groups with specific reader and writer permission filters and assign users to those groups. 
- Owners and site admins cannot have reader filters.


## JSON settings file

A short list of options in a JSON file alongside the database (or with the database settings) which determines some permanent settings that depend on the use case.

- Whether admins can change user email address or oauth identity and set user passwords (account takeover).
- Whether admins can view site content unrestricted (account privacy).
- Sets the max visibility owners and admins can set (since that shouldn't need to change).
- The default default visibility (before orgs change it).

### settings for content spaces (organizations)

- Whether new users get their own personal content space (personal organization).
- Whether non-admin users can be given additional content spaces (extra organizations).
- Whether non-admin users can create their own additional content spaces (extra organizations).
- Whether additional content spaces created by non-admin users can be removed from them by admins (this will depend on the use case).
