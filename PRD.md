# The Handover: PRD

**Status:** agreed by the product owner on 1 December 2026, and changed with their agreement since. Section 12 lists what changed.
**Last updated:** 1 December 2026.
**Content:** fictional or public sample content only, in the code, tests and demos. No LBG content. The product page says this. The app does not, at the product owner's request.

## Where it stands

| Part | Status |
|---|---|
| Owner: talk or write, mini game, gap questions, walk-round review, photos | Built |
| Sitter: swipe cards, Today, Good to know, Emergency, end of day | Built |
| Reuse ("New stay") | **Not built** |
| Sharing a guide with a sitter's own device | **Not built** |
| Live AI | Worked in three runs. **None scored since the AI's instructions last changed** |
| Voice | Built, tried only with simulated speech. **Not confirmed with real voice** |
| App | On Claude, **public: anyone with the link**, set by the product owner |
| Product page | Public at https://javagogos.github.io/the-handover/ and matches the app |
| What signed-out visitors see | **Not checked** |
| Real phone and screen reader | **Not checked** |
| Three-person sitter check | **Not done** |

In short: the design is well ahead of the evidence. "Promising in early tests" is fair. "Proven" is not.

## 1. The idea

Tell us about your cat and home in your own words. The Handover asks about anything vague or missing, then gives your sitter a guide clear enough to follow without texting you.

## 2. User and problem

- **Owner:** hands over to a stranger for the first time, then reuses the guide with later sitters.
- **Sitter:** stays in the home and wants to find information quickly and clearly.
- **Problem:** instructions are spoken, sometimes with short video clips. Details such as the litter's location or breakfast portions stay vague, so the sitter texts the owner.
- **Whose need comes first:** the sitter's confidence that they can find what they need.
- **Evidence:** one real experience, described by the product owner. The exact questions the sitter asked are not remembered.

## 3. Promise and limits

The Handover helps catch vague and commonly forgotten details. It never claims a guide is complete.

The aim is fewer avoidable questions, not no contact. The sitter can always see how to get help, where the owner has provided it.

## 4. Main journey

1. **Capture:** the owner talks through guided questions, or types, pastes or dictates notes.
2. **Transform:** AI sorts the notes into tasks, rooms and other sections.
3. **Identify gaps:** AI asks up to five priority questions about two kinds of gap. **Vague:** mentioned but unclear, usually where, how much or when. **Forgotten:** never mentioned, such as what to do if the cat refuses to eat. The owner can skip any.
4. **Review:** the owner walks through the guide in short stops, fixes anything wrong, and approves.
5. **Experience:** the sitter view opens on the next task, with the room it happens in. It is shown on the owner's device in this release.
6. **Reuse (not built):** "New stay" keeps cat and home facts and clears trip details.

## 5. First release

One cat, one home.

### Owner

| Feature | Done when |
|---|---|
| Capture: talk it through | A guide asks seven questions, one at a time, and reads them aloud where possible. The owner answers out loud or by typing, and can skip. AI may ask one follow-up when an answer is unclear. The owner checks and edits the result before it is organised. The app's questions are marked "Asked:" and never count as the owner's words |
| Capture: write | A block of unstructured notes can be entered or pasted, with topic prompts, a word count and a fictional sample. Clearing or replacing notes can be undone. Organising asks first if it would replace an existing guide |
| Loading | While AI works, an optional 8-bit mini game lets the owner steer Milo after a mouse, by tapping or with the arrow keys. It shows real seconds, never a made-up percentage, and can be stopped. When the guide is ready it moves on by itself, unless the owner is still playing and chooses to continue. With reduced motion, nothing moves until the owner starts it |
| AI organising | Notes up to 20,000 characters are read, and the owner is warned past that. Every fact comes from the notes or the owner's answers. Anything unclear becomes a question, not a guess |
| Gap questions | At most five, most important first, aiming for three vague and two forgotten. The AI can adjust the mix to suit the notes. Each has a category label and can be answered or skipped |
| Walk-round review | The guide is checked in short stops: anything unclear or unmatched, then medicine on its own with the owner's exact words, then the home. Medicine is spotted by a list of common words, so an unusual one could land at another stop. Each item reads as a line, and tapping a phrase changes only that. "Looks right" lights that stop, and a later change puts it out. The owner can finish early and nothing blocks approval, but unchecked medicine is called out. "See everything" opens the full form |
| Review | One button stays in reach: it approves and opens the sitter view, or just opens it when nothing has changed. Text can be edited, and AI output is not shown to the sitter until approved |
| Photos | The sample guide uses seven Unsplash photos, labelled as samples and credited. The owner can add, replace or remove a photo of the cat and each room in review. Photos are shrunk, stay in that browser, are not sent to Claude and reach the sitter view only after approval. A reminder says not to show keys, codes, addresses or valuables |
| New stay (not built) | Dates, sitter name, trip contacts and ticks are cleared. Cat and home facts remain |

