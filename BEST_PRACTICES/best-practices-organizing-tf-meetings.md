## Best practices for organizing SWICG task force meetings

Note: there are other best practices, such as how chairs should conduct the meetings. This document only
focuses on the organizational aspects. We can create more documents covering other aspects.

### Before the meeting

* The task force lead picks a meeting time.

* The task force lead sets up an online meeting space for that time. Many SWICG people prefer https://meet.jit.si.
  There isn't really a room to reuse, so pick a room that works for the event.

* The task force lead creates an issue in the Github repo of the task force with the draft agenda
  for the meeting. (Example: https://github.com/swicg/activitypub-e2ee/issues/82)

* The task force lead notifies one of the SWICG chairs that the meeting will take place with

  * Date, time, timezone, expected duration
  * Location (e.g. Jitsi URL)
  * Meeting title (e.g. "Meeting of the xyz Task Force")
  * Link to the Github issue tracker that contains the agenda (for repeat meetings, it might be easier to link to
    just the issue list and let people find the right issue for the next meeting themselves. Whatever works
    for the particular task force.))

* The SWICG chair puts the meeting on the W3C calendar.

* The task force lead sends the same info to the SWICG mailing list. Invite people to comment on the Github
  issue with the agenda if they have additions/suggestions.

* Consider publishing the meeting more broadly on the social web to attract attendees if that would be helpful.

### During the meeting

* The task force lead makes sure an online document has been set up for note taking. The document should be
  editable by multiple people. Some services that have been used:

  * https://pad.w3.org -- hosted by the W3C, requires W3C login
  * HedgeDoc
  * HackMD
  * CryptPad
  * https://notes.socialcg.org/ -- run by Emelia, request an account if you like

  Note: for all these note-tacking tools, tracking the URLs (which contain UUIDs) is essential to prevent loss
  of the notes between meetings; best practice is for task force lead to "own" the minutes docs for each meeting
  and circulate them (e.g. in the agendas) so that other participants can contribute even if the lead misses a
  meeting, and so that the URLs can be recovered in a central place, i.e. a central account on these services.

* The task force lead shares that document in the meeting chat and identifies one or more people who will help with
  taking notes.

* Some attendees may prefer to contribute to the meeting through text chat instead of speaking up (e.g.
  because they are not native English speakers). The attendees should pay attention to such contributions in the
  chat, and make sure the contribution from the chat is heard. Meeting notes should include substantive
  contributions from the chat.

* Alternatively, or in addition, the meeting can be recorded. The recording and/or automated transcript
  of the recording is then published.

* The task force lead reminds attendees of the W3C Code of Conduct, and W3C IP policy.

### After the meeting

* The task force lead turns the meeting notes into a pull request for the SWICG meeting repo at:
  https://github.com/swicg/meetings

* OR, the task force lead turns the meeting notes into a pull request for their own repository.

* Use the `meetings/YYYY-MM-DD-taskforce-meeting.md` naming scheme.

* A SWICG chair approves the pull request.

