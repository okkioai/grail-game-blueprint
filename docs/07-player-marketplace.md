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
4. Enter the Cash offer.
5. Review the number of active offer slots and the reserved-Cash rule.
6. Post the offer.
7. Cash becomes reserved while the offer remains active.
8. Wait for the selected watch’s owner to accept or send a counteroffer, or manage the offer under the cancellation rules.
9. If a counteroffer arrives, review the seller’s price and message in **Offers**. Explicitly accept the revised price to buy the watch, or decline and release the original reservation.

The Offers tab manages existing offers. A buyer must select a watch before making an offer. Only the selected watch can fulfill the offer.

## Seller flow

1. **Sell** shows every eligible watch the player owns, with any existing buyer offers grouped under the targeted watch.
2. The selected watch’s owner receives a notification with the watch and Cash amount.
3. The owner explicitly accepts the offer, sends one counteroffer with a Cash price and a short private message, or leaves the offer unanswered. An offer that meets an asking price still requires seller consent.
4. A counteroffer records seller consent at the revised price and replaces acceptance of the original price for that offer. The buyer receives a notification. The counteroffer uses the original expiry, and the asking price on the listing stays unchanged.
5. The first valid transaction for the watch wins. The watch transfers immediately, and the seller’s proceeds follow bank clearance rules.
6. Any other active offers for that watch close and their reserved Cash is released.

## Automatic discoverability

### Confirmed rule

Every eligible player-owned watch is discoverable by default.

Watches supplied as specific story instances stay out of the player marketplace. This includes Fresh Mike’s starter gift, Mike’s mission-only dealer offer, and the mission-only auction lot. These watches stay in Watch Box and can still be sold to dealers. Ordinary copies of the same models remain eligible, including watches acquired through normal stock or Marketplace Browse to satisfy a mission objective. Existing pending marketplace offers for excluded watches close and release reserved Cash.

Browse draws from the shared server inventory and excludes the viewer’s own watches. The Marketplace displays only the seller’s public handle and avatar. Browse shows the first 20 matching watches and adds up to 20 more with each **See more** action. Returning from a listing restores the search, loaded results, and scroll position.

Owners can hide an individual watch from Marketplace discovery to stop new offers. Hidden watches stay visible to their owner in Sell and can be made discoverable again. Existing offers are still available to review until resolved or expired.

On acquisition the server sets the asking price to the watch's estimated market value. This price stays fixed until the owner edits it. Hiding or relisting a watch preserves its price. The asking price signals the owner’s preference to buyers.

## Cash reservation

When an offer is posted, its full Cash value is reserved. That commitment reduces Available Cash and cannot be used to buy another watch or fund another offer.

Reservation prevents a buyer from posting more commitments than they can honor. Reserved Cash reduces other buying power while the offer is active. A seller counteroffer keeps the original reservation and slot. On buyer acceptance, the server checks that the original reservation plus Available Cash covers the revised price, then settles at the revised price. Declining or expiring releases the original reservation.

The global interface shows only Cash and Available Cash. Cash remains the total; Available Cash falls when an offer reserves funds. Each active offer shows its own committed amount so the player can understand the difference without introducing a third balance.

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
- This is the first valid acceptance. The owner can accept an original buyer offer, and only the buyer can accept their seller’s counteroffer.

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
2. **Active offers:** reserved Cash, match status, management actions, and any seller counteroffer with its price, message, and accept or decline actions.
3. **Sell:** all eligible owned watches, discoverability, editable asking price, and grouped buyer offers with actions to accept or send a counteroffer.
4. **Seller notification:** targeted watch, offer value, and access to the offer actions in Sell.

Empty, full-capacity, insufficient-Available-Cash, expired, and already-accepted states must be designed deliberately.

## Open tuning

- Offer duration and cancellation timing.
- Whether buyers can edit an offer.
- Number of permanent slots added per Gold purchase and the maximum capacity.
- Gold cost for capacity.
- Price bounds and abuse controls.
- Fees, if any.
- How market activity contributes Reputation.

