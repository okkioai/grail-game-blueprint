# Wireframe plan

[← Blueprint index](../README.md)

## Purpose

The first wireframe pass should test information hierarchy, player decisions, and thumb-friendly interaction. It does not need final illustration or surface polish.

Wireframes should be inserted into the relevant system documents as they are approved. Source and export files should also live under [`docs/images/`](images/README.md) using the naming convention described there.

## Approved visual-design rollout

The implementation may advance approved Figma-designed routes beyond wireframe fidelity without implying that unresolved rules or tuning have been decided.

- Finished Figma screens establish the shared dark exchange aesthetic, typography, spacing, surfaces, yellow action accent, watch presentation, dealer presentation, and floating five-item navigation.
- Routes without a finished design adopt the shared shell and tokens while retaining their functional wireframe layouts and clearly labeled placeholder art.
- Current blueprint behavior takes precedence when a design mockup shows older copy, navigation, currency, or transaction behavior.
- Exact approved project assets should be exported from Figma. Missing watch/location art may use the closest approved watch/location image temporarily; missing character art remains a labeled styled placeholder and must not reuse another character.
- The activity feed lives inside **Your room**. The persistent dock labels are Room, Streets, Market, Watch box, and Chat. Career opens from the compact career summary on Home and returns to Home with Back. Chat opens the existing private-message inbox; individual conversations retain their contextual Back action. Store access follows the current playtest monetization decision.
- A completed dealer purchase goes directly to a visible **Deal sealed / It’s yours** result with the settled price, savings, remaining Cash, and watch-box occupancy.
- The rollout does not add a fake operating-system status bar and does not change economy, negotiation, progression, auction, or marketplace rules.

## WF-01 — Your room and activity feed

**Purpose:** Give the player a compact career summary and one concise view of current missions and actionable updates.

**Required elements:**

- Cash, Available Cash, Gold, and the game clock in the persistent top bar.
- Live player identity, Reputation, rank, progress to the next rank, and a Career entry above updates. The Room career summary shows the player's global Leaderboard position and a right arrow in a tappable row. After a purchase or sale, finish counting Reputation before revealing any improvement in Leaderboard position with a confetti burst. Skip the extra celebration if the position is unchanged. Reduced motion shows final values immediately. Career retains its yellow Leaderboard button. Back returns to the screen that opened the leaderboard.
- At each shared grant boundary (00:00, 06:00, 12:00 and 18:00 UTC), the current claimable Cash grant replaces the last one and stays first in Updates, with a Dialed in Play button and no gift icon.
- Dialed in results show Summary and Home. Show Try again after the first and second games only. After the third game, omit Try again. Home collects the grant’s single payout for the current result. Starting a retry discards the earlier result immediately. The Leave prompt warns that leaving during play pays $0.
- A **See more** link beside Next step reopens the active dealer instructions in a sheet with the current objective. Preserve the original message control on message steps.
- One concise current mission direction with essential watch requirements and a direct primary action. Completed steps and repeated mission labels do not clutter Home.
- Unread private-message previews and incoming offers use compact rows in reverse chronological order. Show only authoritative data; do not insert demo messages, money, or clearance timers.
- Dismiss individual feed cards and completed-mission cards by swiping horizontally or using their dismiss button. Dismissing a completed-mission card preserves the recorded mission completion.
- Event time without exposing real-world clock time.
- Persistent bottom navigation to Room, Streets, Market, Watch box, and Chat.
- Root Chat inbox retains the dock and unread indicator. Conversations keep Back to their originating context. Career opens from Home and uses Back to Home.
- Home always shows the current collection count and estimated collection value. After actionable updates, show a horizontally scrollable row titled **New drops** with up to three available Marketplace listings. Prioritize recent model releases as described in chapter 07. Use the approved brand logos, watch image, asking price, condition, completeness, and seller. Partial next-card visibility and a page control support browsing; no autoplay. Listing details return to Home when opened here. Respect the existing Marketplace story unlock. Empty markets do not show invented stock.
- Gold-store entry from the Gold balance.
- Watch Box remains directly accessible in the dock.
- Store entry from the room.

**States:** Empty feed, a new Game Day, a Cash grant ready to claim, and a buyer offer on a watch the player owns. Cash grant and offer notices link directly to claiming the grant or viewing incoming offers. They clear when the associated action is no longer available. Dismissing the card leaves a compact Claim button beside Updates. Career has no grant controls. A dismissed buyer offer remains accessible from Marketplace Sell. Player actions and their outcomes do not add feed items.

## WF-02 — Location and dealer selection

**Purpose:** Show the player's markets and persistent characters.

**Required elements:**

