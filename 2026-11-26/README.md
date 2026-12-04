#  ActivityPub Groups Task Force 26 Nov 2026

## Present

- Evan Prodromou <acct:evanprodromou@socialwebfoundation.org>
- bumblefudge.com (scribing badly)
- @mayel@bonfire.cafe
- Matthias Pfefferle <acct:pfefferle@notiz.blog>

## Agenda

- Introductions and administrative
  - [Code of conduct](https://www.w3.org/policies/code-of-conduct/)
  - [CLA](https://www.w3.org/community/about/process/cla/)
- Implementation progress and demos
- Updates to report
- Issues
- Private posts #13
- Aggregation and Remixing (no issue yet)

## Notes

### Implementation progress and demos

- Bonfire releasing groups with some limits: [detailed writeup](https://github.com/swicg/groups/issues/70#issuecomment-7196276352)
+ interop hiccups on members-only posts and permissioning across implementations (writing to members versus writing to followers)
+ evan: shouldn't writer to a group just address a collection of all members? mayel: but how assume the writer['s server] always has fresh/current membership of that collection?
+ Evan: User story: Creating a group on my server, how work? C2S? Mayel: No, that just happens serverside, we aren't making it available to clients yet; Evan: So group lifecycle events ALL serverside/web-interface only, no client2s version? Mayel: subgroup messaging coming soon to C2S, but yeah, for now, lifecycle only on the group-hosting server's web interface
+ Evan: Other user stories?
* Moderation? Mayel: Moderator assigned per group, and moderator can either directly remove posts/people, or propose it to the group; 
- double-Announce: once mastodon-style, once lemmy-style/threadiverse , with object proofs
- Evan: Sidenote, Announce(Create(Note)) accepted by Mastodon in my testing!
- Mayel: Members-only flag on a group allows members-only addressing; WITHOUT that flag, you can't assume messages won't leak (e.g. if they're also addressed to as:Public); in Bonfire, we're interested in the Blacksky approach of internal-feed and public-feed for EACH group; our public groups work like Threadiverse
- Evan: how's client2s working? 
+ Mayel: Interop is a little wonky, we have to rewrite some 
+ we're rewriting the Masto API interface, so that masto C2S clients can participate in group chats  
   - groups.pub
   - [1b12](https://fediverse.codeberg.page/fep/fep/1b12/) implementation of Groups
        - default code is in activitypub-bot
        - Similar to a.gup.pe (mention to create)
        - Much better interop for HTTP Signature with more of the Fediverse
        - Threads
             - Pixelfed
        - Next: start implementing private posting, Join/Leave, Create/Update/Delete
        - live demo 😎
+ ![](https://github.com/user-attachments/assets/24ace22f-8ebe-4c6a-9bbe-fb6663c96779")
+ ![](https://github.com/user-attachments/assets/9ed49ce3-91de-4911-914b-d4234df58d06")

### Updates to report

### Issues

- [#13 - Post content privately](https://github.com/swicg/groups/issues/13)
+ Mayel: related: [#30 - Restrict Visibility of the Group itself](https://github.com/swicg/groups/issues/30) - Group's existence/link visibility is different from visibility of content in individual posts in that group
- Proposed solution: address Group actor && Group "members" collection
- Some 1b12 implementations will Announce the content publicly even if it's not addressed to the Public
- Specifically Piefed
- Announce is assumed to be Public - semantic nuance to how we're using Announce
- By whom?
- Announce gets dropped by some implementations if not as:Public, overrides/contradicts addressing... 
+ bumble: should this be an email thread on the CG list maybe?
- EP: [ ] Action item non-Public Announces for ActivityPub
- "Block safe Announces" -- Evan: 1.) "Block-safe Announce" with object = object's id, not the entire object
- Should we require them?
- Mayel: 2.) Object proofs can work to enforce blocks, since they require fetching the key from the Actor, which you can't if you?
- Evan: 3.) propagating explicit Block activities might also work for the same ends; Trust and Safety considerations, tho (makes the blocks observable/public, including to the blocked party)
- Evan: all 3 work in some use cases
- Mayel: Let me show you how we implement "quiet block", "loud block" and "superblock" (instance-wide)
+ ![screengrab of blocking UX with privileges to all three](https://private-user-images.githubusercontent.com/37127325/720421116-1a29fb83-df10-4cd8-b528-afbe61018248.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTU3MTE3MzcsIm5iZiI6MTc5NTcxMTQzNywicGF0aCI6Ii8zNzEyNzMyNS83MjA0MjExMTYtMWEyOWZiODMtZGYxMC00Y2Q4LWI1MjgtYWZiZTYxMDE4MjQ4LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNjExMjYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjYxMTI2VDE2NDM1N1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWFkMGJhM2JjZDAzODk3Zjg4NTEwM2UwMjQyYTU5ZGQ2NGNhMWUxNDUyOGNkNjgyNDRlYWQ1ZmY5MjFiNmI2ZDUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JnJlc3BvbnNlLWNvbnRlbnQtdHlwZT1pbWFnZSUyRnBuZyJ9.fBIxxH_XAL2oN9eTWctM64Fs9a_E60O1TuwlPuEjBEM)
- Some groups will not respect the addressing
- EP: let's report that as a bug in Piefed
- MB: have a signal that indicates that the server supports private messaging to the members collection
- EP: Define new members collection? Is that explicit enough, or do we need an actual flag?
- MB: Mobilizon has a members collection
- EP: I could see adding an explicit flag, too.
- MB: Leaking is one issue, discarding is the other issue
- EP: we could just add a flag to the context https://github.com/swicg/groups/blob/main/0.1.0.jsonld
- EP: `members`, `manuallyApprovesFollowers` ("private account"), explicit flag is best
- EP: Next step: define this flag `acceptsCollectionAddressedPosts` in groups context, and document it in the report
+ Mayel: Most extensible, as some might want to address to Moderators, Members, Followers, or some future Collection
- Mayel: Collection-addressed posts has interop risks... Evan: Well, being able to address Followers is in the spec, it's kind of odd not to extend/reuse that logic...
- Evan: I'm interested in trying out this explicit flagging on groups.pub? Mayel: Yeah, we can use our two impls to test privacy/leakage/side effects... Leak-risk is keeping me up at night; Public groups are easier to make interoperable, so i'm trying for private groups to be very opt-in-only 
- EP: [ ] TODO clarify delivery to remote collections in ActivityPub (more generally)
- Action Items
- EP: [ ] TODO clarify delivery to remote collections in ActivityPub (more generally)
- EP: [ ] Action item non-Public Announces for ActivityPub



