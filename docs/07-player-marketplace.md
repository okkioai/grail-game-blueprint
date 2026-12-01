# Player marketplace

[← Blueprint index](../README.md)

## Marketplace model

The peer-to-peer marketplace is **offer driven**.

The server maintains one shared Marketplace. The server also maintains shared supply from clearly labeled simulated sellers. Simulated sellers respond to offers through the server. Each eligible owned watch is listed automatically and is discoverable in Browse by other players while visible. A player manages their own eligible watches only in Sell. Each seller has a public Marketplace handle and avatar, independent of their sign-in identity.

A buyer selects a specific watch instance in Browse and sends a Cash offer to its owner.

## Why offers come first

Traditional listings require every seller to price and publish every watch. GRAIL instead treats ownership as latent supply and lets demand activate it.

This supports the dealer fantasy:

- Buyers can hunt for a specific watch.
- Owners can receive unexpected opportunities.
- Eligible watches remain potentially liquid without constant listing management.
- The market feels connected even with a focused launch catalog.

## Offer target

Each offer identifies one selected watch instance and a Cash amount. The selected listing shows the model, condition, completeness, and configuration.

## Buyer flow

1. Open **Browse** in the Marketplace and select a watch.
2. Open the selected watch’s details and choose **Make an offer** to open that listing’s dedicated offer screen.
3. Review the model or family, condition, completeness, and configuration taken from that watch.
4. Enter the Cash offer. Use the conversation to send messages to the seller.
5. Review the number of active offer slots and the reserved-Cash rule.
6. Post the offer.
7. Cash becomes reserved while the offer remains active.
8. Wait for the selected watch’s owner to accept, or manage the offer under the final cancellation rules.

The Offers tab is the single place to review and manage sent and received offers in one list, newest first. It opens with both directions visible. Players can filter by Buying, Selling, or a specific watch instance. A buyer must select a watch before making an offer. Only the selected watch can fulfill the offer.

## Seller flow

1. **Sell** shows every eligible watch the player owns and provides visibility and asking-price controls. Review received offers in **Offers**, where the Selling and specific-watch filters narrow the list.
2. The selected watch’s owner receives a notification with the watch and Cash amount.
3. The owner explicitly accepts or ignores the offer. An offer that meets an asking price still requires seller acceptance.
4. The first valid transaction for the watch wins. The watch transfers immediately, and the seller’s proceeds follow bank clearance rules.
5. Any other active offers for that watch close and their reserved Cash is released.

## Automatic discoverability

### Confirmed rule

Every eligible player-owned watch is discoverable by default.

Watches supplied as specific story instances stay out of the player marketplace. This includes Fresh Mike’s starter gift, Mike’s mission-only dealer offer, and the mission-only auction lot. These watches stay in Watch Box and can still be sold to dealers. Ordinary copies of the same models remain eligible, including watches acquired through normal stock or Marketplace Browse to satisfy a mission objective. Existing pending marketplace offers for excluded watches close and release reserved Cash.

Browse draws from the shared server inventory and excludes the viewer’s own watches. The Marketplace displays only the seller’s public handle and avatar. Browse shows the first 20 matching watches and adds up to 20 more with each **See more** action. Returning from a listing restores the search, loaded results, and scroll position.

Owners can hide an individual watch from Marketplace discovery to stop new offers. Hidden watches stay visible to their owner in Sell and can be made discoverable again. Existing offers are still available to review until resolved or expired.

On acquisition the server sets the asking price to the watch's estimated market value. This price stays fixed until the owner edits it. Hiding or relisting a watch preserves its price. The asking price signals the owner’s preference to buyers.

## Cash reservation

When an offer is posted, its full Cash value is reserved. That commitment reduces Available Cash and cannot be used to buy another watch or fund another offer.

Reservation prevents a buyer from posting more commitments than they can honor. Reserved Cash reduces other buying power while the offer is active.

The global interface shows only Cash and Available Cash. Cash remains the total; Available Cash falls when an offer reserves funds. Each active offer shows its own committed amount so the player can understand the difference without introducing a third balance.

## Player messages