- Location list or map. On the Bronx map, display the live, shared Grail Time clock to the right of The Bronx on the same line, separate from Available Cash. Use compact 12-hour time such as 12:34AM and the existing three-hour Game Day. Use dawn, daylight, dusk and night artwork synchronized to that clock. Keep destinations, title and controls fixed. Preview changeovers are 5 AM, 8 AM, 5 PM and 8 PM in game time. These visual changes do not affect market or mission rules.
- Reputation requirement.
- Permanent-open state.
- Dealer portraits and specialties.
- Stock refresh timer.

**States:** Visible with no progress, partially progressed, required mission completed, opened, and return to earlier location.

## WF-03 — Dealer storefront

**Purpose:** Browse up to ten rotating watches while understanding the dealer.

**Required elements:**

- Dealer portrait, name, and dialogue.
- Specialty and patience tendency.
- Watch grid or carousel.
- Asking prices.
- Refresh timer.
- Buy and sell entry points.

**States:** Fresh stock, previously viewed stock, no affordable option, fewer than ten watches, and full inventory.

## WF-04 — Watch fact sheet

**Purpose:** Present the watch and known commercial facts without an inspection ritual.

**Required elements:**

- Large watch image.
- Family/model.
- Condition.
- Completeness.
- Major configuration.
- Asking price.
- Available Cash.
- Known facts.
- Inventory warning.
- Buy at the displayed asking price, negotiate, or leave using back navigation.

**States:** Normal, insufficient Cash, full inventory, and incomplete information if later used.

## WF-05 — Buying negotiation

**Purpose:** Represent the complete Read → Rebut → Press → Decide cycle.

**Required elements:**

- Dealer claim.
- Three rebuttals.
- Known-fact references.
- Press-and-hold meter.
- Current price.
- Dealer patience.
- Buy, continue, and walk away.

**States:** Choosing rebuttal, correct response, incorrect response, pressing, improved price, low patience, final price, accepted deal, and walk-away.

Show the perfect-round bonus in the existing round feedback when earned. Explain the increasing player limits, shrinking dealer moves and protected final advantage in Haggle help for purchases and sales.

## WF-06 — Sell to dealer

- Mark favorites High Demand in the watch box, give a brief dealer reaction at opening, and show one combined price roll and margin update after the third tap of each player turn. Show the negotiated price unchanged before the optional toss.

**Purpose:** Provide a fast, dependable exit from an owned watch.

**Required elements:**

- Selected watch.
- Acquisition cost.
- Dealer specialty fit.
- Opening Cash offer with projected profit or loss when cost is known. Regular playtest sales show Accept, Reject and Haggle before the standoff.
- Value-supporting facts.
- Selling pressure control.
- Accept and leave actions.
- Sale price and updated Available Cash.

**States:** Specialist offer, standard offer, shop speech bubble on Sell for mismatches and buybacks with plain text for Benny and an optional inline Visit Mike action, haggle help inside the minigame only, refusal without timing information if neither can buy, improved offer, final offer, sold, and declined.

## WF-07 — Auction

**Purpose:** Keep lot quality, bid escalation, and margin readable at the same time.

**Required elements:**

- Lot image and facts.
- Entry allowance or Gold cost.
- Current bid.
- Next increment.
- Available Cash.
- Projected resale range and margin.
- NPC bidder presence.
- Bid and drop-out actions.

**States:** Preview, active bidding, leading, outbid, thin-margin warning, win, drop-out, no free entries, and insufficient Cash.

## Marketplace Sell

**Purpose:** Review eligible trading inventory, move watches to Personal Collection, edit asking prices, and respond to buyer offers.

**Required information:** Watch, estimated market range, visibility, server-set editable asking price, and buyer offers grouped under the watch. Browse shows other sellers’ watches from the shared Marketplace with their public handle and avatar. Show a steady green dot at the right of the seller row in Browse. Use the same dot for active sellers in listing details and profiles and active buyers on incoming offers. Leave it out for inactive players. Simulated sellers use the same layout with each character’s personal name and circular avatar across listings, seller profiles and chat. In a player’s public profile, place a compact Wearing row beneath Reputation when a watch is worn. Show its thumbnail, brand and model without a price label. Keep it out of the grid below to avoid duplicates.

**States:** Open to offers, moved to Personal Collection, no offers, and offer ready for explicit seller acceptance.

## WF-08 — Marketplace offer creation

**Purpose:** Make a Cash offer on one watch instance selected in Marketplace Browse using its dedicated offer screen.

**Required elements:**

- Selected watch’s model or family, condition, completeness, and major configuration.
- Cash offer.
- Reserved-Cash explanation.
- Active slot count.
- Post action.

**States:** Valid offer, insufficient Cash, no free slot, Gold expansion prompt, and posted offer.

