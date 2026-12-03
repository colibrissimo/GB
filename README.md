# GB

English teaching material for the Bioengineering (SAB) classes at IUT — interactive HTML activities, pronunciation practice, and games.

Files here are self-contained: one HTML file, CSS and JavaScript inline, no external dependencies. That is deliberate. It means any file can be embedded in Moodle or opened straight from disk, and nothing breaks when a CDN changes its mind.

## What's in here

| File | What it is |
|---|---|
| `index.html` | The front door. Timelines, pronunciation, activities. |
| `pronunciation/index.html` | The pronunciation index, split by year and ordered by the date each sound is taught. |
| `revision/sab3-s5/` | SAB3 S5 exam revision hub: a wheel adapted from a CodePen (ccm-11), vocabulary resources on one half, present perfect on the other. Links live in the `RES` array at the bottom of the file; an empty `url` greys the Open button out. All links open in a new tab, so it can sit in a Moodle URL resource set to Embed. |
| `revision/sab2-s3/` | SAB2 S3 exam revision menu (exam 2 Dec 2026; was 23 Oct, swapped with TP 1 because of the strike), adapted from the CodePen "One page navigation css menu": pure CSS, `:target` panels, no script except the full-page link when framed. Six panels: the exam, vocabulary (both lists), the countable/uncountable lesson, the grammar point folder, reading, and the Noun Drop game. `#t1` is fixed with overflow hidden: without it the parked panels make phones widen the page to three screens and push the menu off-screen (found and fixed 16 Oct 2026). A fixed strip repeats the vocabulary rule (only the sheet's translation is accepted) on every panel. Links open in a new tab; embed it as a URL resource, never paste it into a Page or label (its CSS styles `html`, `body` and `ul` globally). |
| `activities/countable-uncountable/noun-drop.html` | Noun Drop, SAB2 S3 revision for the S3 exam (2 Dec 2026, moved from 23 Oct): nouns fall (Matter.js physics, inlined) and students drag each into *countable*, *uncountable* or *always plural*. Six rounds of eight, first drop counts, a miss shows their zone beside the correct one with the reason. "Both" nouns only come as sentences, one in each zone. Nouns from the SAB2 lesson and Genially only, checked against the exam keys. Source of truth: `05_HTML/Educ games/01_Grammar/Countable uncountable quantifiers/noun_drop.html`; this is a mirror. |
| `activities/how-its-made/` | How it's made: vocabulary for the SAB2 S3 product presentations (built 21 Oct 2026 for TP 1, 23 Oct). Tabs: The science (shared words), Hand cream, Sweets (jelly sweets and panning), Ice cream, Cheese (Year 1 topic, kept because Sarah is fine with it), Presenting (sequencing, passive, saying what you changed, numbers). Word cards carry stress in capitals, French, a speaker (mp3 in `assets/audio/` if present, else the browser voice) and trap notes. Each product has the process with its passive, an order-the-steps drill and quick questions, both showing the student's answer beside the right one. The hand cream process and sample table come from the lab manual chapter Sarah found (Experiment 39); the student answers in that report were not used. Link a tab directly with `#hand-cream`, `#sweets`, `#ice-cream`, `#cheese`, `#presenting`. |
| `activities/say-it-i-pick/` | Say it, I pick, SAB3 edition (built 3 Dec 2026 for the TP of 4 Dec, the last session before the oral pitch). Co-op speaking game for two on one screen: the speaker holds a card and says it, the listener picks what they heard, money only when the pick matches the card. Eight decks: the five S5 sounds (H, -ed, silent R, diphthongs, L on the silent L), a mix of the five, the pitch words as transparent words, and present perfect / past simple. Reveal clips come from the pronunciation pages here. Generated: source of truth is `05_HTML/Educ games/05_Speaking/Say it I pick SAB3/make_say_it_i_pick_SAB3.py` (engine shared with the GEII S3 game); this is a mirror. |
| `activities/brewing-scene/` | Beer Brewing Process — an interactive scene. Click an area of the brewery to get the term, its pronunciation, and where it sits in the process. Ships with `brewery.png`. |
| `activities/biotechnology/` | Introduction to Biotechnology — seven tabs covering traditional and modern biotechnology, the ten colours, food applications, vocabulary and a mini quiz. Built by merging two earlier standalone files. Serves SAB2 S3. |
| `activities/food-idioms/` | The food idioms session in three pieces for Moodle: `discussion.html`, `meanings.html`, `matching.html`, `whiteboard-race.html`, the picture presenter for Sarah's marker race (pictures embedded, 1.2 MB), and `night-shift.html`, the two-crew ticket board on the food phrasal verbs and idioms (same engine as GEII's Night Shift; Moodle fragment in Educ games). SAB2 S3 session 3. |
| `activities/bioremediation/` | Bioremediation, SAB2 S3 session 7. `warm-up.html`: eight guess-first questions (Exxon Valdez, oyster mushrooms, Chernobyl sunflowers, woodchip trenches...) before the H5P course, which it primes without answering; each answer shows the student's pick beside the right one. `memory.html`: the GEII s04 Automation Memory engine (Classic, Twist, locked Bonus) on the 30-word sheet. Three entries differ from the sheet on purpose: *dégât*, *absorption* for *uptake*, and *to* on the verbs. (*to breakdown* was fixed on the sheet, Gimkit, Blooket and Moodle on 13 Oct 2026.) |
| `activities/presentations/` | Making your slides, SAB2 S3 product presentations (built 22 Oct 2026, the Zoom weeks of the strike). `claim-slides.html`: Michael Alley's assertion-evidence approach in eight steps, rebuilt from the SAB3 deck "Slides That Make a Claim" with the hand cream, sweets, ice cream and cheese products in place of the pitch; animated before/after (emulsion beakers), a topic-or-claim drill and a title tester that counts lines. `death-by-powerpoint.html`: David JP Phillips's TEDx talk as eight YouTube clips (start/end parameters, about 16 of its 20 minutes, nothing hosted here), six principles, a "check the claim" fold on each of his numbers, a dot-counting test that charts the student's own times, a slide-or-handout drill, and the six-word crossword he ends on. Each step links as `#n`. Both pages take `?sab3` (e.g. `claim-slides.html?sab3#7`): the label becomes SAB3 · Crowdfunding pitch, the Alley step 7 shows the pitch rows from the original deck (Problem, Our product, The ask, Risks), and the links between the two pages keep it. The SAB3 Moodle course must use the `?sab3` links. GEII Year 1 has its own copies on the geii repo (`resources/how-it-works-*.html`, 1 Dec 2026), generated from these two by scripts in `01_GEII/Redesign/Working/presentations_geii/`: rerun them after editing here. |
| `pronunciation/schwa/` | The schwa module, with a Food science bank and a Brewing bank on a switch. Serves SAB2 S3 session 2. |
| `pronunciation/transparent-words/` | Words French and English share on the page and not in the mouth. Coffee menu at the centre. SAB2 S3 session 1. |
| `pronunciation/ed/` | The -ed ending: /t/, /d/ and /ɪd/, and the one mistake that is adding a syllable. Brewing verbs throughout. SAB3 S5 session 2. |
| `pronunciation/h/` | The /h/ sound: saying it, not saying it, and not inventing one. Beer words throughout. SAB3 S5 session 1. |
| `pronunciation/ch-sh/` | CH /tʃ/ against SH /ʃ/, and the three things the letters ch can mean. Kitchen words throughout. SAB2 S3 session 3. |
| `pronunciation/silent-r/` | The written r that is not pronounced, and the linking r that comes back. SAB3 S5 session 3. |
| `pronunciation/th/` | The two TH sounds, quiet and buzzing, and the five French substitutes for them. GMO debate words throughout. SAB2 S3 session 6. |
| `pronunciation/l/` | Clear L, dark L, and the L that is silent. Beer-describing words throughout; *pale ale* is the anchor. SAB3 S5 session 5. |
| `pronunciation/word-stress/` | Word stress, part 1: Morse code not machine gun, the endings that fix the stress, noun/verb pairs (a FERment, to ferMENT). Brewing words throughout. SAB3 S6 (was S5 session 6, 9 Oct 2026; moved when the strike made that session the TOEIC overview). |
| `pronunciation/word-stress/maze/` | Stress maze: one way from START to the flag over words stressed on the 1st, 2nd or 3rd syllable (one rule per round, three rounds). No stress marks on the squares; a wrong word becomes a wall and shows its stress. Solo against the clock (+5 s a wall), or two players on one screen with a maze each, one step per turn, score decides. Mazes are generated fresh every round. Replaces the 2- and 3-syllable mazes pasted into Moodle in 2025, which printed the pattern under every word. |
| `pronunciation/word-stress/true-false/` | Stress true or false: rule statements and words with the capitals right or moved. Solo against the clock (clock stops while the answer is read, +5 s a wrong answer), or a duel on one keyboard (S/D against K/L, first answer takes the point, a wrong one gives it away). Rewrites the 2025 Moodle true/false quiz, whose -al and -or items were wrong. |
| `pronunciation/sentence-stress/` | Sentence stress, part 2, after *How Do You Say?* Fiche 20: content and function words, the telegram test, the beat that keeps time. Drill sentences are the SAB3 modules' own recorded ones. SAB3 S6 (moved with word stress, same reason). |
| `pronunciation/w/` | The sound W: lips, not teeth; the w that is silent; the w hidden in qu. Bioremediation words throughout (waste, willow, groundwater, aquifer, sewage). SAB2 S3 session 7. |
| `pronunciation/short-long-i/` | The short /ɪ/ and the long /iː/, and the spelling rule that predicts which. Food and lab words throughout; *sieve* and *biscuit* are the exceptions that bite. SAB2 S3 session 5. |

