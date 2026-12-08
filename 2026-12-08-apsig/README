# ActivityPub HTTP Signatures Task Force 8 Dec 2026

## Present

- Evan Prodromou <acct:evanprodromou@socialwebfoundation.org>
- Ryan Barrett snarfed.org
- Anthony Zone @ozoned0@mastodon.social
- Elle Rhumsaa (@elle@weathered-steel.social)
- (arrived at H:40) [Ted Thibodeau Jr](https://www.linkedin.com/in/TallTed/) (he/him) (OpenLinkSw.com) // GitHub:[@TallTed](https://github.com/TallTed) // Mastodon:[@TallTed](https://mastodon.social/@TallTed)


## Agenda

1. Administrative
    1. [W3C Community Contributor License Agreement (CLA)](https://www.w3.org/community/about/process/cla/)
    1. [Positive Work Environment](https://www.w3.org/about/positive-work-environment/)
    1. Chatham House rules with optional attribution
1. Introductions
1. Brief review of the last TF and the [current report](https://swicg.github.io/activitypub-http-signature/)
1. New task force charter: [goals and non-goals](https://swicg.github.io/activitypub-http-signature/#introduction). Primary new goals:
   1. Update RFC 9421 and double-knocking guidance
   1. RFC 9421 adoption tracker
   1. [Post-quantum cryptography](https://ghost.evanp.me/upgrading-fediverse-cryptography/), algorithm (cipher) choices
1. Brainstorming, other ideas
1. [If there's time] Review open issues

Jitsi: https://meet.jit.si/swicg-http-sigs
Time: 23:00 UTC | 16:00 EST | 13:00 PST

[calendar](https://www.w3.org/events/meetings/f0f25fe8-7d62-474e-889b-c2149ad0e5d4/20261208T130000/)

## Notes

## Scope of meeting

- RB: we have an existing report https://swicg.github.io/activitypub-http-signature/
- Mostly introductory and meta today, not going to get into 
- ER: can we discuss registering algorithms
- RB: probably not
- (Note from Evan: https://www.rfc-editor.org/info/rfc9421/#hsa-registry is the registry rules)
- ER: especially interested in hybrid
- RB: Discussion of earlier report
- RB: was descriptive, less prescriptive
- RB: how to get keys, how to validate
- RB: object proofs (maybe new TF?)
- ER: new non-goal: other request-based authn, eg mTLS
- RB: Thoughts?
- EP: I think there is some urgency
- RB: Are there other ways of doing this work?
- ER: Prioritise post-quantum cryptography
- Elle: agreed w/EP!
- Standardisation around how to fetch keys
- Bootstrapping problems
- RB: WG looks at CGs'/task forces' work! Feedback loop
- MB: Providing the strongest security possible, at the expense of interoperability. ->  Goal: Providing the strongest security possible, with backwards compatible interoperability. 
  eg https://docs.bonfirenetworks.org/federation.html#signature-format-discovery
- EP: There may be some situations where we have to sacrifice backwards compatibility for security
- RB: could offer a security-prioritized path and a compat-prioritized path. Or we could be opinionated!
- Elle: we can leave this up to servers. Downgrade attacks are a vector for security problems.
- MB: Also a good idea to have algorithm support configurable by admins, screenshot example: https://github.com/swicg/activitypub-http-signature/issues/80#issuecomment-7531284515
- EP: issue around declaring support for algorithms
- RB: also issues with double knocking and caching
- Goals:
- Recommend 9421 over draft-cavage
- Describe double-knock
- Track support for RFC 9421
- Declaring support for algorithms

## Issues to discuss

- EP (for Elle): hybrid algorithms/keys. (and tradeoffs vs multiple sigs)
- ER: higher security settings
- hybrid: making sure that both signatures are present and valid
- Mayel: somewhat related to #65: Signature format/algorithm support discovery 
- EP: Double-knocking is like using a credit card at a restaurant; you try cards until one works
- EP: limited sandbox for old cavage-12 sigs? (long tail of servers on the fediverse, order of 40k. some abandoned, some abandoned codebases, etc.)
- Ryan: yes!...but then we're into authorization
- ER: rather not. that lets those servers be targets as attack vectors
- RB: less prescriptive, more descriptive of risks
- AZ: sometimes change is going to introduce a fracture to the system, can we get this message out?
- MB: UX may not seem relevant for protocols, but is relevant here, need to surface to users on both sides when something can't get through
- RB: first step is to recommend more strongly that sig checks are synchronous and failures result in HTTP 4xx errors!
- ER: don't want a flag day; start showing warnings sooner
- EP/Ryan/Anthony: UX indicators for security levels, HTTP Sig versions, etc! maybe for admins first
- ER: Options for using activitypub.space
- ER: Also forge federation!