## WF-09 — Active marketplace offers

**Purpose:** Show ongoing demand and the cost of reserved Cash.

**Required elements:**

- Offer criteria.
- Cash reserved per offer.
- Match/activity state.
- Duration or expiry.
- Management action under final cancellation rules.

**States:** Waiting, match found, completed, expired, cancelled, and capacity full.

## WF-10 — Seller offer notification

**Purpose:** Let an owner understand and accept a matching offer quickly.

**Required elements:**

- Targeted owned watch.
- Offered Cash.
- Acquisition cost or alternative-value context.
- First-acceptance warning.
- Accept and ignore.
- Updated Available Cash after a successful transfer.

When a player shares their own listing with a shop, keep the conversation open. Show any new bid as a standard offer card in that thread. A pass is conversational. Reuse existing live cards on repeat shares.

**States:** New offer, multiple eligible watches, already accepted elsewhere, successful transfer, stale watch state, and expired offer.

## WF-11 — Watch box

**Purpose:** Make inventory pressure and every watch's commercial state easy to scan.

**Required elements:**

- Inventory and Album views under the unchanged Watch Box title.
- Five starting inventory slots and two gold Personal Collection slots directly below the regular inventory grid. Show occupancy and use gold for empty and occupied slots. Show a small Wearing label on the left gold card itself. Place the Wear button in the other personal watch’s Overview. Switching watches exchanges their slots.
- An Album card for every catalog model, arranged four per row with the model name always visible.
- Album artwork absent until first ownership, then permanently revealed even after sale.
- The first tap on a revealed card lifts it into a larger centered focus state above the Album; the next tap flips it to expose concise brand and model-history notes.
- Only one card may be focused or flipped at a time; tapping outside returns it to the Album, and undiscovered model pockets do not focus or flip.
- Watch image and identity.
- Acquisition cost.
- Estimated range.
- Condition, completeness, and configuration.
- No direct dealer-sell action; selling begins by visiting a dealer and choosing Sell.
- Show the listing price, Edit and Move to Personal Collection. Show incoming offers separately. Mission watches have no listing controls. Owners see Return to Inventory. Buyers see Price on request and Ask for a price, opening a draft in Chat with the watch attached on send. For the playtest, show a swap choice for a full destination and confirm closing active offers.
- Occupied and available slots followed by an unnumbered yellow plus tile. Open an informational dialog about future slot purchases and selling to free a slot. Keep the tile out of the capacity count.

**States:** Open slot, full box, pending offer, newly acquired watch, selected watch, undiscovered Album model, newly revealed Album model, previously owned but no-longer-held model, one focused Album card, and one flipped Album card.

## WF-12 — Career and collections

**Purpose:** Show career standing, motivate watch collecting and preview the destinations ahead.

**Required elements:**

- Home-style identity, Reputation, current rank and progress to the next rank. A small circled info icon next to Current rank opens the Rep guide. Label future destinations Coming soon.
- Prominent yellow Leaderboard action using the approved shared yellow `#F4D639`.
- Eighteen set emblems with individual details. Darken unearned badges.
- During the revised opening show acquisition progress only for The Essentials. Use Mike’s message, Collection Sets and Streets to introduce the dealers, Auction House, Your Shop and Market. Show the existing dealer introduction video on the first dealer visit. After the badge reveal, Mike sends the player through Streets to Your Shop.
- Set detail shows difficulty and the one-time Rep amount below the title. Mark it earned permanently after completion, independently of current ownership. Include the award in the completion reveal. Show returning players their credited difference once.
- On first completion of The Essentials, show the badge and +500 Rep. After Nico’s sale in the revised opening, open Collection Sets and show “Choose your next set” inline above the badges. Dismiss the guidance on the first badge visit, even without a tracking change.
- Fill the emblem and progress meter from the previous count to the new count. On first completion reveal full color, then spin the badge with confetti. Reduced motion shows the final state immediately. Keep earned emblems colorful even after sales.
- Each detail: interactive badge, title, short theme description, distinct currently owned count and one card per requirement.
- Owned, To collect and Coming later states. Future models retain Grail names and neutral silhouettes until released. Related references cannot satisfy an exact model requirement.
- Before a sale or binding seller counteroffer, show one modal with each affected tracked, unearned set’s badge and name. Explain whether a copy remains. Include yellow Continue and secondary Cancel buttons. Skip the modal if no set qualifies.
- Each released watch in a set opens a compact model page with the Marketplace artwork layout, model specifications and a bottom **Find in market** action. Keep missing watches grayscale. Search only that reference and provide a route back to the same set.
- The tracked set shows “Tracking” with no removal action. Other sets offer “Track this set” to replace the selection. Tracking a set returns the player to Home and briefly highlights the newly tracked set. Respect reduced motion.
- Explain that all required models must be owned at the same time to earn the badge. Selling the last copy of a required model changes its card to To collect and reduces the current ownership count. Keep the earned emblem visible even at zero owned. For example, a player can see “Badge earned” and “2 of 3 owned” together. A revealed Album card stays revealed.
- Owned-watch inspection returns to the originating collection and restores its scroll position.
- Horizontal Home-style location gallery: The Bronx, Manhattan, Miami, Tokyo and Dubai. Show Current location on the current card and darkened locked future illustrations, with a lock, page controls and next-card preview.
- Automatic permanent city access remains controlled by the required story mission. Previewing a card never grants access.
- Back to Home with no primary dock. Cash-grant controls and legacy challenge-goal cards are absent from Career.
- Badge turning/tilting, tap to flip, momentum, keyboard access and reduced-motion behavior.

