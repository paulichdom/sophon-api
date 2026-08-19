# Sophon API

Backend for Sophon, a RealWorld-style social blogging platform: users write and follow each other's Articles, favorite them, comment on them, and can draft new Articles with AI assistance.

## Language

**User**:
A registered account: credentials (email, password), Roles, and the account-holder's authoring/social activity (authored Articles, Comments, favorited Articles, followers/following). Distinct from Profile, which is the public-facing slice of a User.
_Avoid_: Account

**Profile**:
The public-facing identity of a User — username, bio, image — as seen by other users (e.g. on an author byline or a followers list). A User has exactly one Profile.
_Avoid_: Account, User (when specifically referring to the public view)

**Role**:
A named permission grant on a User (`admin`, `editor`, `ghost`), assigned at registration. Every new User gets `editor` and `ghost` by default; `admin` is separate from and checked independently of Roles (see the User.admin flag consulted by AdminGuard).
_Avoid_: Permission

**Article**:
A piece of content authored by exactly one User, identified by a unique `slug` derived from its title. Has a title, description, body, Tags, and can be favorited and commented on.
_Avoid_: Post, Blog post

**Slug**:
The URL-safe unique identifier for an Article, derived from its title. The public handle used to reference an Article in routes, not its database id.

**Favorite**:
A User's bookmark/like on an Article. Many-to-many between User and Article; an Article tracks a denormalized `favoritesCount`. A User cannot favorite their own Article.
_Avoid_: Like, Bookmark

**Follow**:
A directed social relationship between two Users (follower → following). Distinct from Favorite, which targets Articles, not Users.
_Avoid_: Subscribe

**Comment**:
A User's reply on an Article. Belongs to exactly one Article and one author (User); deleted when its Article is deleted.

**Tag**:
A named label attachable to many Articles, used for categorization/filtering. Tag names are unique.

**Generated Article**:
A draft Article (title, description, body, tags) produced by the AI article-generation feature from a free-text prompt, via Gemini through the Vercel AI SDK. Returned to the caller for review before it becomes a real, saved Article — generation itself does not persist an Article.
_Avoid_: AI article (prefer distinguishing the draft from a saved Article)

**Session**:
The authenticated context for a request, established by a signed cookie (not the JWT the codebase also issues — see [ADR 0001](docs/adr/0001-cookie-session-auth.md)). Carries the current User's id.