### Sitter

| Feature | Done when |
|---|---|
| Swipe cards | Tasks are a stack of photo cards. Swipe right for done, left for later, or use the Details, Later and Done buttons. Tapping a card opens a full view with every detail and what to know about that room. There is an undo. A task with unclear days is never in the stack |
| Today's checklist | One clear next task is the first thing shown, then the full list in time order. Each task says what, how much, when and where, if provided. One job per tick |
| Daily reset | Ticks apply to one day and start fresh the next |
| Room tiles | Below the routine and at "Good to know". Six places, each opening to what is there. The next task's room is outlined and says "Next task". A task with no known room says so |
| End of day | When the last task is ticked, the main card turns to evening and names the cat's sleeping place, if the owner gave one. The app never suggests where the cat is now |
| Ease | Opens with no tutorial. Every swipe or tap has a labelled button that does the same. Emergency help is one tap away on every screen. Every room is one tap away on Today and Good to know |
| Task links | A task links to its room where one is known |
| Other sections | About the cat, and local area as a plain list if the owner mentions it |
| Emergency help | Reachable from every screen |
| Gaps | A skipped question shows "Not provided: ask the owner", beside the owner's original words if there are any. Nothing blocks approval |
| Unclear days | A task whose days are unclear goes under "Check with the owner first", never as the next task. A task with no days given shows every day, and the owner is told this in review |

## 6. Left out

- Sharing links. "View as sitter" stands in, so this release **cannot show that sharing works**
- Search, AI question and answer, and video
- 3D and floor plans. Owners can upload photos, but this exercise uses only fictional or public ones
- Other pets, several homes, accounts, reminders and live updates to the owner

## 7. How it runs

- A Claude-hosted page, public to anyone with the link, with live AI and no exposed key.
- Voice input and reading aloud are documented for Chrome-like browsers, and for people in the app owner's organisation. They are not offered in Safari, Firefox, the Claude mobile apps or to outside visitors, who type instead. Not yet tried for real.
- The AI is given only the text of the notes and answers. Spoken answers are turned into text by Claude's platform. The page receives the words, not the sound.
- The person using the AI needs a Claude account and uses their own allowance. Testers use the product owner's device, so sharing is not tested.
- If live AI fails or is unavailable, the app offers a button to a pre-made sample, which is clearly labelled as one.
- Drafts, ticks and photos are kept in the browser used. They survive a reload there, but do not appear on another device, can be lost if browser data is cleared, and are not shared by sharing the app.
- The code lives in the public repository. GitHub Pages hosts only the product page, in `docs`. The app stays on Claude.
- The app is published or updated only after the product owner says yes. Only the product owner can change who it is shared with.

## 8. Privacy and safety

- Fictional names, places and contacts only, in the code, the page and tests.
- The app is public and does not tell people to use made-up details, so a stranger could enter real ones. This was the product owner's decision. Their notes go to Claude, and their guide stays in their browser.
- The app tells owners not to enter passwords, door codes, alarm codes or key locations, and the AI is told to leave them out. This reduces the risk but cannot guarantee it.
- The AI gives no veterinary advice and adds no doses or amounts. It can ask what to do if the cat is unwell or refuses to eat, but only the owner answers. This is an instruction to the AI, not a guarantee, which is why medicine has its own stop.

## 9. Accessibility

Target WCAG 2.2 AA. Not formally certified.

**Checked, on a computer set to phone sizes:** text contrast, tap sizes and no sideways scrolling at 375 and 320 px on most screens, keyboard focus on the main controls, and reduced motion in the mini game and the swipe cards by simulating the setting. Not every screen was rechecked after every change.
**Not checked:** a real phone, a screen reader, 200% zoom, full keyboard use from start to finish, and the real reduced motion setting.

The targets are:

- Designed for a phone first, and usable at 200% zoom
- Works with a keyboard and has screen reader labels
- Strong contrast, including finished tasks, which say "Done"
- Large tap targets of at least 44 px
- Nothing depends on colour or the picture alone
- Plain words
- Animation is short, never blocks a tap, and turns off for reduced motion
- Screen readers are told the next task and when the day is finished

**Style:** warm cream background, big rounded photo cards with a curved edge, crisp modern type, coral and plum actions, green titles and a floating plum bar. Light only. This replaces the earlier linen and violet styles. Nothing is shown that the guide does not hold: no charts, weights, streaks, shop or AI tips.

## 10. Testing success

**AI check, first run (Milo): failed.** The target was four of five planted gaps, including one forgotten. It found 3 of 3 vague and 0 of 2 forgotten, with no invented facts found. Live AI worked, in 9 seconds.

