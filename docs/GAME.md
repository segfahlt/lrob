# Game specification v0.1

## Terminology
A challenge is one typed response to a prompt. A round contains five challenges. A session contains one or more rounds under a recorded set of conditions; default one round, with optional continuation. A change in conditions starts a new session.

## Gameplay
Default practice mode: contextual sentence with a single blank, first letter and exact letter count. No syllable or pronunciation hints by default. Definition-only mode is a separate experimental condition. Show one prompt at a time; autofocus answer, Enter submits, explicit skip reveals. No visible timer or countdown. After submission show canonical answer, meaning and completed sentence; next challenge requires deliberate action. Never expose future targets. Show round accuracy, alternatives, spelling errors and skips separately; latency appears only after completion if enabled. No rankings or streak pressure.

## Vocabulary
Target adult fluent English, especially useful ordinary and advanced professional/general vocabulary, not obscure trivia. Include familiar words that are difficult to retrieve, confusing neighbors and spelling traps. Context domains include engineering, everyday life, nature, history and general prose; avoid specialist knowledge being required. Each item has stable id, lemma, exact inflected target, part of speech, sense id, difficulty tier 1–5, definition, at least two independently reviewed cloze sentences, accepted alternatives, explanation, source/license and version. Derive clues from target, never hand-count letters. Reject ambiguous or grammatically awkward prompts; flag disputed items, retain raw observations.

## Difficulty and scheduling
Start tier 3 (provisional). Practice rounds: two due review words, two familiar-range words, one stretch word, randomized positions. If review queue empty substitute unexposed items. Tier 1 common concrete words; 2 common abstract; 3 educated everyday; 4 advanced general; 5 rare but useful. Difficulty is provisional and calibrated by exposure-aware performance, not length alone. Increase one tier after two consecutive rounds >=4 exact/accepted out of 5; decrease one after two <=2/5; otherwise hold. Do not change difficulty within evaluation blocks. Review misses after intervening items, then next day; successful reviews at 1, 3, 7, 14, 30 days; miss resets interval. Record actual delay. No immediate retry counts as first exposure. Track each sense independently. Separate training, novel evaluation and untouched holdout pools; never use holdout for adaptive training. Freeze pool assignments and seed for reproducibility.

## Scoring
Normalize case, Unicode NFC, trim whitespace; preserve raw input. Classify exact, accepted alternative, likely spelling error, related but incorrect, incorrect, skipped, disputed. A valid synonym that violates supplied clue is separately flagged. Edit distance is not semantic equivalence. No automatic acceptance solely by edit distance; offline curated alternatives or manual adjudication, optional later model assistance. Store revisions as separate adjudications. Report exact and semantic scores separately. Exclude invalid prompts transparently, never erase raw attempts.

## Modes
Practice: adaptive, feedback immediately. Evaluation: fixed difficulty, randomized or counterbalanced format, feedback after block if testing retention; no adaptive changes. Learning/retention: introduce unfamiliar targets, interference items, immediate recall then delayed tests. User can stop anytime; incomplete rounds are preserved. Mobile input, paste, composition and autocorrect differences must be tagged; compare like devices.
