---
layout: post
title: "Hosting a party for nerds"
author: Jacob Weisz
authorUrl: https://github.com/ocdtrekkie
---

Now that we're actively shipping releases containing regular drops of new features and security fixes, it's time to talk a little bit about the biggest delay we had getting to this point: Generating a GPG key.

Apps inside Sandstorm are well-contained, but Sandstorm itself has significant privileges, and it's important you can be assured the code you download comes from people you can trust. To that end a signature is checked when you install Sandstorm and again each time Sandstorm updates. Without the trusted key, Sandstorm doesn't update, and the community's fork needed a key of its own.

The Sandstorm project has frequently been at risk of being affected by a [bus factor](https://en.wikipedia.org/wiki/Bus_factor) problem, and we wanted to avoid that. So we need to share this extremely trusted key among a group of keyholders, all of whom need to be confident that the key is well protected. One of my favorite blog posts to occasionally revisit is [this Cloudflare post](https://www.cloudflare.com/learning/dns/dnssec/root-signing-ceremony/) about how the root DNS zone is signed for DNSSEC. We are not formal enough to have a ceremony, but we definitely needed to host a party.

On June 14th, 2026, Troy Farrell, Daniel Krol, and Jacob Weisz met at the Glenview Public Library (which after a doubletake at some signs, we realized was obviously "the GPL") in Glenview, Illinois and generated the Sandstorm.org Release Key-1.

<img src="/news/images/2026-key-signing.jpg" width="100%">

Jacob brought three sealed Yubikeys to the event, and Troy provided a Qubes-based VM to generate the key. The key was generated in the presence of all three keyholders while the computer was offline, and the private key was written to each of the three Yubikeys. After copying the public key, the VM was destroyed, ensuring the private key exists solely on the three Yubikey devices.

Each keyholder returned home and validated that they were able to sign statements with the new key. For me this only took a couple hours. For those of us traveling further distances to attend the key party, it took a little longer. This key expires in June of 2029, so we'll need to meet again or change our signing strategy before then.

We did learn a few lessons along the way here:

- Take the opportunity of meeting in person to verify each other on Signal. You can never have too many trustworthy channels to validate communication, especially when your team is global.
- Know which keys you need before the party. Sandstorm actually used to use two signatures, an RSA signature checked by the installer with GPG, and even more crucially, a Ed25519 signature checked by the updater with libsodium. We ended up changing the latter over to GPG, and inadvertently [dodged a bullet](https://words.filippo.io/nsa-advisory/).
- Get all of your public keys before you torch the source. We could have used the encryption key to transmit another key between us, but we didn't save the public keys that weren't for signing.

Before our key expires, we'd like to consider a multiple key strategy, so we can validate which keyholder(s) signed a release, potentially require partial consensus for a release to be consider trusted, and be better able to handle a lost or stolen Yubikey. If you have thoughts on it, reach out to us!

Happy holidays from the Sandstorm team!