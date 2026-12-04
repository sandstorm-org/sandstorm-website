---
layout: post
title: "Sandstorm.org releases are now recommended"
author: Jacob Weisz
authorUrl: https://github.com/ocdtrekkie
---

In October, [we announced](2026-10-13-a-new-era-for-sandstorm) our first new build of Sandstorm, noting that it was a release candidate. As of today, we are recommending server administrators migrate their Sandstorm servers to our branch.

We've added [documentation](https://docs.sandstorm.org/en/latest/administering/migrate-from-io.md/) to help you along the way. The [migration script](https://install.sandstorm.org/migrate.sh) will do most of the work!

Special thanks
---

The Sandstorm team extends special thanks to [Harry Adel](https://github.com/harryadel) for his contributions in this release. He wrote about his work on the project [on his blog](https://harryadel.com/dev-diary-29/). Harry is a Meteor specialist who has been instrumental in helping several Meteor projects upgrade to 3.x, including our friends over at WeKan. He is available for hire.

Michael Nutt, once again, made a Herculian effort, helping to land the Meteor upgrade and building replacements for both the app market and the stats server.

Current progress
---

Build 309 replaced the underlying MongoDB database. Build 311 updated the user interface code to Meteor 3.4, requiring extensive changes to the JavaScript side of the application.

It is crucial to have a backup before migrating to our fork because of the MongoDB migration. The new version requires glibc 2.31 or later. If you experience any issues migrating your Sandstorm server, [tell us about it immediately](https://sandstorm.zulipchat.com). So far we have not received any reports of failed upgrades.

We expect to ship regular incremental updates going forward. The software security landscape is changing. We'll be aggressively updating dependencies to keep up. You can also expect upgrades to some of our long-dormant applications.

This release also marks the end of Sandstorm's dependence on the legacy Sandstorm.io infrastructure for day-to-day operations, except for Sandcats. We run a new [app market](https://apps.sandstorm.org) and stats server. After migration, Sandstorm servers which had the default app market configuration will automatically use our app market.  The anonymous opt-in telemetry will also switch to the new project automatically.  (We'll share more about that in our next post.)
