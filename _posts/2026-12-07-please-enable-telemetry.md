---
layout: post
title: "Please consider enabling opt-in telemetry"
author: Jacob Weisz
authorUrl: https://github.com/ocdtrekkie
---

Sandstorm is a privacy and security first open source project. We understand that the Sandstorm software we distribute is not ours to control. This is why we'll always lean towards operator freedom and choice.

When it comes to telemetry, "opt-in" is the only reasonable choice. Sandstorm has always worked this way. Sandstorm servers will not transmit any telemetry without an administrator enabling it.

For a long time, that data has been inaccessible to the current Sandstorm team, as it was collected by a server controlled by the original Sandstorm team. We think that we can make good use of that data and we hope to convince you to share it with us.

What we collect
---

With your permission, Sandstorm will send the build number and release channel, along with the statistics of how many users used how many grains of which app IDs, once per day. These reports do not include any information which would identify a specific server.

What we need it for
---

Sandstorm has over 100 apps. Most have not been updated in years. We want to prioritize updating and testing the apps our community uses. The statistics will give us an idea which apps are important to the community.

We believe it's in your best interest to ensure that your usage is counted, so we can focus on the apps you use most.

What else we might use it for
---

This data belongs to the community and we think that it could be as open as the rest of the project. We're considering publishing the telemetry as open data in the future. Note that to move forward with this we would need a *large* number of servers participating. No individual server's activity should significantly affect the public usage data. (We also will filter out private packages.)

The other interesting possibility concerns the app market. Several years ago, the app market had a reviews system. But reviews were rare, and a single bad review due to a bug in a single update had a large effect on an app's rating, and most weren't rated at all. Mobile app stores commonly sort apps via install counts, but an install doesn't necessarily reflect active usage.

What if we could represent the *active usage* of Sandstorm apps on the market as a factor of how commonly they were used daily? Could those trends be smoothed out into some very large tiers that would be useful for sorting apps in the market? This is something we'd like to explore, once we have enough data to work with.

[Let us know](https://sandstorm.zulipchat.com) what you think.

If you're convinced...
---

Visit the Statistics admin panel on your Sandstorm server and ensure anonymous reporting is enabled. You can also access the entire history of your app usage statistics from this page.
