# Street dealers and watch discovery

[← Blueprint index](../README.md)

## System role

Street dealers are the main repeatable activity in GRAIL. They give the market a human face and provide the most direct path from seeing a watch to negotiating and buying it.

Each dealer is a persistent named character with a backstory, visual identity, specialty, and recognizable commercial behavior. The player should gradually learn how different dealers price, argue, and buy.

## Confirmed New York dealer: Benny “Two-Tone” Adler

Benny is a 65-year-old Jewish immigrant and former lockpicker who found his second trade in watches. He is a formidable mental mathematician, protects every dollar of margin, takes no nonsense, and has a short temper when somebody wastes his time or tries to bluff him.

His humor is dry, argumentative, self-aware, and rooted in a Jewish comedic sensibility that punctures pretension and turns complaints into punchlines. Write him as a specific person, never as an accent or cultural caricature. Avoid decorative Yiddish, religious jokes, and stereotypes about Jewish people and money. His financial skill comes from his personal history and years of dealing.

In negotiation, Benny should:

- Catch weak arithmetic immediately.
- Respect a player who did the homework, even while complaining about conceding.
- Use short jokes and irritated asides rather than long speeches.
- Escalate quickly when the player makes a lazy argument or pushes too far.
- Remain commercially legible: personality must never obscure the watch fact or price claim being tested.

## Dealer stock

For signed-in play the server issues the dealer assortment and prices each Game Day. Sold slots stay empty across devices until refresh. Keep haggle timing and animation on the device. Validate settlement against the dealer offer on the server.

### Confirmed rule

A dealer shows **up to ten watches** at a time. The selection changes over time and refreshes through the Game Day system.

“Up to ten” allows a dealer to feel temporarily scarce or selective without making the storefront appear broken. The exact count may change from one refresh to another.

### New York stock preferences

Mike and Benny only stock regular models they would buy under their normal preferences, including Benny’s high-value exception. Temporary buyback refusals and the gifted starter exception do not affect the model pool. Keep scripted offers and already issued daily boards intact. Apply preferences to newly generated assortments.

**Playtest mix** — Target four favorites, two liked models and four flexible slots drawn from all eligible models. Prefer distinct models, filling shortages from the same dealer’s eligible pool. Keep the flexible slots’ bargaining bonus and the overall 15% below-market target. Leave a dealer empty if no models qualify.

### Stock should communicate character

Dealer inventory should not feel like a random draw from a global table. A dealer's specialty can influence:

- Watch families that appear more often.
- Typical price range.
- Average condition or completeness.
- Tolerance for unusual configurations.
- Opening sale prices.
- Purchase offers when the player sells.

The specialty makes character knowledge commercially useful.

## Dealer storefront flow

1. The player selects a dealer in the current location.
2. The dealer appears with a short line of dialogue and a visible specialty.
3. Up to ten available watches are shown with enough information to compare them.
4. The player selects a watch.
5. The watch fact sheet opens.
6. The player chooses to negotiate, leave, or open **Sell**.
7. From **Sell**, the player can select an eligible owned watch to sell.

The storefront should also display when stock will refresh, but the timer should not dominate the interaction.

## Watch fact sheet

### Confirmed rule

Inspection is informational, not a ritual. The first watch screen presents the watch and every fact currently known about it. The player is not required to tap several arbitrary hotspots before the game reveals basic information.

### Required information

At minimum, the fact sheet should show:

- Watch family or model.
- A strong watch image.
- Condition tier and relevant wear.
- Completeness, such as box and papers.
- One major configuration, where applicable.
- Dealer asking price.
- Player's available Cash.
- Every fact that may become a negotiation rebuttal.
- Inventory capacity or a warning when the watch box is full.

A projected resale range may be shown if testing supports it. If used, it must be communicated as an estimate rather than a guaranteed sale price.

## Opportunity evaluation

Before negotiation, the player should be able to answer:

- What exactly is being offered?
- What does the dealer want?
- What weakens or strengthens the price?
- Can I afford it?
- Do I have room for it?
- What might my exit be?

The game may withhold advanced or uncertain information in later versions, but the MVP should not hide knowledge required to identify the correct response in the negotiation.

## Buying from a dealer

1. Review the watch and known facts.
2. Choose **Buy** at the displayed asking price to go straight to the Cash purchase in step 6, or **Negotiate** to continue below.
3. Respond to the dealer's price claim.
4. Improve the price if the rebuttal and pressure action succeed.
5. Accept the current price, continue, or leave.
6. Confirm the Cash purchase.
7. Move the watch into an available inventory slot.
8. Award Reputation for the meaningful transaction.

If inventory is full, the game should stop the final purchase before Cash moves and explain valid next steps.

## Selling to a dealer

### Confirmed rule

