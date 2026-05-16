# Release process

This is intended as a reminder for maintainers & contributors.

1. Create new release branch (e.g release/1.3.0)
2. Commit & push to this release for new features & etc
3. If new commits are done on main or previous release (hotfixes, deps), rebase the release branch regularly.
4. When ready to push the new release (after thorough testing), update the version number (if not already done)
   ** package.json
   ** Dockerfile
   \*\* deploy.yml
5. Deploy a new Docker image using GitHub Actions
6. Create a new GitHub release (Questarr check uses that, starting with 1.3.0)