## Where it's used

**SAB Year 3, Semester 5** runs the brewing thread — history of beer, how beer is made, the brewing process, describing a beer, and a crowd-funding pitch at the end. `activities/brewing-scene/` belongs to the brewing process session.

**SAB Year 2, Semester 3** covers food science and biotechnology.

Both years carry a pronunciation strand running underneath the topics. Material for it arrives here as it's built.

Neither year had any pronunciation teaching before, so the strand reuses the GEII Year 1 pronunciation modules (the `geii` repo), rebuilt with bioengineering words, apart from a few exceptions. Semester 3 and Semester 5 are built. The Semester 4 modules (magic E, plosives, compound stress) have GEII versions but no GB versions yet; they are built next semester.

## House rules

- **British English in the prose, American English in the CSS.** `colour` in what students read; `color` in the stylesheet. CSS silently discards British spellings — `text-align: centre` doesn't fail loudly, it just doesn't centre anything.
- **Keep files self-contained.** Inline the CSS and JS; embed images as files in the repo rather than hotlinking.
- **Assume Moodle.** Anything added here should survive being embedded in an iframe.
- **Lowercase paths.** GitHub Pages is case-sensitive, so `Pronunciation/` and `pronunciation/` are different URLs and the wrong one 404s with no error anyone will notice. Everything web-facing stays lowercase.

## Audio

Pronunciation clips live beside their module, as `<module>/assets/audio/<key>.mp3`.
The key is generated from the button's own text: lowercase, apostrophes dropped,
every other run of non-alphanumerics collapsed to one hyphen. So `stumble across`
becomes `stumble-across.mp3`.

Modules look for a clip in GB first, then in the older `geii` collection, then fall
back to the browser's own voice. Nothing needs registering: drop an mp3 into the
folder and it plays on the next load. Each module's `AUDIO_TODO.txt` lists what is
still unrecorded, and is generated from that module's own buttons.
