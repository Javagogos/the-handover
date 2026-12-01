# The Handover: PRD

**Status:** agreed by the product owner on 1 December 2026. Living house (option A) added the same day.
**Build time:** 2 to 3 hours.
**Content:** fictional or public sample content only. No LBG content.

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

1. **Capture:** the owner types, pastes or dictates notes using their device's own dictation.
2. **Transform:** AI sorts the notes into tasks, rooms and other sections.
3. **Identify gaps:** AI asks up to five priority questions about two kinds of gap. **Vague:** mentioned but unclear, usually where, how much or when. **Forgotten:** never mentioned, such as what to do if the cat refuses to eat. The owner can skip any.
4. **Review:** the owner edits and approves.
5. **Experience:** "View as sitter" opens on the next task, with the living house showing where it happens.
6. **Reuse:** "New stay" keeps cat and home facts and clears trip details.

## 5. First release

One cat, one home.

### Owner

| Feature | Done when |
|---|---|
| Capture | A block of unstructured notes can be entered. A fictional sample is one tap away |
| AI organising | Every fact comes from the notes or the owner's answers. Anything unclear becomes a question, not a guess |
| Gap questions | At most five, most important first, aiming for three vague and two forgotten. The AI can adjust the mix to suit the notes. Each has a category label and can be answered or skipped |
| Review | Text can be edited, and AI output is not shown to the sitter until approved |
| New stay | Dates, sitter name, trip contacts and ticks are cleared. Cat and home facts remain |

### Sitter

| Feature | Done when |
|---|---|
| Today's checklist | This is the first thing shown, led by one clear next task, with the full list below it. Each task says what, how much, when and where, if provided. One job per tick |
| Daily reset | Ticks apply to one day and start fresh the next |
| Living house | Comes after the checklist. A generic picture with a kitchen, living room, bedroom, bathroom and hallway, plus "Other places". The next task's room lights up, and tapping any room lists what is there. Ticking a task moves the light on. A task with no known room lights nothing and says so |
| End of day | When the last task is ticked, evening falls and the cat settles in its sleeping place if the owner gave one. The cat appears only here, so the picture never suggests where it really is |
| Ease | Opens with no tutorial or sign-up step, and has no hidden gestures. Every room and emergency help is one tap away |
| Room list | Contains everything in the picture, and works without it |
| Task links | A task links to its room where one is known |
| Other sections | About the cat, and local area as a plain list if the owner mentions it |
| Emergency help | Reachable from every screen |
| Gaps | A skipped question shows "Not provided: ask the owner", beside the owner's original words if there are any. Nothing blocks approval |
| Unclear days | A task whose days are unclear goes under "Check with the owner first", never as the next task. A task with no days given shows every day, and the owner is told this in review |

## 6. Left out

- Sharing links. "View as sitter" stands in, so this release **cannot show that sharing works**
- Search, AI question and answer, in-app voice, video and photos
- 3D, floor plans or pictures of a real home
- Other pets, several homes, accounts, reminders and live updates to the owner

## 7. How it runs

- A private, Claude-hosted page with live AI and no exposed key. Tested once and working.
- The person using the AI needs a Claude account and uses their own allowance. Testers use the product owner's device.
- If live AI fails, a pre-made sample is shown and clearly labelled as one.
- The code lives in the public repository. GitHub Pages hosts only the product page, in `docs`. The app stays on Claude.
- The page is published only after the product owner says yes.

## 8. Privacy and safety

- Fictional names, places and contacts only, in the code, the page and tests.
- The app tells owners not to enter passwords, door codes, alarm codes or key locations, and the AI is told to leave them out. This reduces the risk but cannot guarantee it.
- The AI gives no veterinary advice and adds no doses or amounts. It can ask what to do if the cat is unwell or refuses to eat, but only the owner answers.

## 9. Accessibility

Target WCAG 2.2 AA. This release will be checked, but not formally certified.

- Designed for a phone first, and usable at 200% zoom
- Works with a keyboard and has screen reader labels
- Strong contrast, including finished tasks, which say "Done"
- Large tap targets of at least 44 px
- Nothing depends on colour or the picture alone
- Plain words
- Animation is short, never blocks a tap, and turns off for reduced motion
- Screen readers are told the next task and when the day is finished

**Style:** warm and understated, like a hospitality guide: linen, sage, forest green and a little peach, with Fraunces headings and DM Sans text. Light only. No photos yet. The house is kept as a simple room picker, not yet confirmed against the request to avoid decorative illustration.

## 10. Testing success

**AI check, first run (Milo): failed.** The target was four of five planted gaps, including one forgotten. It found 3 of 3 vague and 0 of 2 forgotten, with no invented facts found. Live AI worked, in 9 seconds.

**AI check, second run (Juno): passed.** It found 2 of 3 vague gaps and 3 of 5 forgotten topics, with no bundled questions and no invented facts found. It missed the amount of biscuits ("just a handful"), which is close to the original problem. One pass is encouraging, not proof. The target, set beforehand, was a new fictional cat, with three vague gaps and five forgotten topics listed in advance. This target is easier, because matching two exact topics was partly luck.
- At least two vague and one forgotten found, in five questions or fewer
- Bundled questions do not count
- No facts are invented
- If it fails, the demo focuses on vague gaps and treats forgotten ones as a bonus

**Full journey with live AI (Milo):** the product owner tried it from notes to the end of day scene and reported it all good. The questions were then scored from screenshots against Milo's original target. They found 4 of 5 planted gaps: breakfast amount, litter location, tablet days and refusing food. They missed the backup contact, and asked about going outside instead, under an odd category ("Getting in"). None was bundled or leading. The facts in this run were not checked for invention, and Juno has not been tried in this version. Milo was already familiar, so this is not a fresh test.

**Sitter check:** three people each use the guide for five tasks. One task has an answer that is deliberately missing.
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
10. The living house makes the guide feel special without slowing people down.

## 12. Build order

Work down the list, and stop when time runs out.

| Order | Work | Rough time |
|---|---|---|
| 1 | Test live AI and prepare the sample | 25 min |
| 2 | Capture, organising and gap questions | 40 min |
| 3 | Review and approve | 20 min |
| 4 | Sitter checklist, room list, emergency help and gaps | 35 min |
| 5 | House with rooms that light up | 30 min |
| 6 | Accessibility and AI checks | 20 min |
| 7 | End of day scene, checked for accessibility | 15 min |
| 8 | New stay | 15 min |

Steps 1 to 7 total about 3 hours 5 minutes, and New stay brings it to about 3 hours 20. Both are over the 2 to 3 hours available. **If time is short, cut New stay first, then the end of day scene, then the lights.** The checklist, gap questions, room list and accessibility checks stay. The checks with three people happen after the build.

## 13. To check before building

- Does the hack day rule allow a personal Claude account and a Claude-hosted page? **Yes, confirmed by the product owner.**
- Does live AI work on the hosted page? **Yes, confirmed by the first run.**
- Where are New stay details and ticks saved, and do they survive a reload? **To settle in the build.**
