# Either-Or Quest — plan

A 10–15 min practice block for a grade 6 English lesson on either…or / neither…nor
(İngilizce 6, Theme 2 "Classroom Life & Learning"). Taught by three teacher candidates,
with an evaluator from the academy watching:
1. Teacher A: presents the rules.
2. **Us: practice and internalization (this game).**
3. Teacher C: a creative activity with a guitar.

Separate from interactiviser. The sentences and vocabulary come from its Theme 2 data
(`~/Programming/interactiviser/work/ingilizce-6-sinif/items/t2.*`).

## Decisions
- Smartboard, touch only, offline: one `index.html`, no dependencies, runs from a USB stick.
- Students are chosen with the teacher's own student-picker and answer one at a time at the board.
- The board checks answers instantly (green/red, short sound, the rule shown on a wrong answer).
  The exception is the roleplay level, where the teacher taps ✔/✘.
- **Reveal answer** button on every question: show the answer and move on.
- Sounds are made in the browser (no files), with a mute button.
- Bright cartoon quest look, large touch targets, readable from the back row.
- A level map: finishing a level unlocks the next one.
- About 37 questions in total, so every student gets a turn.

## Grammar scope: the book plus common traps
- either A or B = positive choice (accept A or B).
- neither A nor B = negative choice (reject both). The verb stays positive.
- Trap: double negative. ✗ "I don't like neither tea nor coffee."
- Trap: mixed pairs. ✗ "either … nor", ✗ "neither … or".
- Trap: unparallel parts. ✗ "either the webcam or to use the phone".
- Trap: the verb agrees with the nearest subject. "Neither the teacher nor the students **are** …" /
  "Neither the students nor the teacher **is** …".
- Out of scope: "not … either", "Me neither", "either of / neither of".

## Levels
Sentence Builder was removed (2026-12-01); its 6 sentences moved into levels 1, 2 and 4.

| # | Level | Qs | Mechanic |
|---|---|---|---|
| 1 | Two into One | 9 | Two sentences are shown ("I don't like the quiz. I don't like the debate."). The student drags tiles to build one sentence. |
| 2 | Grammar Police | 10 | A sentence may hide a trap; the student taps the wrong word or "No crime!", then says the fixed sentence. |
| 3 | Restaurant / Shop | 6 | The waiter or shop assistant prompt and two pictured options are shown. The student speaks as the customer; the teacher taps ✔/✘ and can reveal a model answer. Based on book p.55 Tasks 6–7. |
| 4 | Bomb Speed Round | 12 | Students chosen beforehand stand in a line. Each fills one blank with either/or or neither/nor before the fuse burns out, then sits down. The fuse resets for each student. |

**Gates:** a tongue twister between levels (3 gates). The whole class says it, and the teacher taps "Open gate".

**Controls on every screen:** reveal answer, next, skip level, back to map, mute.

## Content sources (Theme 2)
- t2.s5.e10 p.54: the Ex.10 gap-fill sentences and the Remember! box.
- t2.s11.e9 p.62: "edit your profile either at the beginning or later on", "neither listened … nor understood".
- t2.s6.e2 p.56 dialogue: "start studying either the main topics or the details first".
- t2.s11.e2 p.61: "either shares digital content or hands out paper documents".
- t2.s5.e12 p.55 Tasks 6–7: shopping (either…or) and restaurant (neither…nor).
- Theme words: webcam, touchscreen, mouse mat, app, voice commands, debate, brainstorming,
  online lesson, quiz, competition, reward.

## Next steps
1. Draft all 37 items and 4 tongue twisters in `content.js`, for the user to review.
2. Build `index.html`: map, the 5 level engines, gates, sounds.
3. Test in headless chromium at smartboard resolution, then do a rehearsal run.