**Messages** opens from an icon in the Room's top-left navigation slot. A yellow dot appears on the icon while any player conversation has unread messages. Each pair of players shares one private conversation, which either can start from the other's public profile or an offer. Messages can continue independently of any offer. Pressing and holding a chat message opens an emoji picker. Each participant can add one reaction per message, replace it, or remove it. Both participants can see the reactions on the message.

The conversation timeline shows compact offer and counteroffer cards with the exact watch thumbnail, name, and price. The recipient uses Accept in the card or opens the counteroffer price field directly inside it. Player messages appear as separate chat bubbles in the conversation. The latest active proposal can be accepted or countered by its recipient directly from its card. A buyer’s counter replaces the current Cash commitment atomically, keeps the original expiry, and preserves both proposals in the conversation. Tapping an incoming message or offer push opens the related conversation. Offer alerts open Offers when the counterparty cannot chat. Closing an offer leaves its record in the conversation and does not close the chat.

The inbox shows unread message counts by conversation. A player's profile opens message settings for blocking the player or reporting a received message. The server limits first contacts and restricts message access to the two participants.

## Offer capacity

### Confirmed rule

The player begins with **three free active offer slots**. Gold permanently unlocks more capacity.

Gold purchases the ability to pursue more opportunities in parallel. It does not improve an offer's Cash value or priority.

The number of slots added by each Gold purchase and the capacity ceiling remain tuning decisions.

## Matching rules

Acceptance must transfer the exact watch instance identified by the offer.

The system should revalidate:

- The seller still owns the watch.
- The watch has not been sold to a dealer.
- The watch state still matches the criteria.
- The buyer's Cash remains reserved.
- The offer is still active.
- The accepting owner is the first valid acceptance.

This prevents double sales and stale notifications.

## Notification design

The owner notification needs to answer:

- Which of my watches is wanted?
- How much Cash is being offered?
- How does that compare with my acquisition cost or current alternatives?
- Is there an expiry?
- Can another buyer acquire this watch first?
- What happens immediately if I accept?

It should be possible to make the decision quickly without navigating through several unrelated screens.

## Marketplace safeguards

The MVP specification still needs rules for:

- Offer duration.
- Buyer cancellation.
- Cash release timing.
- Minimum and maximum price bounds.
- Repeated offer spam.
- Self-dealing and coordinated manipulation.
- Multi-account abuse.
- Notification expiration.
- Watch-state changes after matching.
- Conflict handling when two transactions target the same watch.

The server must be authoritative for acceptance and transfer. The first valid transaction wins.

A completed watch sale uses the same two-beat **Watch Sold** result as a dealer sale: **Deal sealed!** with exact Cash proceeds and yellow confetti, followed by the animated Reputation result. It appears only after authoritative acceptance and returns the player to Marketplace Offers when complete.

## Relationship to dealer selling

The two exits should have different strengths:

| Dealer sale | Marketplace sale |
|---|---|
| Immediate and dependable offer | Potentially stronger price |
| Every dealer buys every watch | Requires a matching active buyer |
| Specialty changes the offer | The selected watch instance determines eligibility |
| Known exit before the sale | May require waiting for a matching buyer |

This gives the owner a real decision between speed and expected return.

## Gold boundary

Gold permanently unlocks more active offer slots. Gold never:

- Replaces the Cash offer.
- Forces an owner to accept.
- Improves matching priority.
- Purchases the watch directly.
- Converts into reserved Cash.

## Wireframe implications

The marketplace needs these core views:

1. **Offer creation from a selected watch:** watch details, Cash amount, and capacity.
2. **Offers:** one list for buying and selling, with direction and watch filters and management actions for both directions. Each buying offer shows its own Cash commitment. Messages appear as separate chat bubbles. The offer creation screen shows slot usage and explains the Cash reservation.
3. **Sell:** all eligible owned watches, discoverability, and editable asking prices.
4. **Seller notification:** targeted watch, offer value, and accept/ignore decision.

Empty, full-capacity, insufficient-Available-Cash, expired, and already-accepted states must be designed deliberately.

## Open tuning

- Offer duration and cancellation timing.
- Whether buyers can edit an offer.
- Number of permanent slots added per Gold purchase and the maximum capacity.
- Gold cost for capacity.
- Price bounds and abuse controls.
- Fees, if any.
- How market activity contributes Reputation.

