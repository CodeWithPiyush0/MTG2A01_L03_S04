# MTG2A01_L03_S04 — हासिल वाली जोड़ (Adds vertically with regrouping) · change checklist

Source: `MTG2A01_L03_S04_review.pptx` (SME review 1, 17 deck slides = cover + overview + pages 1–15).
Rebuilt on File8's shell (`../MTG2A01_L03_S03 (File8 Maths)` — layout, buttons, animation, colours, type, flow,
phase screens, Swiftee, celebration); the regrouping (make a ten) from File7's kit (`../MTG2A01_L04_S02 (File7 Maths)`).
The SME's first draft (another engine) is kept in `_archive_v1/`.

User decisions (2026-11-06): page 4/5 headings as File8 (none, the line still spoken) · page 10 keypad as the deck
(one answer box, 9 then 2) · Ravi & Sona new portraits (generated) · no game (the deck has none).

Status: ✅ DONE · ⚑ FLAGGED-BACK · ⏳ PENDING · N/C (no change asked)

| # | PPT page | target | change (verbatim / summary) | where | status | proof |
|---|---|---|---|---|---|---|
| 1 | cover | — | title slide | — | N/C | N/C |
| 2 | overview | — | overview / open questions of the old draft (no asks) | — | N/C | N/C |
| 3 | p1 landing | cover | Text: "संख्या जोड़, नई दहाई बनाकर।" | card | ✅ DONE | cover title painted (headless capture land_04) |
| 4 | p1 landing | cover | 26 + 18 = ? (written one under the other) | card | ✅ DONE | 26 / + 18 / ? appear with the greeting; Rumi 26, Rohan 18 blocks |
| 5 | p1 landing | cover | VO: "नमस्ते दोस्त! मैं हूँ स्विफ्टी! आज हम ऐसी संख्याओं को जोड़ना सीखेंगे, जिनमें इकाइयों से नई दहाई बनती है।" | card+VO | ✅ DONE | card vo_landing (clip ⏳ #63) |
| 6 | p2 T1 | make ten | VO1 "यहाँ कुछ ब्लॉक्स हैं। चलिए, इन्हें गिनते हैं—एक … दस।" 13 blocks in Ones; first 10 lit one by one with the count; at 10 outline + show "दहाई बनाइए" | engine+card | ✅ DONE | 13 cubes; first 10 lit one by one on the count cues; ring + button on 'दस' (autoplay T1) |
| 7 | p2 T1 | make ten | VO2 "जैसा कि हम जानते हैं, 10 इकाइयाँ मिलकर 1 दहाई बनाती हैं।" outline kept | card | ✅ DONE | ring kept through vo_t1_know |
| 8 | p2 T1 | make ten | VO3 "इस बटन पर टैप करिए और दहाई बनाइए।" button pulses; on tap 10 blocks come together into 1 rod | engine | ✅ DONE | button pulses on 'बटन'; child tap → 10 stack → 1 rod (autoplay 'make ten') |
| 9 | p2 T1 | make ten | VO4 "बहुत बढ़िया! 10 इकाइयों से 1 दहाई बन गई।" new rod highlighted | engine | ✅ DONE | rod blinks/sweeps on vo_t1_made |
| 10 | p2 T1 | make ten | VO5 "अब इस दहाई को दहाई की जगह पर रखते हैं।" rod moves Ones → Tens | engine | ✅ DONE | rod glides to दहाई (putRod) |
| 11 | p2 T1 | make ten | VO6 "अब बाकी ब्लॉक्स गिनते हैं—एक, दो, तीन।" 3 blocks lit one by one | engine | ✅ DONE | 3 left lit one by one on the count cues |
| 12 | p2 T1 | make ten | VO7 "हमारे पास 1 दहाई और 3 इकाइयाँ यानी कुल 13 ब्लॉक्स हैं।" rod + 3 lit in sync, then the 13 card JUST BELOW the table (not right) | engine | ✅ DONE | rod, cubes beat in sync; 13 card under the table (capture) |
| 13 | p3 T2 story | story | Text "कुल कितने ब्लॉक्स?"; Ravi and Sona with their blocks and numbers | card+art | ✅ DONE | heading 'कुल कितने ब्लॉक्स?'; Ravi/Sona portraits with blocks (art placeholder ⏳ #64) |
| 14 | p3 T2 story | story | VO "रवि और सोना ब्लॉक्स से घर बना रहे हैं। रवि के पास 23 ब्लॉक्स हैं और सोना के पास 18 ब्लॉक्स हैं। चलिए पता करते हैं, दोनों के पास मिलाकर कुल कितने ब्लॉक्स हैं?" | card+VO | ✅ DONE | 3 clips a/b/ask, name + number cues |
| 15 | p3 T2 story | story | equation completes in sync with VO | engine | ✅ DONE | 23, + 18, line + ?? appear on cues |
| 16 | p4 T3 | stacked blocks | replace the slide: heading "आइए, 23 और 18 को जोड़ते हैं।" (said; not shown — as File8, user) | card | ✅ DONE | line said (vo_t3_head), not shown — as File8 (user decision) |
| 17 | p4 T3 | stacked blocks | VO1–VO4: Swiftee builds 23 (row taps in, card, digits lit; 2 rods, 3 blocks via + buttons) | card | ✅ DONE | Swiftee hand + source box builds 2 rods, 3 cubes |
| 18 | p4 T3 | stacked blocks | VO5–VO6: 18 row + card, digits lit; child builds 18 (tens + 1 tap, ones + 8 taps, re-pulse when idle) | card | ✅ DONE | child builds 18 (autoplay: 1 tens tap, 8 ones taps); 7 s re-pulse |
| 19 | p4 T3 | stacked blocks | VO7 "बहुत बढ़िया! अब दोनों संख्याओं को जोड़ते हैं।" buttons go, sum row shows | card | ✅ DONE | src box fades, '+' and sum row on cues |
| 20 | p4 T3 | stacked blocks | VO8 ones tapped down (tens disabled), grey copies stay | card | ✅ DONE | ones tapped down, grey copies stay, tens dimmed |
| 21 | p4 T3 | stacked blocks | VO9 "3 इकाई और 8 इकाई मिलाकर हुई, 11 इकाई।" blocks lit in sync | card | ✅ DONE | blocks beat on cues; nothing written for 11 |
| 22 | p4 T3 | stacked blocks | VO10 "जैसा कि हम जानते है 10 इकाइयाँ मिलकर 1 दहाई बनाती हैं।" outline on 10 blocks | engine | ✅ DONE | ring on '10 इकाइयाँ' |
| 23 | p4 T3 | stacked blocks | VO11 "इस बटन पर टैप करिए और दहाई बनाइए।" "दहाई बनाइए" button appears + pulses; tap → rod | engine | ✅ DONE | 'दहाई बनाइए' appears + pulses; tap → rod (capture z.png) |
| 24 | p4 T3 | stacked blocks | VO12 "नई दहाई को दहाई की जगह रखते है।" rod pulses, target tile in Tens, ghost-drag demo; child drags | engine | ✅ DONE | rod pulses, green target tile, ghost drag with hand, then child drags |
| 25 | p4 T3 | stacked blocks | VO13 "अब दहाइयों को जोड़ते हैं।" tens tapped down, grey copies | card | ✅ DONE | tens tapped down |
| 26 | p4 T3 | stacked blocks | VO14 "2 दहाई, 1 दहाई और 1 नई दहाई मिलाकर हुईं 4 दहाइयाँ।" rods lit in sync | engine | ✅ DONE | row-1, row-2 rods then the new rod + red 1 light, tens digit 4 written |
| 27 | p4 T3 | stacked blocks | VO15 "अब हमारे पास कुल 4 दहाइयाँ और 1 इकाई हैं, यानी 41" rods, blocks, digits, 41 in sync | card | ✅ DONE | rods, cubes, digits, 41 on cues |
| 28 | p4 T3 | stacked blocks | Completion VO "शाबाश! 23 और 18 को जोड़ने पर 41 मिलता है।" | card | ✅ DONE | vo_t3_done, numbers lit |
| 29 | p5 T4 | story sum | replace: images as written, 23 + 18 = 41 | engine | ✅ DONE | blocks fly into one pile; 10 ones form the new rod; 23/+18/41 (capture T4) |
| 30 | p5 T4 | story sum | VO1 "23 और 18 का जोड़ 42 है।" → said as 41 (deck slip: 23 + 18 = 41) | card | ✅ DONE | said as 41 |
| 31 | p5 T4 | story sum | VO2 "रवि और सोना के पास कुल मिलाकर 41 ब्लॉक्स हैं।" blocks + numeral lit in sync | card | ✅ DONE | pile + 41 beat on vo_t4_tot |
| 32 | p6 T5 | book sum | delete | card | ✅ DONE | slide not in card |
| 33 | p7 G1 | 28 + 15 build | Text "संख्याएँ जोड़िए।"; same PV table | card | ✅ DONE | heading 'संख्याएँ जोड़िए।'; same stacked table |
| 34 | p7 G1 | 28 + 15 build | VO1–VO3: rows auto-tapped; child builds 28 then 15 (+ buttons pulse / disable) | card | ✅ DONE | rows auto-lit; + buttons pulse/disable (autoplay G1) |
| 35 | p7 G1 | 28 + 15 build | VO4–VO6: "अब दोनों…", ones tapped down (tens disabled), "8 इकाई और 5 इकाई मिलाकर हुईं, 13 इकाइयाँ।" lit | card | ✅ DONE | '+' on 'दोनों', ones down, sum line cues |
| 36 | p7 G1 | 28 + 15 build | VO7 "10 इकाइयों से 1 दहाई बनती है। इस बटन पर टैप करके दहाई बनाइए।" outline + button; tap → rod | engine | ✅ DONE | ring + button on vo_g1r_tap; tap → rod |
| 37 | p7 G1 | 28 + 15 build | VO8 "नई दहाई को दहाई की जगह रखिए।" target tile; ghost-drag only after 5 s idle | engine | ✅ DONE | target tile; ghost drag only after 5 s idle (data.place_idle 5000, no hand) |
| 38 | p7 G1 | 28 + 15 build | VO9–VO11: tens down, "2 दहाई, 1 दहाई और 1 नई दहाई मिलाकर हुईं 4 दहाइयाँ।", "…4 दहाइयाँ और 3 इकाइयाँ है, यानी 43" | card | ✅ DONE | tens down; t_sum/total cues; 'है'→'हैं' |
| 39 | p7 G1 | 28 + 15 build | Completion "शाबाश! 28 और 15 को जोड़ने पर 43 मिलता है।" | card | ✅ DONE | vo_g1r_correct, numbers lit |
| 40 | p9 (deck slide 10) G2 | 35 + 25 mcq | Text "संख्याएँ जोड़िए और सही संख्या चुनिए।"; tables built one by one; "दहाई बनाइए" from the start; idle hints | engine+card | ✅ DONE | heading verbatim; tables built one by one; greyed button from start; idle: blocks/button pulse, ghost drag (capture G4/G2) |
| 41 | p9 G2 | 35 + 25 mcq | VO1 "35 और 25 को जोड़िए।" VO2 "बहुत बढ़िया! अब सही जोड़ चुनिए।" options 50 / 60 / 6 | card | ✅ DONE | prompt + 'बहुत बढ़िया! अब सही जोड़ चुनिए।', options 50/60/6 |
| 42 | p9 G2 | 35 + 25 mcq | Correct "शाबाश! 35 और 25 का जोड़ 43 है।" → said as 60 (deck slip); answer flies into "?" | card | ✅ DONE | said as 60; card flies into ? |
| 43 | p9 G2 | 35 + 25 mcq | WA1 "ब्लॉक्स को गिनिए और सही जोड़ चुनिए।" WA2 "ध्यान से देखिए, नई दहाई को मिलाकर कुल 6 दहाइयाँ और 0 इकाइयाँ हैं।" WA3 right card lit, others fade | card | ✅ DONE | WA1 vo_h1_pick, WA2 vo_g2r_h2 (columns beat), WA3 right lit + others faded (autoplay --wrong 3) |
| 44 | p8 (deck slide 11) G3 | 46 + 26 mcq | Text "संख्याएँ जोड़िए और सही जोड़ चुनिए।"; as #40; VO1 "46 और 26 को जोड़िए।"; options 9 / 72 / 27 | card | ✅ DONE | heading verbatim; options 9/72/27; vo_g3r_prompt |
| 45 | p8 G3 | 46 + 26 mcq | Correct "शाबाश! 46 और 26 का जोड़ 72 है।"; WA1/WA2 ("…7 दहाइयाँ और 2 इकाइयाँ हैं।")/WA3 | card | ✅ DONE | correct + WA1/WA2/WA3 as #43 |
| 46 | p10 G4 | 53 + 39 keypad | Text "संख्याएँ जोड़िए और सही जोड़ टाइप करिए।"; tables built; "दहाई बनाइए" from start; idle hints | card | ✅ DONE | heading verbatim; greyed button from start; idle hints |
| 47 | p10 G4 | 53 + 39 keypad | VO "53 और 39 को जोड़िए और सही जोड़ टाइप करिए।"; answer counter + hand nudge; tap opens keypad | engine | ✅ DONE | one answer in the written sum's ?? (hand after 7 s), keypad on tap (user decision: as deck) |
| 48 | p10 G4 | 53 + 39 keypad | Correct "शाबाश! 53 और 39 का जोड़ 92 है।" numerals lit in sync | card | ✅ DONE | vo_g4r_correct with numbers lit |
| 49 | p10 G4 | 53 + 39 keypad | WA1 "ब्लॉक्स को गिनिए और सही जोड़ टाइप करिए।" WA2 "…कुल 9 दहाइयाँ और 2 इकाइयाँ हैं।" WA3 keys 9 then 2 lit | engine+card | ✅ DONE | WA1/WA2 lines; WA3 keys 9 then 2 (autoplay: 'guided key 9', 'guided key 2') |
| 50 | p11 P1 | 67 + 29 mcq | Text "संख्याएँ जोड़िए और सही संख्या चुनिए।"; options 816 / 86 / 96; VO "सही जोड़ चुनिए।" | card | ✅ DONE | heading verbatim; options 816/86/96; vo_ask_pick (File8 clip, same words) |
| 51 | p11 P1 | 67 + 29 mcq | Correct "शाबाश! 67 और 29 का जोड़ 96 है।" answer into "?" | card | ✅ DONE | card flies into ? |
| 52 | p11 P1 | 67 + 29 mcq | WA1 tables built + "ध्यान से देखिए, क्या इकाइयों से नई दहाई बन रही है?" | engine+card | ✅ DONE | WA1: tables built + vo_new_ten_q (autoplay --wrong 3) |
| 53 | p11 P1 | 67 + 29 mcq | WA2 blocks move to the third table (options hidden), first two go, sum centred + "ब्लॉक्स को गिनिए और सही जोड़ चुनिए।" | engine | ✅ DONE | WA2: options hidden, merge incl. new ten + red 1, sum row alone, then vo_h1_pick |
| 54 | p11 P1 | 67 + 29 mcq | WA3 right option lit | engine | ✅ DONE | WA3: right card lit, others faded |
| 55 | p12 P2 | 47 + 34 keypad | Text "संख्याएँ जोड़िए और सही संख्या टाइप करिए।"; VO "47 और 34 को जोड़िए और सही जोड़ टाइप करिए।"; answer counter + hand; keypad | card | ✅ DONE | heading verbatim; prompt line; ?? + hand after 7 s; keypad on tap |
| 56 | p12 P2 | 47 + 34 keypad | Correct "शाबाश! 47 और 34 का जोड़ 81 है।" | card | ✅ DONE | vo_p2r_correct |
| 57 | p12 P2 | 47 + 34 keypad | WA1 wiggle · WA2 blocks built + moved to the third row + "…कुल 8 दहाइयाँ और 1 इकाइयाँ हैं।" (said "1 इकाई") · WA3 keys 8 then 1 | engine+card | ✅ DONE | WA1 wiggle only; WA2 merge + line ('1 इकाई'); WA3 keys 8 then 1 (autoplay) |
| 58 | p13 P3 | 27 + 66 keypad | Text "संख्याएँ जोड़िए और सही संख्या टाइप करिए।"; VO "27 और 66 को जोड़िए और सही जोड़ टाइप करिए।" | card | ✅ DONE | heading verbatim; prompt line |
| 59 | p13 P3 | 27 + 66 keypad | Correct "शाबाश! 27 और 66 का जोड़ 93 है।" | card | ✅ DONE | vo_p3r_correct |
| 60 | p13 P3 | 27 + 66 keypad | WA1 wiggle · WA2 blocks + "…कुल 9 दहाइयाँ और 3 इकाइयाँ हैं।" · WA3 keys 9 then 3 | engine+card | ✅ DONE | WA1 wiggle; WA2 merge + line; WA3 keys 9 then 3 (autoplay) |
| 61 | p14 P5 | 48 + 34 | delete | card | ✅ DONE | slide not in card |
| 62 | p15 CEL | celebration | "शाबाश! आपने संख्याओं को जोड़ना सीख लिया, जिनमें इकाइयों से नई दहाई बनती है।" | card+VO | ✅ DONE | vo_cel10 + File8 celebration Swiftie (lip-sync measured on rebuild) |
| 63 | all | voice-over | 55 new lines rendered as audio (Gemini TTS, voice Kore, as File8) | VO | ⏳ PENDING | key returns HTTP 402 "prepayment credits depleted"; lines are in the card, play as silent beats; `python tools/build_vo.py` then `python tools/lessons.py` |
| 64 | p3/p5 | art | Ravi & Sona portraits (user: generate new) | art | ⏳ PENDING | same 402; placeholders = draft's Aaru/Pari art; `bash tools/gen_story_kids.sh` |

## Deck slips fixed (said / shown correctly)
- p5 VO1 "23 और 18 का जोड़ 42 है।" → 41 · p9 (slide 10) correct "35 और 25 का जोड़ 43 है।" → 60
- p7 VO11 "…3 इकाइयाँ है" → हैं · p12 WA2 "1 इकाइयाँ हैं" → "1 इकाई हैं"
- p1 title "संख्या जोड़, नई दहाई बनाकर।" painted without the danda (a title)

## Verification
Headless autoplay of every slide (a bot that taps the pulsing blocks, the + buttons, "दहाई बनाइए", places the rod,
answers): all 12 slides play to the end, **0 console errors**; answer screens re-run with 3 wrong answers first - every
help step fires (G2, G4, P1, P2, P3). Not yet heard with the real voice (#63) - the cue timings are estimates until the
clips exist (`lessons.py` re-measures them from the clips).

## Changed beyond the deck
- The whole game moved from the draft's engine onto File8's shell (the user's instruction) - so a card diff against the
  draft is not meaningful; every slide was rebuilt from the deck.
- File8 behaviours kept that the deck doesn't mention: 7 s idle reminders, "शाबाश" only on a first try, the sum row
  alone + digit badges in the P-hints (File8's soloSum), the walking cover children (Rumi & Rohan).
- Removed: File8's game (no game page), File8-only voice clips and portraits (pruned from assets).

## Observations - noticed, NOT changed
- Deck slide order: "Page 9" (35 + 25) comes before "Page 8" (46 + 26) - built in the deck's slide order.
- G4 / P2 / P3: the deck's "9, then 2" types the tens first; File8 (your direction 2026-10-29) types the ones first
  ("addition always starts from ones"). Built as the deck - say if you want ones-first here too.
- P2/P3 WA1 is a wiggle only (no line), as the deck - the child hears nothing new on the first mistake.
- Register: all आप (टैप करिए / बनाइए) - consistent.

---

# Round 2 — user changes (2026-11-06)

| # | ask (summary) | status | what was done / proof |
|---|---|---|---|
| R1 | all Hindi VO generated (Indian accent) if the Gemini key fails; reuse File8's VO where it fits the PPT | ✅ DONE | 84/84 lines on disk: 25 are File8's own clips (identical words), 59 rendered with edge-tts `hi-IN-SwaraNeural` (`tools/build_vo_edge.py`, File8's finishing chain); cue times re-measured from the clips |
| R2 | cover like File8 | ✅ DONE | `pile: true`: Rumi & Rohan walk in carrying 26 and 18, the ones gather (ten of them stack and become a rod), then the tens; the pile glows, the cheer — no written sum (as File8) |
| R3 | page 1: no heading; table/blocks the size of the other pages; button pulse as → | ✅ DONE | heading removed; the page now uses the stacked table's row (same G / rowH / column width), centred in the card; `.pv-make.pulse` = the → button's exact animation |
| R4 | page 2 in sync with VO, as File8 page 1 | ✅ DONE | same module as File8; with real clips the names, blocks, 23, + 18, line and ?? come on their words |
| R5 | page 3: as File8; ones further apart; button centred under the table; the forming ten stayed out of the table | ✅ DONE | cube gap doubled (G×.5); button at the table's centre under it; makeTen stacks the cubes at the rod's width so the ten stays in its cell |
| R6 | carry rod goes into the table's heading row (no words, taller); small rod; child taps it down; carry number in a green circle above the written sum | ✅ DONE | carry row (head 80, no दहाई/इकाई words — user's choice), the child drags the new ten to a tile there (it shrinks), taps it down with the tens; green "1" badge over the first number's tens digit |
| R7 | page 4 as File8 page 3, carry number above the addition | ✅ DONE | pile animation as File8 + ten ones becoming the 4th rod; green "1" over 23 as it forms |
| R8 | all pages: ones spacing, button centred under the table, pulse as → | ✅ DONE | in the shared table/button code (T3, G1–G4, the P-hints) |
| R9 | pages 6, 7: carry hidden behind the instruction panel | ✅ DONE | the solo sum row and written sum lower (y 244→300; P-hints 272/262→330/320) |
| R10 | typing must start from the ones | ✅ DONE | keypad back to ones-first everywhere (G4, P2, P3); WA3 keys light ones then tens |
| R11 | hints as File8 unless the PPT names them | ✅ DONE | WA3 now adds File8's lines: cards "सही जोड़ वाली संख्या यह है।" / "सही संख्या यह है।"; keypad "कुल 2 इकाई हैं, तो सही संख्या यह है।" then the tens line, idle "सही संख्या यह है।"; WA1/WA2 stay as the PPT |
| — | test muted | ✅ DONE | all test browsers run with `--mute-audio` |

Verification (muted headless autoplay): all 12 slides play to the end, 0 game errors (only the local test server's favicon 404);
G2, G4, P1, P2, P3 re-run with 3 wrong answers — every help step fires. Still to ear-check: the 59 edge-tts clips are
stand-ins (re-render with Gemini `python tools/build_vo.py --force <ids>` or recordings `--from <folder>` before release).
Ravi & Sona are still the placeholder art (`bash tools/gen_story_kids.sh` once the Gemini key has credit).
Kept on page 1 only: the दहाई / इकाई words on the table (no carry there, and its VO says "दहाई की जगह").

# Round 3 — user changes (2026-11-06)

| # | ask (summary) | status | what was done / proof |
|---|---|---|---|
| S1 | दहाई / इकाई stay in the table head; only when the carry rod goes up do they go and the head grows; carry number a little higher | ✅ DONE | `V.openCarry()`: called once the ten is made (and in the P-hints' animation) — the words fade, the head grows 44→80, the rows, blocks, grey copies and written sum slide down; the solo sum row gets its words back; green badge raised (−.42em) |
| S2 | page 1: bigger table | ✅ DONE | G 27, row 176, head 58 (was the other pages' 19 / 122 / 44) |
| S3 | hand nudge with "अब दहाइयों को जोड़िए" on the head-row rod (and on the ones) — first time only, later pages only when idle | ✅ DONE | `PV_FIRST_TAP` in moveKind: the hand on the first ones block / on the carried ten the first time each kind is added in the lesson (page 3 in a play-through); probe: hand shown 5.6 s in with the ones tappable; logged under the carry rod at the tens |
| S4 | page 9: the written sum hidden behind the options after a wrong answer | ✅ DONE | WA1 moves the cards under the written sum's "?" (≥ its bottom + 34); with the plain head the "?" now ends at ~511, cards at 545 |

Verification (muted): T1, T3, G1, G2 played through; P1 with 2 wrong answers; 0 game errors.

# Round 4 — File8's common changes (2026-11-30)
User: "the changes you did for this file [File8] of lead review and my last 3-4 commits … apply the same changes there as well". The game
items do not apply (File10 has no game page). Choices made (user: "go ahead"): the hand on every pulse replaces the first-time-only hand
(S3); File6's keypad as in File8 - ones box first, so the 3rd help lights the ones digit first (was 9 then 2, `cfg.ltr`); G1's 5 s
make-ten guide kept (a guided step, not an inactivity nudge).

| # | Change (from File8) | Status | How |
|---|---|---|---|
| 1 | The play button greys while the greeting is replayed | ✅ | `sg-shown` / `setStartBtnReady(false)` on a speaker replay, `.sg-btn.sg-shown.sg-waiting` |
| 2 | The speaker never flashes blue between two lines | ✅ | `body.spk-busy` (on while a clip plays, off 0.7s after), `C.seq` from the page's first frame |
| 3 | Every lit digit goes off by itself after 1.1s | ✅ | `lightDigit(card, which, on, ms)`; every call lights with 1100 |
| 4 | More space between the cover title's words | ✅ | `.sgw-t` / `.sgw-b` `word-spacing:.12em` |
| 5 | A number already on screen never blinks when the next line starts | ✅ | `show()` pops only what was hidden |
| 6 | Dev menu: mute / unmute | ✅ | 🔊 / 🔇 on the dev nav (`?dev=1`), remembered (localStorage `devMute`) |
| 7 | A green answer box goes back to normal after a moment | ✅ | `settleGreen` (the written sum's digits, the typed answer) |
| 8 | T2 (the story): no heading | ✅ | `prompt_hi` "" - its line is still said |
| 9 | Bigger ones | ✅ | `vtable`: the ones 1.3 x where the row has room for 16 of them (a sum row holds up to 16 before the ten is made): main 21px (was 18), P1's help 19 (16), page 1 30 (27); the gap as before; a bigger tap area (7px) |
| 10 | Only the दहाई / इकाई word lights, not the head strip; it pulses with «… 2 दहाई और 8 इकाई …» | ✅ | `.pv-hw` spans, `beatHead` (T3 / G1); the words still fade when the carry row opens |
| 11 | The + buttons only while blocks are added; the hand on the + at once | ✅ | T3: out after Swiftee's demo, back for the child's build; G1: in after «… दहाई और … इकाई हैं»; `childBuild` `handOn` |
| 12 | The answer cards pulse on inactivity | ✅ | `mcq` `.idle-pulse` (G2, G3, P1) |
| 13 | P2 / P3: the question's numbers light as they are said | ✅ | cue `prompt` (lessons.py, from the clip) |
| 14 | The hand on every pulse (lead review 2026-11-27) | ✅ | `tapAcross`: the hand on the first block to tap - for the tens the carried ten in the head row - as the step starts, on the next after each tap, and on the idle pulse (was the first time only, `PV_FIRST_TAP`, gone); the make-ten button: the hand as it starts to pulse and on inactivity (was T3 / G1 on inactivity only, `data.idle_hand`, gone) |
| 15 | Cue times measured from the recordings | ✅ | `frac_at`: a line cut at its sentence marks, each part timed in its own stretch of speech (the recordings' pauses) - every «शाबाश» line moved (G1's 28: 0.96s → 1.75s, where it is said); `count_cues`: each counted number at its own stretch (page 1: एक 4.49s … दस 11.18s; it was ~1s late) |
| 16 | File6's keypad, opening by itself (G4, P2, P3) | ✅ | `numpad` `cfg.split`: the ones box first - it pulses, the digits-only pad opens beside it by itself, a digit fills it and the pad goes; then the tens box; both in: checked. 3rd help: the pad opens at each box with only its digit lit (ones first) + "कुल 1 इकाई …" / "कुल 8 दहाई …" |
| 17 | P1-P3's 2nd help: no digits written under the table | ✅ | the merge animation only (page 1's "13" stays) |
| 18 | Inactivity 12 s | ✅ | `IDLE_MS` 12000 and the card's `nudge_timeout_ms`; G2-G4's make-ten guide with it (G1's 5 s kept) |
| 19 | Sound effects: never cut | ✅ | 6 pooled players, a new sound takes a free one; one nudge chime per pulse |
| - | A bigger table on G2-G4 (File8's `PV_ADD_LAY.big`) | ✗ not done | no room: the carry row (80px) on top and the "दहाई बनाइए" button under the table - taller rows push the button off the stage |
Verified in the browser (muted): every page opens with 0 errors; G1 / G2 / G4 played through (the hand on the +, the first ones block, the make-ten button, the carried ten; the cards pulse after 12 s; G4's keypad opens at the ones box, then the tens box); P2 with three wrong answers (no badges, the carried 1 over the sum, 3rd help 1 then 8, 81 filled); P3's 3rd help lights only 3; page 1 and P1's help: the bigger ones fit their rows. Cache version `?v=20261130a`.

# Round 5 — user's fixes (2026-11-30)
| # | Asked | Status | How |
|---|---|---|---|
| 1 | Cover: no text when the ones form a ten - the animation only | ✅ | `regroupCover`: the box and the ten forming stay; «10 इकाइयाँ = 1 दहाई» / «1 नई दहाई» gone |
| 2 | No button can be tapped until the VO has finished - the «दहाई बनाइए» button could | ✅ | `body.vo-busy`: the «दहाई बनाइए» button and the carry tile take no tap while a line plays (as the blocks, cards, keys already) - page 1's button went live during «इस बटन पर टैप करिए…» |
| 3 | Bigger blocks and tables where there is room; bigger ones, further apart, not too big beside a ten | ✅ | Page 1: rows 210 (176); T3: rows 140 (122), the table lower inside the card, the written sum further right; G1-G4 and the P2/P3 help: G 22 (18), rows 140 (122), the table a little left, the written sum and the keypads clear of it; P1's help rows 130 (112). The ones (`vtable`): as big as the most ones the page's sum row will hold (`maxOnes`) can stand with a margin, at most 1.45 x the rod's width, half their width apart (T3 / G 23-25px, were 19-21) |
| 4 | The + buttons only when the child adds blocks | ✅ | T3: Swiftee's 23 comes in block by block with her lines, no + buttons; they come for the child's 18 (File8's T2 still shows them, greyed, for Swiftee's demo) |
| 5 | The carry: the hand's drag three times, then after 12 s idle again until the child taps or drags; on «अब हमारे पास कुल…» the gone head words still lit | ✅ | `placeCarry`: the ghost drag with the hand three times as the step starts, three times again after every 12 s of no action, on every page (was once / without the hand on G1-G4). `.pv-vt-carry .pv-hw` hidden - no glow of the gone words |
| 6 | The carried ten in the head row a little bigger | ✅ | the carry row 96 (80), its ten 0.84 of it (0.78): 81px (62) |
| 7 | «दहाई बनाइए» only when a ten is to be made | ✅ | G2-G4: no greyed button from the start (`make_btn` gone); it comes with the ring once the ones are down |
| 9 | P1: the ten forming from the ones touched the table's border | ✅ | P1's help rows 130 and its ones sized for its 16 (4 rows with a margin): measured 6px under the line, 12px over the border |
| 10 | Turn off the translation as File8 | ✅ | both HTML files began «6<!doctype html>»: the page ran in quirks mode and the head's `notranslate` meta fell outside the head. The «6» removed - standards mode, as File8 |
| 8 | More VO where it is silent | ⏳ recommended, not built | see the hand-over notes |
Verified in the browser (muted): every page 0 errors, standards mode; T3, G1, G2, G3, G4 played through (no + buttons during Swiftee's demo; no «दहाई बनाइए» before the ones are down on G2-G4; the carry's drag 6 times in 22 s - 3 at once, 3 after 12 s; the tables inside the card / the stage; G4's keypad clear of the sum); P1's help (the ring and the new ten inside the row); P2 with two wrong answers; page 1 (the button takes no tap during its line). Cache version `?v=20261130d`.

# Round 6 — user's fixes (2026-11-30)
| # | Asked | Status | How |
|---|---|---|---|
| 1 | T3: the → button overlapped the table | ✅ | T3's table rows 126, top 100: it ends at 574 with the carry row (the → button's top is at 599); its top inside the card's edge |
| 2 | The cards: a new order every visit | ✅ | they were shuffled every time already; the last order is now remembered across reloads too (localStorage), so a visit never repeats the one before |
| 3 | The whole instruction panel changed instead of only its text | ✅ | G2-G4's second instruction: only the text pops (`#promptText`), the band stays as it is (it popped the whole band) |
| 4 | A VO for the «दहाई बनाइए» button | ✅ | G2-G4: «10 इकाइयों से 1 दहाई बनती है। इस बटन पर टैप करके दहाई बनाइए।» - G1's clip (`vo_g1r_tap`, no new recording); the ring on its start, the button on «इस बटन» |
| 5 | The keypad almost touching the written sum | ✅ | G4: the table and the sum a little left (cx 460, sum at 905) - the keypad 38px from the sum (was 13); P2 / P3: 107px (unchanged) |
| 6 | P1: the cards overlapped the number box for a moment | ✅ | on the 1st wrong answer the cards go under the sum's place first, then the sum glides beside the table (they crossed it as it moved); measured every 40ms: 0px overlap |
| 7 | Still translated | ✅ (verify on a fresh copy) | the page is now exactly as File8 in the browser: standards mode, `translate="no"` + `notranslate` on `<html>`, the `notranslate` meta in the head (before the «6» fix it fell outside the head). A copy that still translates is an old one: the browser's cached HTML or the deployed site (last deployed with the «6») |
Verified in the browser (muted): every page 0 errors; T3 to its end (table 562-574 < → 599); G2 / G4 play `vo_g1r_tap` with the button; G4's keypad gap 38px; P1's first hint 0px overlap. Cache version `?v=20261130f`.

# Round 7 — T3's demo, the sound effects (2026-11-30)
| Asked | Status | How |
|---|---|---|
| T3: show the + buttons with the hand while Swiftee builds 23 | ✅ | back as before Round 5: the + box with Swiftee's hand tapping it (`demoAdd`), out after it, back for the child's 18 (Round 5's item 4 undone) |
| "sfx for tapping blocks are missing … formation of blocks sfx … File8 has them" | ✅ | Measured in the browser: File10 played the same sounds as File8 on the same actions (only T3's demo had lost Swiftee's taps - Round 5). Made clearer: a tapped block's tap sound at once (`tapAcross` `PVSFX.tap` - the only sound was its landing knock 0.5s later); the hand moving on to the next block no longer rings the nudge chime each tap (`placeNudge(el, quiet)` - both definitions); the ten forming: a knock as each cube lands on the stack and the sparkle as the rod appears (`makeTen`). Per tap now: the tap + the landing knock; the ten: 13 sounds + the chime (was the chime only) |
Verified in the browser (muted, sound calls counted): T3's demo with the + box and the hand; block taps, the make-ten; every page 0 errors. Cache version `?v=20261130h`.

# Round 8 — VO where the pages were silent (2026-11-30)
User: "use the existing VOs … give me the list of the VO that need to be newly generated".

| Where | Line | Clip |
|---|---|---|
| G2-G4, before the ones are tapped | «पहले इकाइयों को जोड़ते हैं।» | reused - G1's `vo_g1_o_add` |
| G2-G4, the «दहाई बनाइए» button (Round 6) | «10 इकाइयों से 1 दहाई बनती है। इस बटन पर टैप करके दहाई बनाइए।» | reused - G1's `vo_g1r_tap` |
| T3, G1-G4, as the ten appears | «बहुत बढ़िया! 10 इकाइयों से 1 दहाई बन गई।» (the new ten beats) | reused - page 1's `vo_t1_made` |
| G2-G4, the carry drag | «नई दहाई को दहाई की जगह रखिए।» | reused - G1's `vo_g1r_place` |
| G2-G4, before the tens | «अब दहाइयों को जोड़िए।» | reused - G1's `vo_g1r_t_add` |
| P1-P3's 2nd help, as ten ones become the new ten (~8s silent) | «देखिए, 10 इकाइयाँ मिलकर 1 नई दहाई बनाती हैं, जो दहाई में जाती है।» | **NEW - to record** (`vo_merge_ten`; on the pages once its clip is in - lessons.py) |
The manifest lists `vo_merge_ten` as TO RECORD. Verified in the browser (muted, VO logged): G1, G2, G4, T3 play every line in order; every page 0 errors. Cache version `?v=20261130i`.

## Round 9 - 2026-12-01: the new recordings, File8's SME rules, the SME's File10 review
| Asked | Status | How it is built |
|---|---|---|
| "I've added new VOs for the file10 … incorporate those VOs" | ✅ | All 85 lines re-recorded (`assets/voiceover/voiceovers/` → kept in `vo_recordings/2026-12-01/`), finished by `tools/build_vo.py --from` into `assets/voiceover/*.ogg`; every cue re-measured on them (T1's count 1 s apart, checked against the clip's pauses). `vo_merge_ten` now plays in P1-P3's 2nd help. Two texts follow the recordings: `vo_g1r_tap` «दहाई बनाइए।» (the SME's shortened line - G1-G4; the ring and the button come with it) and `vo_cel10` «बहुत बढ़िया, दोस्त! तुमने कमाल कर दिया!» (File8's end line) - matched by sound, to be confirmed |
| "Same rules jo first wali file me update karrhe ho" - highlights ("P2: same highlight ka issue … orange cards … common in both the file"; "G2: sync karne h (saari slides me)") | ✅ | File8's `sayEl`: P2/P3's yellow card on every number said, synced to the clip - T1's 13, T2 23/18, T3 23/18 (and their digits, «…से 18 बनाइए»), T4 23/18/41, G1 28/15 (both mentions), G2-G4 prompts, every last line (a, b and the sum) |
| T1: "pulsate while counting" | ✅ | Each counted cube pulses 1.5x (it was 1.16x) and stays lit with a warm glow until the total (the old lit state was cancelled by a later rule) |
| G1: "Plus button for 10 and ones ka deactive" | ✅ | `childBuild` (T3's 18, G1's 28 and 15): the ones + grey until the tens are made; the hand back on the + 1.5s after the last tap (File8's T2 rule) |
| G2: "sahi jod wali snkhya yeh hain… to hand nudge ajaye" | ✅ | `pvReveal`: G2, G3, P1's 3rd wrong card - the hand on the right card on «यह है», there until it is tapped |
| "inactivity pe … jo last VO hogi, inactivity pe woi play ho" (all) | ✅ | The reminder is the last help's line: the cards - the 1st help, the 2nd (its blocks beat again), the right-answer line with the hand; the keypads (P2, P3, G4) - h1 / h2 / «कुल X इकाई…» then «कुल X दहाई…»; before any help the short ask |
| Every keypad page: the hand | ✅ | File8's: the hand on the box 1s, then the keypad opens by itself and the hand goes (P2, P3, G4 - every box, after wrong answers too) |
| P1: "second wrong attempt … table … size thoda badha dein" | ✅ | `growSolo`: the sum row alone grows 1.35x into the empty room; the written sum (and its carry badge) stays, the cards under it |
| G3: "dahai banaiye ke liye VO short" | ✅ | The new short recording of `vo_g1r_tap` |
| P1's 3rd wrong line (File8's rule) | TO GENERATE | `vo_is_96` «कुल 9 दहाई और 6 इकाई हैं, तो सही संख्या यह है।» - until recorded «सही संख्या यह है।» (the hand already comes on «यह है») |
Verified in the browser (muted): T1 mid-count; the highlights logged against the clips (T2, T3, T4, G1, G2, P1, P2); T3 / G1 - an early ones + tap adds nothing; G2 / P1 - after each wrong card, 14s idle: the 1st help, the 2nd, the right-answer line with the hand on the card; P2 / G4 - the same on the keypad, the hand on each box before it opens; T3, G1, G3 played through (VO in order); all 12 pages 0 console errors. Cache version `?v=20261201b`.

### 2026-12-01 (Round 10) - highlight, table, end button
| Asked | Status | How it is built |
|---|---|---|
| "why its adding a line between both the digit when it highlights … highlight the numbers just like file8" | ✅ | The T1-card rule (`.pv-num.pv-lit`) also matched the written sum's cards and filled the strip between their digits: it is for a plain card only now (`:not(.pv-vc)`) - each digit box lights on its own, as File8 |
| "the table on the hint screen of g2/g3 still feels small (in file8 its okay)" | ✅ | G2 / G3: once the sum row stands alone it grows 1.2x into the room at its left (`growSolo`, as P1) - its rods 138px tall (File8's 123), the written sum and the cards where they were |
| "the end celebration screen the next button should not be tapable (do not make it disable)" | ✅ | `#endBtn{pointer-events:none}` and no keyboard focus - it looks exactly as before; a tap does nothing (so the `proceed_next` signal is no longer sent from it) - the same in both files |
Verified in the browser (muted): G2's highlight - only the digit boxes lit; G2's grown table clear of the written sum and the cards; the end arrow - a tap does nothing, it looks the same; 0 console errors. Cache version `?v=20261201c`.

### 2026-12-02 - the end screen's arrow
| Asked | Status | How it is built |
|---|---|---|
| "the next button will be there in the page where its needed and it will be disabled, it will enabled when VO finishes" (both files) | ✅ | Replaces 2026-12-01's no-tap rule: the arrow shows greyed and disabled from the start of the celebration; `pvEndReady()` lights it (yellow, its glow) when the celebration line ends - from the line's own end in the Swiftee wrapper; 15s at the latest if the line never plays. Its tap sends `proceed_next` again |
Verified in the browser (muted): a tap while greyed does nothing; the arrow lights as the line ends (File8 3.9 s into «बहुत बढ़िया, दोस्त!…», File10 4.1 s), then a tap goes through; 0 console errors. Cache version `?v=20261202a`.

## Lead review - 2026-12-03 (both files)
| Asked | Status | How it is built |
|---|---|---|
| "In title there is some kind of break (gap) between the text (one word)" | ✅ | The cover title's paint had `letter-spacing:1px`, which pulls a Devanagari word's letters apart and breaks its top line («संख्या ओं»): now 0 |
| "increase the size (height) of main area (blue box) … tens blocks looks too small compare to ones … blocks a little bigger" | ✅ | The tutorial card is taller (stage 18-738, was 76-698; the → button down with its bottom); its pages use the room - T1 (the make-ten table: rows 290, rods 208 x 31 - the ones 1.15x the rod's width, they were 1.45x), T2 / T4 (the kids 150, rods 172-180 tall), T3 (rows 156, the carry row on top; the written sum moved right, clear of the table). Nothing under the → button or the mascot |
| "the main bg of this file should be white not shade of white" | ✅ | `--bg` #FFFFFF (was #FAF7F1) and the page round the stage white; the cover keeps its own |
| "Extract the same sfx for plus button from ananya files … and use in the plus button" | ✅ | `assets/sfx/sfx_block.ogg` from github.com/ananya-goswami/MTG2A01_L03_S01 (her + tap's one knock): every + tap plays it - the child's builds, Swiftee's demo taps - in place of the tap + the block's own sound (`PVSFX.plus`; − keeps the tap) |
| "In t3, the numbers should be aligned with the blocks" | ✅ | The written sum's cards on their rows: 23 on the first kid's blocks, 18/14 on the second's, the answer on the pile (T1's ask page the same) |
| "In p2 and the screen where we have keypad, increase the size of final table in the wrong attempt" | ✅ | P2 / P3's 2nd help: the sum row alone grows 1.12x (File10's table is wider - 636 against File8's 532 - so it reaches File8's size sooner: 712 x 206), clear of the written sum's "+" and the keypad (as P1) |
Verified in the browser (muted): the title zoomed - one top line per word; the tutorial pages measured (tables, cards, the → button, the mascot) and screenshotted; a + tap plays sfx_block; P2 / P3's grown table; every page 0 console errors. Cache version `?v=20261203b`.

## 2026-12-03 (2) - the blocks' sizes, P2 / P3's 2nd help, the game
| Asked | Status | How it is built |
|---|---|---|
| "increase the size of tens blocks, from g1 to the last screens, the ones blocks cube looks bigger compare to tens … similar size … make the table and blocks bigger as possible" | ✅ | A cube is now 1.1x a rod's width everywhere (it was up to 1.45x - bigger-looking than the tens), the tutorial card too; the tables as tall as the screen allows: G2-G4 a new 'big' layout - rows 164 (were 140), rods 134 tall (115); G1 and the P-helps rows 152 (rods 125) - G1's + buttons under it end at 741. G1-P3 move on by themselves - no → button to make room for |
| "for p2/p3 tables after 2nd wrong attempt, I want the format like uploaded image" | ✅ | `moveSolo`: the written sum at the top middle (its carry badge clear of the band), its answer boxes under the line; the table at their left, its top level with the boxes; the keypad at their right, the same top |
| "in the game part too when we're adding both the numbers … the size of blocks needs to be increase" | ✅ | The adding board: rods 154 tall (were 127), the ones 1.1x their width; the keypad rounds' 2nd-help board rods 134 (107) - no game page in this lesson, kept in step with File8 |
Verified in the browser (muted): measured and screenshotted G1's build, G2 with the carry row open, G4, P2's 2nd help; every page 0 console errors. Cache version `?v=20261203c`.

## 2026-12-03 (3) - G1: the hand on the +, the table smaller while adding
| Asked | Status | How it is built |
|---|---|---|
| "in g1 the hand nudge on the plus button … should be on the plus icon, but its hiding the plus icon" | ✅ | `placeNudge`: on a + / − button the fingertip rests on the circle's lower rim - the sign stays seen (every + : T-pages, G1) |
| "the blocks in this page still looks small … when adding the blocks the table should get little smaller to adjust the plus buttons and after adding all the blocks, the table size gets increase" | ✅ | `zoomLayer`: G1's table is now G2-G4's size; while the + buttons stand under it, it and its written sum show at 0.82x (the buttons and the hand fit under it); once both numbers are built it grows to full size (rods 134 tall) for the tapping - and the new ten's carry row |
Verified in the browser (muted): G1 at the build (the + seen above the fingertip, the buttons under the smaller table) and after it (the full table); G1 / T2 played through; 0 console errors. Cache version `?v=20261203d`.

## 2026-12-03 (4) - P2 / P3 as the user's screenshot; every page centred
| Asked | Status | How it is built |
|---|---|---|
| "for the p2/p3 the screen should look like this, the element should be align and position like this" | ✅ | The 2nd help: the written sum at the top, its answer boxes under the line; the table (613 wide) at their left and the keypad at their right, both their tops on the sum's line; 24px from the table to the line, 39 from the line to the keypad; the three centred on the page |
| "in each page all the elements should be centered aligned currently most elements are left aligned" | ✅ | Measured (the content's box against the stage's centre, 666) and moved: T1 / T2 / T4 +27; G1-G3 table + written sum (were ~125px left); G4 its own layout - table, sum and keypad centred together; G2 / G3's cards screen; P1's helps (+100); P2 / P3 before help (the sum + keypad, -45). Now each within ~30px (T3 stays 32px right - centred, the table's corner would meet Swiftee's raised hand; T1 was already) |
Verified in the browser (muted): each page measured before and after, P2's 2nd help against the screenshot; every page 0 console errors. Cache version `?v=20261203f`.

## 2026-12-03 (5) - the block-tap sound ; the typing pages' 1st wrong answer
| Asked | Status | How it is built |
|---|---|---|
| "extract the same sfx that is used for blocks tapping from the annaya's file and use in this" | ✅ | Her `transfer()` plays `sfx_block` the moment a block is tapped (the same file as her + button) and nothing when it lands: `PVSFX.block()` in `transfer` - every block tapped or moved (the helps' moves too); the landing knock and the tap tone are gone |
| "typing wale questions me pehle wrong attempt par koi feedback nahi hai. please add vo plus highlighting feedback as you've kept for vertical addition file8" | ✅ (new lines TO GENERATE) | P2 / P3's 1st wrong answer (it was a wiggle only): File8's line with the digits lit as named - `vo_p2r_h1` «ध्यान से देखिए— 7 इकाई और 4 इकाई; 4 दहाई और 3 दहाई। अब सही जोड़ टाइप करिए।», `vo_p3r_h1` «… 7 इकाई और 6 इकाई; 2 दहाई और 6 दहाई। …» (TO GENERATE); until recorded «ध्यान से देखिए, क्या इकाइयों से नई दहाई बन रही है?» with both ones digits lit on «इकाइयों», the tens on «नई दहाई»; again on inactivity. G4's 1st help «ब्लॉक्स को गिनिए…»: the sum row's tens, then ones, beat with it |
Verified in the browser (muted): a block tap plays sfx_block only; P2's 1st wrong - the line with 7 and 4 lit, again on inactivity; G4's 1st help; every page 0 console errors. Cache version `?v=20261203h`.

## 2026-12-03 (6) - G4 centred, clear of the band ; the new VOs
| Asked | Status | How it is built |
|---|---|---|
| G4: "its upper part still gets hidden behind the instruction panel and its not centered aligned" | ✅ | G4 now has G1-G3's centred table (it stood left all along for a keypad that comes only at the end - and its top-left corner went under Swiftee's circle in the band); as the typing starts the table + written sum slide left and shrink to 0.9x (`zoomLayer.move`), 8px down, so the keypad fits beside them - the three centred, the table's corner clear of the band. Measured: tapping 3-4px from the centre, with the keypad 1-3px |
| "I've added new VOs so implement those as well" | ✅ | `vo_p2r_h1`, `vo_p3r_h1` (the user's .wav, kept in `vo_recordings/2026-12-03/`) finished by `tools/build_vo.py --from`: P2 / P3's 1st wrong answer now says them, each digit lit as it is named (cues measured from the clips); `vo_is_96` still TO GENERATE |
Verified in the browser (muted): G4 before / with the keypad measured and screenshotted; P2's 1st wrong - the new line, its digits lit; every page 0 console errors. Cache version `?v=20261203j`.

## 2026-12-03 (8) - the cover title: one top line per word
| Asked | Status | How it is built |
|---|---|---|
| "no gap between any text (yes there will be gap between word) … all the text should be under the shiro rekha" (both files) | ✅ | The title was a textPath on the arc - the browser set each letter cluster on the curve by itself and the top line broke between them. Now each word is one straight run of text (shaped whole, its shirorekha unbroken), placed on the same arc at its own point and turned to its slope; the paint, the white rim and the dark shadow as before |
Verified in the browser (muted): the cover title zoomed in both files - each word one unbroken top line; 0 console errors. Cache version `?v=20261203k`.
