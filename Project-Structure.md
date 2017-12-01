This project is developed in several programming languages, so to maintain conflict-free code, next project structure rules must be followed:

### Semantic distinction

At the moment, project has three types of applications:
- Frontend app
- Backend app
- Daemon app

**Frontend Apps** are placed in ./front directory, they must contain web-applications respectively.

**Backend Apps** are placed in ./back directory, they must provide any server-side serving operations, such as running web-server, database operations etc.

**Daemon Apps** are placed in ./daemon directory, they must provide independent continuous parallel operations, such as seed database, creating backups, etc.

### Language distinction

Every language-specific code should be placed in ./__app__/__language-code__/
__language-code__ must be max 2 symbols, e.g. go, cs, ts, js, c, cp, etc.