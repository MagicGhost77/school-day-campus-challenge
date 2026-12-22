SCHOOL DAY: CAMPUS CHALLENGE 3D — POKI INSPECTOR CANDIDATE

FOLDER LAYOUT
--------------
index.html                 Main HTML entry point (at this folder's root)
assets/game.css            Bundled local stylesheet
assets/three.min.js        Bundled Three.js r128 runtime
THREE_LICENSE.txt          Three.js MIT license notice

IMPORTANT: Extract this ZIP first. In Poki Inspector, choose/open the
EXTRACTED FOLDER named School_Day_Campus_Challenge_Poki_Clean_Candidate.
Do NOT select the outer ZIP, a parent folder, or a ZIP nested inside it.
The folder you open must show index.html immediately at its top level.

FIRST SDK TEST
--------------
1. Open the extracted folder in Poki Inspector.
2. Let the game finish loading. The Event Log should show gameLoadingFinished.
3. Click STANDARD DAY. The Event Log should then show gameplayStart.
4. Open a shop/settings/trophy overlay. Gameplay should stop while paused.
5. Close it and confirm the appropriate pause/resume flow.
6. Finish a run or return to the menu. Confirm gameplayStop appears.
7. Restart a completed run and check whether a commercialBreak opportunity
   appears before gameplay resumes (ads are not guaranteed to display).

CHECKLIST SCORES
----------------
The left QA module counts are checklist progress. Poki's documentation says
to review each point and click its check control once you have personally
verified it. The count is not, by itself, an automated pass/fail score.

IF EVENT LOG STAYS EMPTY
------------------------
If gameLoadingFinished does not appear after load, or gameplayStart does not
appear after clicking STANDARD DAY, check the browser console and Inspector
Warnings tab. Capture those details before changing code. The SDK events are
specified by Poki and must be observed in the real Inspector; mocked tests do
not prove live SDK delivery.

NOT A POKI APPROVAL
-------------------
This is a technical candidate. Real desktop/mobile playtesting, live SDK and
ad checks, and Poki's content/publishing review are still required.