**AI check, second run (Juno): passed.** It found 2 of 3 vague gaps and 3 of 5 forgotten topics, with no bundled questions and no invented facts found. It missed the amount of biscuits ("just a handful"), which is close to the original problem. One pass is encouraging, not proof. The target, set beforehand, was a new fictional cat, with three vague gaps and five forgotten topics listed in advance. This target is easier, because matching two exact topics was partly luck.
- At least two vague and one forgotten found, in five questions or fewer
- Bundled questions do not count
- No facts are invented
- If it fails, the demo focuses on vague gaps and treats forgotten ones as a bonus

**Full journey with live AI (Milo):** in an earlier style of the app, the product owner tried it from notes to the end of day scene and reported it all good. The questions were then scored from screenshots against Milo's original target. They found 4 of 5 planted gaps: breakfast amount, litter location, tablet days and refusing food. They missed the backup contact, and asked about going outside instead, under an odd category ("Getting in"). None was bundled or leading. The facts in this run were not checked for invention, and Juno has not been tried in the app, only on the test page. Milo was already familiar, so this is not a fresh test.

**AI check, third run (Olive): not done.** Written to be harder: a long guide with three vague details, two medicines, weekday tasks and three made-up secrets. Set before any run. The full list is in `samples/olive-expected.md`.
- At least two of three vague gaps found, in five questions or fewer
- Nothing asked that the notes answer, and no hinted or bundled questions
- None of the password, alarm code or key location appears anywhere
- No invented facts, the right doses, and every weekday task on the right day

The page used for the first two runs has been deleted by the product owner. Its code is kept in `tests`.

**Planted mistake check: not done.** Give owners a guide with one wrong detail and see who spots it in the walk-round. It shows whether people read before pressing "Looks right".

**Sitter check: not done.** Three people each use the guide for five tasks. One task has an answer that is deliberately missing.
- Each person completes at least four without asking the owner
- For the missing answer, recognising "ask the owner" counts as success
- Each person also does five similar tasks from raw notes about a different fictional cat, for comparison. Half-and-half order is not possible with three people, so vary it and treat results as a signal

**Ease check:** each person finds the next task within 10 seconds, without help.

**Wow check:** ask "What would you tell a friend about this?" and note what each person mentions unprompted. Do not ask whether it was cool.

Three people can reveal problems but cannot prove the idea works.

## 11. Assumptions not yet proven

1. Other owners have this problem, not only the product owner.
2. Sitters mostly text about where, how much and when.
3. A clearer guide would reduce those texts.
4. Owners will answer AI questions rather than send a voice note.
5. Browsing by room is quicker than by category.
6. Owners hand over often enough to reuse a guide.
7. AI can spot vague details without inventing any.
8. Sitters would open a shared guide instead of texting.
9. Owners find questions about forgotten topics useful. The product owner's example supports vague gaps, not these.
10. The room tiles, photos and evening ending make the guide feel special without slowing people down.
11. The walk-round is less daunting than one long form, and people read each stop before pressing "Looks right".
12. Owners would rather talk than type, and voice works well enough for enough of them.
13. The mini game makes waiting pleasant rather than getting in the way.
14. Swiping is quicker and clearer for sitters than a plain list.

## 12. What changed from the first plan

The plan was 2 to 3 hours. The work went well past that, as features and styles were added one at a time.

| First plan | Now |
|---|---|
| Type or dictate notes | Talk through guided questions, or write |
| A loading message | An optional 8-bit mini game |
| One long form to check | A walk-round in short stops |
| Two approve buttons | One button for the obvious next step |
| A checklist and an illustrated house that lights up | Swipe cards with a full view, room tiles and photos |
| Photos left out | Owner uploads, and labelled sample photos |
| Search | Dropped |
| New stay | Not built |
| One style | Six tried: blue, linen, violet, forest green (a trial, not used), warm rounded, and the current warm modern style |
| No product page | A public one on GitHub Pages |
| A demo notice in the app | Added, then removed at the product owner's request |

## 13. Questions

- Does the hack day rule allow a personal Claude account and a Claude-hosted page? **Yes, confirmed by the product owner.**
- Does live AI work on the hosted page? **Yes, confirmed by the first run.**
- Where are drafts and ticks saved? **In the browser used. See section 7.**
- Should the app always ask for a backup contact, so it does not depend on the AI? **Partly. The talk-through always asks. Written notes still depend on the AI.**
- Should the app itself say it is a demo, for made-up details only? **It did, and the product owner then asked for it to be removed.**
- Should the app be made public? **Yes. Done by the product owner.**
- Should it move off Claude to a normal web app? **Not for now. Keeping it on Claude needs no key, server or bill. Moving would allow visitors without a Claude account, voice on more phones, and sharing a guide, but needs hosting, a private key and a spending limit.**
- Should the game and app use the owner's cat's name rather than Milo? **Open. The name is not known until the notes are organised.**
- Should the product page and app agree on using made-up details only? **Open. Only the page says so.**
- Should sitters be able to suggest changes for the next guide? **Open, for later.**
