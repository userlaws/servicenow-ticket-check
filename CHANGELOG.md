# Changelog

All dates are MM/DD/YYYY.

## 3.13.0 (12/14/2026)

- **Move all** in the Event tasks tab moves every task waiting in L0 to L1 at
  once. It asks first, assigns anyone you picked on a card, and shows the
  result for each task.
- New **Assigned events** tab. It lists open event tasks under the person who
  has them, and each one can be reassigned.
- Ticket numbers in the panel are links that open the ticket in a new tab.
- Clearer wording about who needs what: "Pat needs a first reply", "Pat needs
  an answer", "Pat needs an update", in the panel and the copied report.
- When a user never got a reply but a work note says a follow-up was sent, the
  report says the follow-up is only in work notes.
- A work note like "same ticket as INC0000000" marks the ticket as a duplicate.
  All 9 such notes in 3 years of tickets were real duplicates.
- "Looking forward to seeing you on December 15" in a copied email isn't listed
  as an event.
- New font: the Mac system font on Macs, and Inter, a close match, on other
  computers.

## 3.12.0 (12/14/2026)

- New **Event tasks** tab. It lists the catalog tasks a room booking system
  opens for events, soonest first, with the date, room, requester and
  equipment filled in.
- Tasks still in the L0 queue have a button that moves them to L1, and can
  assign a person in the same step. Tasks in L1 with nobody assigned can be
  assigned from the card.
- These buttons are the first thing in Ticket Check that changes a ticket.
  Nothing is saved until you click, and each change is saved under your name
  with a work note. The rest of the report still only reads.
- Event tasks are not in the copied report.

## 3.11.0 (12/14/2026)

- The copied report is much shorter. Each ticket is one line that says what's
  wrong or what to do next, and tickets are grouped under the person they're
  assigned to instead of repeating the name on every line.
- In progress and on hold tickets are in one "Needs a reply" list. Sections
  with nothing in them are left out.
- Pasting into Teams still gives bold names, bullets and ticket numbers that
  link to the ticket. There is no markdown to clean up.
- The panel is unchanged and still has the full explanation for each ticket.

## 3.10.0 (11/10/2026)

Fixes found by checking a report line by line, each tested against 3 years
of tickets.

- "As we have not received a response, we will be closing this ticket" counts
  as closed with no response, so the three-follow-up rule is checked for it.
  Before, only wording like "no response" was recognized. "Not received a
  response from Central" is still not a no-response closure.
- A ticket where IT said "I will close this ticket" is no longer told to
  close it when a newer work note says it's waiting on someone ("still
  waiting on Central"). Those tickets are being kept open on purpose.

## 3.9.0 (11/06/2026)

Fixes found by checking a report line by line, each tested against 3 years
of tickets.

- A short work note that calls a ticket spam ("Spam") now says "Close it"
  instead of asking for a reply. All 273 tickets in 3 years with such a note
  ended up closed or canceled.
- When IT's last comment told the user "I will close this ticket" and it's
  still open a day later, the report says to close it instead of asking for
  an update. In 3 years 99% of those tickets were closed, usually the same
  day.
- "The student never replied" and "User never responded" count as closed
  with no response, so the three-follow-up rule is checked for them.
- The "We will be closing this support ticket at this time" closing
  template, with its "We appreciate your time" line and the college name
  under the signature, is recognized, so a note that is only the template is
  flagged.
- Calendar notices ("[Appointment Notification] ... 2:30pm") aren't listed
  as events.
- Automated UPS return labels and Dell quote emails are left out like the
  other automated notices.

## 3.8.0 (11/02/2026)

Fixes found by checking a report line by line, each tested against 3 years
of tickets.

- Callers with ServiceNow's `itil` role count as IT staff, so a ticket an L3
  admin opened for the team isn't listed as a user waiting on a reply. In 3
  years of tickets, every caller with the role was IT staff. This adds one
  read request to `sys_user_has_role`.
- An In Progress ticket where IT has written on two different days with no
  answer now says to put it on hold awaiting caller and send the next
  follow-up, as the README always said. Since 3.4.0 it took three days.
- Events written as a form ("time: 1:15 to 2:45pm date: 11/5 room: 410") are
  found when the title is about an event or setup. A "Date:" in the middle of
  a line no longer gets the line skipped as an email header, which also
  brings back room booking forms. Rooms written as "room: 410" show as
  "Room 410", and times like "1:15 to 2:45pm" keep their start.
- A resolution note that only says "please disregard this message" is
  flagged as not saying what was done.

## 3.7.0 (10/29/2026)

- The bookmark is now a one-line loader. Each click downloads the latest
  `ticket-check.js` from the site, so new versions reach everyone without
  reinstalling. Bookmarks made before this version contain the whole script
  and stay on their old version, so drag the button from the site once more.
