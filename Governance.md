As the number of stakeholders who share a common interest in the future of OneBusAway continues to grow, it's important to establish some guidelines for the general governance of the project.

# Goals

OneBusAway has one simple goal in mind:

* **Provide useful software that increases the usability of public transit.**

However, doing that effectively is not so simple.  The code and algorithms that make up OneBusAway are important, but the human element is important too.  With that in mind, here are some specific goals to consider for project governance:

* Develop new features without negatively impacting existing users.
* Balance the needs of all OneBusAway stakeholders.
* Make project direction, both present and future, transparent.

We can hopefully achieve these goals through the guidelines described in the remainder of this document.

# Making Decisions

There are lots of decisions that need to be made about the project at any given time.  Some may be uncontroversial ("should I fix this minor but annoying bug?").  Others might need more discussion ("We should rename the project to TwoBusesAway!").  OneBusAway follows a simple consensus-based decision making model.  When faced with a decision, the project stakeholders will have an open discussion on the developer mailing list and attempt to reach a consensus decision.  Consensus is typically reached when someone says "I think we've reached the following consensus on the issue..." and no one disagrees.

There may be times when consensus cannot be reached on an issue.  In these situations, we will take a public vote among project members with commit access to reach a final decision.  Voting should only be used as a mechanism of last resort.  Most decisions should be made through consensus.

# Communication

Most communication about development of OneBusAway should take place on the OneBusAway Developer Mailing List:

[https://groups.google.com/group/gtfs-developers](https://groups.google.com/group/gtfs-developers)

It's a good idea to have most discussions about OneBusAway on the list, even when the discussion is between just two developers, because it makes the decision making process more transparent and provides an archive for developers in the future.

# Roadmaps

One important area for communication and project transparency is outlining where the project is heading in terms of new features and changes.  Towards that end, it's a good idea for active developers to periodically outline what they are actively hoping to work on in the coming weeks.  Similarly, the main project stakeholders should attempt to periodically come together and agree on a common roadmap for the project.

# Commit Access

Having commit access to the OneBusAway codebase and documentation is an important responsibility and an acknowledgement that we believe a developer is making meaningful contributions to the project.  The general path to receiving commit access generally involves two steps:

* Participating in discussion on the developer mailing list.
* Contributing a few reviewed commits to the codebase.

# Release Management

## When to Release

We will attempt to stick to the open-source model of "[release early, release often](http://en.wikipedia.org/wiki/Release_early,_release_often)", which creates a tighter connection between the efforts of developers and the needs of users.  Fixing a bug or two is more than enough reason to cut a release.

## Release Versioning

OneBusAway uses a standard "major.minor.revision" versioning scheme.  Here are some general guidelines for deciding which version number to increment when performing a release.

* **Major** - Increment this for major changes in functionality or architecture that indicate not only a break with backwards compatibility but a major milestone in the project.  Used rarely
* **Minor** - Increment this for changes that break backwards-compatibility for existing users (eg. change an external API or the transit data bundle format).
* **Revision** - Bug fixes or small changes that add functionality without breaking backwards-compatibility for existing users.

Through this scheme, we can provide more transparency to users about the impact of a new release.

## Release Notes

It's also critical to provide detailed release notes outlining what has changed in a given release.  Again, these notes will provide transparency to users about the impact of a new release.