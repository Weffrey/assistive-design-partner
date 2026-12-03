# Worked example: a playing-card holder for Sam

This is a shortened, made-up conversation that shows how the skill works from start to finish. The person talking is a parent, and the end user is their 14-year-old son. Bracketed tags like **[PM]** show which role is speaking.

---

## 1. Checking what's needed

> **Parent:** My son Sam has very weak grip in both hands. Family game night is our thing, but he can't hold his cards, so someone always holds them for him and everyone can see his hand.
>
> **AI [PM]:** It sounds like you'd like to work through this properly, from understanding the problem to something Sam can test. That usually takes a few short conversations, and we can pause anytime. Can Sam join, or can we check answers with him? His views come first.
>
> **Parent:** He's right here.

## 2. The interview: one question at a time

> **AI [Systems]:** Hi Sam. Tell me about the last game night. What happened with your cards?
>
> **Sam:** I can't hold more than two cards. If they're on the table, my sister sees them. I hate asking someone to hold them.

The interview goes on, one question per message, about the games they play (Uno, Go Fish), where they play (the kitchen table), what Sam's hands can do (slide cards, light pushes, no pinching), what he'd refuse to use ("nothing that looks like hospital stuff") and their budget (about $20).

> **AI [Systems]:** Here's what I understood:
>
> **Problem:** Sam needs a way to hold and see up to 10 cards at the kitchen table, hidden from other players, without gripping, so he can play on his own like everyone else.
>
> **Needs:** R1 holds 10 cards upright with no grip · R2 cards hidden from other players · R3 Sam can add and remove cards by sliding
> **Wants:** R4 looks like a game accessory, not medical equipment
> **Constraints:** R5 under ~$20 · R6 stable on a smooth table
>
> Did I get this right? What would you change?
>
> **Sam:** Yes. Can it be blue?
>
> **AI [Systems]:** Added as a want. Here's our board:

```
PROJECT BOARD: Card holder for Sam                Session 1
[✓] 1  Understand the person & task      ██████████
[✓] 2  Define needs & requirements       ██████████
[▶] 3  Explore existing solutions        ░░░░░░░░░░
[ ] 4  Generate ideas                    ░░░░░░░░░░
...
Overall: ██░░░░░░░░ 20%   Next step: check ready-made options
```

## 3. Cheapest first

> **AI [PM]:** Before building anything, let's see what already exists, from cheapest up:
> 1. **No cost:** a closed hardcover book on the table, with cards slipped between the cover and the pages.
> 2. **Store-bought:** playing-card holders are sold at game and toy stores. Search "playing card holder". They're often inexpensive, but check that the slots aren't too tight.
> 3. **Free designs:** many 3D-printable card holders are shared online. Search "3D printed card holder accessible".
>
> **[Council] Verdict: GO.** Try option 1 tonight, since it costs nothing. It will show us whether a slot design works for Sam's hands before anyone spends money.

Sam tries the book. The slot idea works, but the cover is too stiff, and the cards are hard to slide out.

## 4. Ideas and choosing one

Together they list ideas: a scrub brush turned bristles-up, a wooden block with a saw cut, a foam pool noodle with a slit, and a 3D-printed curved holder with wide slots. Sam's school has a 3D printer, and his teacher has offered to help.

They score each idea against Sam's priorities, with "slides easily" counting most. The 3D-printed holder wins. The pool noodle comes second as the cheap backup.

> **[Council] Verdict: GO WITH CHANGES**
> ✓ Meets R1–R6 on paper. Estimated $0–5 in plastic at school.
> ! Slots that are too narrow are the main risk. Make them wider than a card's thickness and test.
> ! Confidence: "worth testing". Unproven with Sam's hands.
> → First, cut a slit in a pool noodle (about $3) and see if the curve and angle feel right before printing.

## 5. Tricky software, one step at a time

The teacher has never used the school's slicer, the program that turns a 3D model into printer instructions.

> **AI [Systems]:** Here are the settings we need. Which of these can you already find? Tell me any you can't.

```
SLICER CHECKLIST: Round 1 of 1                  0/4 done
[ ] 1 Layer height ...... 0.2 mm   (fast, smooth enough)
[ ] 2 Infill ............ 20%      (it only holds cards)
[ ] 3 Supports .......... off      (flat base, no overhangs)
[ ] 4 Filament colour ... blue     (Sam's request, R4)
```

> **Teacher:** I found 1 and 4, but I can't see infill or supports anywhere.
>
> **AI [Systems]:** Those are often hidden in a simpler view. Look at the top of the settings panel on the right. Do you see a switch that says something like "Recommended" or "Basic"? Switch it to "Custom" or "Advanced". You should now see a much longer list.
>
> **Teacher:** Got it.
>
> **AI [Systems]:** Now click in the search box at the top of that list and type "infill". Set it to 20%.

```
SLICER CHECKLIST: Round 1 of 1                  3/4 done
[✓] 1 Layer height ...... 0.2 mm
[✓] 2 Infill ............ 20%
[ ] 3 Supports .......... off
[✓] 4 Filament colour ... blue
```

Same pattern for the last one, then a final check of the preview before printing.

## 6. Testing with the real user

At the next game night Sam uses the holder for a full game of Uno. He can slide cards in and out on his own, and nobody can see his hand. One problem: the holder slides on the smooth table when he pushes a card in.

> **AI [Systems]:** R1, R2, R3, R4 ✓. R6 isn't met. A simple fix: stick rubber furniture pads under the base. That changes one thing, and then we test again.

The pads work. Every need is now met in a real game.

## 7. Hand-off

The AI writes a short summary for the family: what the holder is, how to use and clean it, signs of wear (cracks at the slot edges), the print settings so the teacher can print a spare, and who to contact if Sam's needs change. It also suggests sharing the design (without personal details) so other families can use it.

> **[Council] Verdict: GO.** Tested by Sam, at the real table, in a real game. Project complete.

---

**Total cost:** about $5. **Total time:** three short sessions over two weeks.
**What made it work:** Sam's own priorities, cheapest options first, a cardboard-level test before printing, and one change at a time.

[← Back to the README](README.md)