- "Copy the script" on the site still copies the full script for pasting
  into the console.

## 3.6.0 (10/29/2026)

Fixes found by checking two reports line by line, each tested against 3
years of tickets.

- When a user sends two messages in a row ("Could I visit tomorrow?" and
  then "Thank you, I'm still having trouble"), both are read. Before, only
  the newest one counted, so a thank-you hid the question.
- "I'm still experiencing" and "difficulty" now count as the user still
  needing help, even when the message starts with thanks.
- "Coming over now", "on my way" and "be there shortly" no longer put a
  ticket behind, since the user is on the way to the office.
- A resolution note that only asks the user to call or come in "to complete
  this request" is flagged as unfinished work.
- Tickets closed as no response count follow-ups the same way open tickets
  do: the first reply isn't a follow-up. The report shows "without any
  follow-ups" when there were none.
- Events without a time next to the date take the time and room from a
  later message or staff note that names the same day, preferring the line
  that says when the event starts. "Atrium" is recognized as a room.
- An unassigned ticket where the user wrote last now says "Nobody is
  assigned yet" instead of "Unassigned should reply".

## 3.5.0 (10/28/2026)

- Copy now copies a formatted report as well as plain text. Pasted into
  Teams or Outlook it keeps bold section headings and bullets, the assignee
  at the start of each line is bold, and each ticket number links to the
  ticket on your own ServiceNow instance. Pasting into Notepad or anywhere
  that only takes plain text gives the same text as before.

## 3.4.0 (10/27/2026)

Fixes found by checking a report line by line, each tested against 3 years
of tickets.

- Events written only as a weekday ("our event on Thursday") are now found,
  counted as the first such day after the ticket was opened. Lines about
  something that already happened, a laptop return, a start date or a
  recurring day ("Tuesday evenings") are left out, and so is "next Thursday".
- An event later today counts as passed once its start time has gone by, so
  a report run that evening says to confirm it was covered and close it.
- Follow-ups no longer count the first reply, which answers the user or asks
  them something. Only the days after it count, so "Send follow-up 3 of 3"
  isn't shown after just one follow-up. Re-posting the same message on a later
  day still counts, since that's how most follow-ups are sent.
- A note that closes a ticket "for now, as per your request" is no longer
  called unfinished work. It's still flagged if it doesn't say what was done.
- "1 days" now reads "1 day".

## 3.3.0 (10/22/2026)

Rule fixes, each tested against 3 years of tickets before release.

- Events written as "tomorrow" or "today" are now found, counted from the day
  the ticket was opened. They only count with a time, a room or equipment on
  the same line, and never for logins, MFA, deadlines or someone's
  availability.
- User replies like "I'll check tomorrow when I'm back" or "everything is
  running smoothly" no longer put a ticket behind. A bare "yes" or "no" still
  does, because it's usually an answer IT has to act on.
- Only the automated PaperCut and Xerox notices are skipped now. Real requests
  with "PaperCut" or "Xerox" in the title, like "PaperCut Access", are checked
  like any other ticket.
- Tickets closed as no response are checked against the follow-up rule: they
  need follow-ups on three different days first. It also flags a ticket closed
  as "haven't heard back" when the user actually wrote last.