Dealers only bid on watches that fit their interests. Every tradable model must have at least one buyer in New York. On a mismatch keep the watch card free of dialogue, referral links and prices. For both a specialty mismatch and a same-day buyback, show the current dealer’s reply in the shared shop speech bubble over their portrait, staying on Sell. Mention Benny as plain text only. When Benny refers to an eligible Mike, choosing Visit Mike opens Mike’s Sell view with the referred watch first. Show haggle help in the minigame only. Check eligibility again at settlement. Existing tutorial reservations still apply.

**Same-day buybacks** — A dealer refuses to buy back the exact watch they sold that player during the current shared Game Day. Say “Didn’t I just sell this to you? No thanks.” Another copy of the model remains eligible. Refer only to a willing buyer. If the other dealer does not buy this type, show only the refusal without revealing the reset time. At the shared refresh, ordinary preferences apply again. This temporary wait is the exception to immediate dealer liquidity.

**New York buying interests** — Mike specializes in divers, pilot watches and field watches. Benny specializes in dress, luxury and expensive watches. Preserve guided sales, including Benny taking the gifted starter and the mission Épure and Mike buying the requested Aquamariner.

**Playtest assumptions** — Mike favors Dive, Aviation, Military and Expedition and accepts Sport, Chronograph, Travel, Space and Technology. Benny favors Dress, Classic, Prestige and Design and accepts Everyday and unclassified models. At 15,000 Cash or more in base catalog value Benny also favors any model, even if Mike buys it too. Use 94% of market value for favorites and 88% for other accepted categories. Preserve Benny’s starter opening at 82% and fixed story prices. Show High Demand and a short reaction for favorites.

### Selling flow

**Current playtest (PRO-453)** — Outside the guided first haggle and fixed payouts, show the opening price, known acquisition cost and projected gain or loss. **Accept** settles at that price, **Reject** keeps the watch, and **Haggle** starts the existing dealer-first standoff for the case step below.

1. Select an owned watch from an opened dealer's **Sell** view.
2. Review the dealer's opening Cash offer and the reason for it.
3. Accept the opening offer, keep the watch, or choose **Make your case**.
4. If making a case, select one favorable known fact from three commercially plausible responses.
5. The dealer returns one final offer. A strong, directly relevant fact may improve it; a weak or misdirected case may leave it unchanged.
6. Accept the final offer or keep the watch.
7. On acceptance, transfer the watch, increase Cash, free the slot, and earn Reputation. The proceeds increase Available Cash immediately.

Dealer sales do not use the buying negotiation's pressure meter, patience meter, player-set opening ask, repeated rounds, or manual concessions. Selling to a dealer should be faster and more reliable than waiting for a player buyer. The likely tradeoff is a lower return.

The server deal ledger is authoritative for settlement. Accepting a dealer offer sends one authenticated, idempotent settlement command; the server records the deal before the client removes the watch or mirrors the Cash result. Mission progress, notifications, and later analytics derive from that persisted server deal, not from a browser-local transaction record. Any legacy prototype migration must be an explicit one-time server operation; the client must never replay its local transaction history during startup. Retrying an already-recorded deal returns the current progression snapshot without applying that historical deal to a reset or newly selected mission.

After a successful settlement, the player enters a two-beat **Watch Sold** celebration before returning to the dealer's Sell view. The first beat says **Deal sealed!**, puts the exact server-recorded Cash proceeds at the center of the screen, and uses the standard yellow deal confetti. **Next** advances to the animated Reputation result, using the Reputation earned by that same settlement. The sale celebration never runs before the authoritative settlement succeeds and retries must not replay rewards.

## Dealer character model

Each dealer needs a concise content profile:

- **Name and visual hook.** Immediately recognizable in a small mobile portrait.
- **Backstory.** Why this person is in this market.
- **Specialty.** The watches they understand and value most.
- **Voice.** Sentence length, confidence, humor, and vocabulary.
- **Pricing behavior.** Aggressive, fair, erratic, or relationship-oriented.
- **Patience profile.** How many rounds they tolerate and how they react near the end.
- **Preferred arguments.** The facts they use to defend a price.
- **Buying behavior.** How specialty influences offers for the player's watches.

Backstory should emerge through short repeated interactions, not long exposition before the player can deal.

## Edge states

The dealer experience must handle:

- No affordable watches.
- A watch box with no open slot.
- Dealer stock that has refreshed while the screen is open.
- Insufficient Cash after another offer reserves funds.
- A watch that the player already owns in another configuration.
- Leaving negotiation without buying.
- Returning after the dealer has given a final price.

## Wireframe implications

The storefront lets the player compare watches. The fact sheet focuses on one watch.

Dealer portrait, stock, specialty, and refresh time should be visible without competing with the watch itself. On the fact sheet, the primary action is **Negotiate** and the secondary action is **Leave**.

## Open tuning

- Number of dealers per location.
- Exact stock refresh behavior.
- Price spread by dealer personality.
- How well the New York playtest rates transfer to future cities.
- Whether relationship memory affects prices in the MVP.
- Whether projected resale ranges appear at launch.