**States:** Current and locked destination previews; owned and missing current models; named future models; badge front/reverse; reduced motion. Show the earned state from the permanent award record, including after a sale. Exclude earned sets from sale warnings.

## WF-13 — Retired

## WF-14 — Retired

All confirmed sales settle immediately. Omit clearance screens, countdowns and availability messages.

## WF-15 — Gold storefront

**Purpose:** Let the player understand and purchase fixed packages of Gold without confusing Gold with Cash or watch inventory.

**Required elements:**

- Current Gold balance.
- Gold Clip at $1.99.
- Gold Roll at $4.99.
- Gold Case at $9.99.
- Gold Safe at $19.99.
- Gold Vault at $49.99.
- Exact Gold quantity in each package once tuned.
- Honest larger-package value comparison.
- Purchase confirmation and recovery for interrupted transactions.
- Link back to the Gold-funded action that opened the store, where applicable.
- Automatic Store routing when a Gold-funded action is attempted with an insufficient balance.

**States:** Normal store, purchase in progress, successful purchase, cancelled purchase, failed purchase, reconciled interrupted purchase, and unavailable regional product.

## Shop walk-away feedback

Explain the price and watch penalties in the Rep help panel. On a confirmed rejection at the counter or in Orders, show the actual Rep lost next to Walk-away. Roll the score and bar down in red, including across a rank boundary. At zero, leave the meter still. Reserve confetti for gains. With Reduce Motion enabled, show the final score immediately. Include losses in the shift total.

## Review checklist

Every wireframe review should ask:

- What is the single decision on this screen?
- Does the player have the facts required to make it?
- Are Cash, Gold, and Reputation visually distinct?
- Is the primary action reachable with one thumb?
- Can the player understand the consequence before committing?
- Are empty, failure, and stale-data states represented?
- Does the screen avoid unnecessary ritual?
- Does it remain readable on a small phone?

## Your shop

Open Your shop from the map. Show the current shift, Orders and Watch Box. Back from the counter returns to the shop. Back from the shop returns to the map.

Use the existing Watch Box automatically. Present requests in the client’s own words without marking the answer or identifying the hidden match category.

Show ten progress segments and the number of visits left. Use Start shift before the first visit, Resume shift during the shift and Shift summary after the tenth visit. Show the next Game Day on completion and let the player return to Your shop. Allow order fulfillment after closing. Update the shift summary and overview immediately. Mark same-day orders fulfilled on the original client row and show orders carried over from earlier days separately when settled after closing. Keep the visit meter at ten. Show A deal (+5%), Fair (+10%) and Full price (+15%) relative to market value.

At three open orders, disable Take order and show “Max 3 open orders” in its place. Keep Pass, watch selection and Orders available. Restore Take order as soon as fewer than three orders remain. Show the same three orders in the inbox, badge and counter after reopening the game.

After a sale, show the watch, buyer, profit and Reputation earned. The receipt shows sale price and purchase cost. Tap for details or continue to the next appointment or shift summary.

## App updates

Only require an update after the supported release is available to all affected testers. For incompatible Shop submissions, explain that the offer was not sent, offer to open TestFlight, and let players return to the rest of the game. Preserve the watch, order, visit, Cash and Reputation. Allow a separate app-wide update screen for a minimum supported build, with a TestFlight action and a retry. Both requirements start disabled. Keep earlier clients that cannot show this prompt on compatible behavior.

### Trader ratings

Show the same Rate action beside Approved on the final accepted chat card for human and NPC trades. Open a star picker with optional tags and explicit submission. Show Rated after submission. Use the same Trader rating row on both profile types. Show New trader, Building trust with a reviewer count, or stars with a count. Tap for details. Keep player Leaderboard position beside Reputation.
