The OneBusAway application suite is being used by more and more people all the time.

# Release Management

## When to Release

We will attempt to stick to the open-source model of "[release early, release often](http://en.wikipedia.org/wiki/Release_early,_release_often)", which creates a tighter connection between the efforts of developers and the needs of users.  Fixing a bug or two is more than enough reason to cut a release.

## Release Versioning

OneBusAway uses a standard "major.minor.revision" versioning scheme.  Here are some general guidelines for deciding which version number to increment when performing a release.

* **Major** - Increment this for major changes in functionality or architecture that indicate not only a break with backwards compatibility but a major milestone in the project.  Used rarely
* **Minor** - Increment this for changes that break backwards-compatibility for existing users (eg. change an external API or the transit data bundle format).
* **Revision** - Bug fixes or small changes that add functionality without breaking backwards-compatibility for existing users.