- "Not finished" closing notes are narrowed to IT's own unfinished work
  ("closing this for now", "I'll update you once it's done", "will contact you
  in 2 weeks", "unable to set up TOTP"). Normal closings like "please try
  again", "return the laptop tomorrow" or "test it again" no longer trip it.
- Resolution notes: greetings only remove the greeting and the name, so "Good
  morning Alex, here is the link for the depot form" keeps its content. Staff
  names alone ("Resolved by Pat") don't count as saying what was done.
  Stock thank-you lines are recognized without swallowing a real fix ("Thank
  you for confirming the VPN was fixed").
- More placeholder work notes are recognized ("waiting for updates",
  "awaiting response", "please assist"), and a line no longer says both "post
  the update as a comment" and "send an update".

## 3.2.0 (10/21/2026)

More rule fixes found by checking a report line by line.

- Resolution notes with a real "Resolution Notes:" line after the closing
  template were wrongly flagged as not saying what was done. The "Have a great
  rest of the day" pattern ran to the end of the note when no period followed
  it, and swallowed the line that said what was done. Greeting and closing
  patterns now stop within one sentence.
- Closing templates in the singular ("If you have any question, feel free to
  email us") and "If any other issues occur" are now recognized, so a note
  that's only the template is flagged.
- Closing notes that say the work isn't done are flagged as not finished,
  for example "unable to set up TOTP, hope we can test again soon" or "please
  try again tomorrow".
- Status-only work notes since the last reply, like "I am still working on
  this", "no update" or the same note pasted every day, are called out the
  same way "Ticket in progress" notes were, with a reminder to post the update
  as a comment the user can see.

## 3.1.0 (10/19/2026)

Rule fixes found by checking a report line by line.

- Rescheduled events: a staff work note or comment like "new date Tuesday the
  27th 10 am", "moved to 10/27" or "rescheduled to October 29" moves the
  event. If the new date isn't this week it leaves this week's list, and the
  ticket says to confirm the new date with the user when nobody has commented
  since the note.
- Duplicates: a ticket with a staff note or comment saying "duplicate", whose
  caller has another open ticket that it names or that is for the same event
  day, now says "this is a duplicate of INC..., close it or link the two"
  instead of asking for a reply. Its event is listed once.
- Promised updates: when IT told the user "I'll keep you updated" (or "let you
  know", "get back to you" and similar), the ticket is no longer marked ready
  to close as no response. Only follow-ups after the promise count.
- In progress but waiting on the user: when IT has written on two or more days
  with no answer, the report suggests putting it on hold awaiting caller and
  sending the next follow-up.
- Placeholder notes: when the only staff activity since the last reply is
  "Ticket in progress" work notes, the report says the user can't see those.
- The "new ones came in" count leaves out automated notices like End User
  Digest, the same way the rest of the report does.

## 3.0.0 (10/19/2026)

A new panel design, matching the Ticket Check site.

- New header with the Ticket Check mark, a round Copy button and Close.
- The top of the panel now says how many tickets need a reply, with an orange
  dot when someone is waiting and a green one when everyone has had a reply.
- The four stat boxes are now filter tabs with counts: All, Need a reply, On
  hold, Events and To fix.
- Each ticket card shows the assignee's profile picture, name, ticket number,
  status tag, title and what to do next.
- Profile pictures come from your own ServiceNow instance (the avatar or photo
  on the user record). This adds one read request to the `sys_user` table. If
  a picture is missing, hidden or fails to load, the card shows the person's
  initial instead, and the report is never held up by it.
- "Doing well" shows the people who are caught up as a stack of pictures.
- Errors now show inside the panel with a Close button, instead of a browser
  pop-up. The pop-up is still used if the panel couldn't open at all (for
  example, when you're not on a ServiceNow page).
- The filter tabs wrap onto a second line on narrow screens instead of running
  off the edge.

## 2.0.0 (10/18/2026)

The first designed panel.

- The report opens in a panel on the right of the page instead of a plain
  text box. The panel is kept in its own shadow root so ServiceNow's styles
  can't change how it looks, and it uses system fonts so it loads nothing from
  the internet.
- A loading state shows while the tickets are read.
- Four stat boxes (Need a reply, On hold, Events, To fix) filter the list.
- Every finding gets a status tag, such as No reply, Work note, Follow-up 2/3,
  Close it, Weak note or the event's day.
- All ticket text is added to the page as plain text, never as HTML.
- Esc closes the panel.

## 1.2.0 (10/15/2026)

Rule fixes after testing against 2 months, then 12 months, of tickets.

- Who counts as IT: members of the groups that own the tickets, anyone
  assigned a ticket, anyone who wrote a work note, and anyone other than the
  caller who typed a comment straight into ServiceNow (user replies arrive by
  email and start with "reply from:"). This picks up former staff and Central.
- User messages that don't need an answer, like "thanks, that worked" or "I'll
  let you know", no longer put a ticket behind, unless they also ask for
  something.
- Quoted emails, sign-offs and confidentiality footers are ignored when
  reading what a user wrote.
- A work note only counts as a message stranded from the user when it greets
  the user, isn't addressed to a colleague, isn't the user's own email pasted
  in, and wasn't also posted as a comment.
- Follow-ups are counted by day, so two replies on the same day count once.
- Resolution notes are checked for whether they say what was done, after
  taking out the closing template, names and filler words.
- Events: deadlines, date ranges, loan due dates, policy start dates and
  elections are no longer listed as events. "7/6/25" is no longer read as
  6/25, and a date in the title only counts for event or support requests.
- The "since last check" window now moves only when you press Copy, so test
  runs don't shrink the next report.

## 1.1.0 (10/15/2026)

- Runs from a bookmark. `build-bookmark.js` turns `ticket-check.js` into
  `bookmark.html`, with a button to drag to the bookmarks bar.
- A clear message when the ServiceNow session has expired: sign in again and
  click the bookmark again.

## 1.0.0

- First version, pasted into the browser console on a ServiceNow page.
- Lists open tickets where the user is waiting on a reply, events this week,
  recently resolved tickets that need a better note, and who is caught up.
- Read-only: it only sends GET requests to your own instance, as you.
