# Player state and progression

[← Blueprint index](../README.md)

## Confirmed starting fantasy

The player begins as a rookie watch dealer working from a bedroom in New York City.

The room is both the first headquarters and the emotional baseline for the career. It contains the player's desk, balances, watch box, and routes into the first local opportunities. It should feel modest, personal, and plausible—not like a luxury showroom unlocked before the player has earned anything.

## Starting state

| Element | Confirmed role | Still to tune |
|---|---|---|
| Cash | Working capital for the first deals | Exact starting amount |
| Watches | One Saito Terrapin, gifted by Fresh Mike | Exact condition and completeness |
| Inventory | Five watch slots; the Terrapin occupies one | Fixed capacity |
| Reputation | Near zero | Exact initial value and first threshold |
| Gold | Optional capacity and acceleration currency | Initial grant and early reward cadence |
| Location | New York City bedroom and first local market | Exact dealer count and neighborhood presentation |

The player should have enough freedom to make a meaningful first choice, but not enough liquidity to make every early mistake irrelevant.

## Reputation

### Confirmed rule

Reputation measures current career standing. A confirmed walk-away in Your shop costs 5 Rep when the client rejects the price or 10 Rep when the watch is a poor match or violates a requirement. Apply only the wrong-watch penalty if both apply. This covers counter visits and offers on open orders.

Apply the loss once per resolved visit, down to a minimum of zero. Rank follows the current score. Previously earned badges, cleared missions and opened locations remain available. Passing, taking or letting an order expire, leaving a dealer negotiation, and unconfirmed or failed submissions cost no Rep.

### What it represents

Reputation is the market's recognition that the player is becoming a real dealer. It is not money, trust with one specific character, or a spendable token. It is the account-wide measure of career progress.

### Actions that can earn Reputation

**Confirmed 23 December 2026.** Keep existing numerical Rep. Future dealer purchases grant 20, dealer sales 30, successful haggles an additional 10, auction wins 50 and Marketplace trades 40 per party. For the haggle bonus, compare the settled price before any coin toss to the dealer’s opening quote. The player must buy below the ask or sell above the bid. Fixed payouts earn only the base reward. Existing trades are not repriced. Shop penalties are unchanged.

Career thresholds in title order from Street Hustler through Kingpin are 0, 300, 750, 1,500, 2,500, 4,000, 6,000, 8,500, 11,500, 15,000, 19,000, 24,000, 30,000, 38,000 and 50,000 Rep. Each additional 10,000 grants another Kingpin level. Recompute titles and standings from the resulting score.

Each active set pays once with its permanent badge. Apply the same rewards to previously earned badges even after sales, crediting only unpaid differences. Preserve retired Saito Starter badges without a new payout. Show the adjustment once. Keep Cash and inventory unchanged.

| Difficulty | Rep | Sets |
| --- | ---: | --- |
| Beginner | 500 | The Essentials |
| Easy | 750 | First Date, Shallow Water, After Hours, Reef Patrol, The Longpré Coast |
| Medium | 1,500 | Wedding Weekend, Secret Agent, First Paycheck, Sunday Best, The Small Seconds Club, Future Shock, Tides of Time, Portrait Mode |
| Hard | 2,500 | Space Pioneer, Class of 1970, Track Legend, Field Commander, Deep Water, Land, Sea & Air, Against the Clock, Air Patrol, Captain’s Log, Harbour Lights, The Reading Room, Red-Eye, Eastbound, Flight School, Beyond the Shelf, On Guard, The Levant, Blackwater, Tropical Waters, Undercover, The Pulse Line, Race Committee, Beyond Seconds, Passing the Baton, A Study in Épure, Golden Hour, Round Trip, Riveted, Stone & Stardust, Winter Formal, Thirty-Six, Forty-One, Skyline, Signature Series |
| Expert | 4,000 | Golden Age, Gala Invitation, Above the Clouds, Cockpit Timers, Pressure Test, The Salvage Crew, Naval Orders, Starting Grid, Photo Finish, Gold Cup, Offshore Weekend, Moonshot, Fine Lines, Outside the Lines, Ivory & Onyx, The Regent’s Table, The Royal Line, Observatory Club, Lunar Poetry |
| Legendary | 6,000 | Awards Night, Three Generations, Masterpieces, Centre Court, Around the World, The Terrace, Steel Geometry, Cracking the Code, Open Heart, Leap Year, Calendar Masters |

Other possible sources remain open. The system is expected to recognize:

- Buying a watch.
- Selling a watch.
- Completing a successful negotiation.
- Participating in or winning an auction.
- Posting or completing a marketplace offer.
- Reaching commercial milestones.
- Discovering or dealing in a watch family for the first time.

Rewards should favor meaningful outcomes over repetitive button presses. Simply opening and closing screens should never be an efficient way to progress.

### What Reputation unlocks

- Higher-value opportunities and dealers.
- Future progression features that communicate expertise and reach.

### What Reputation does not do

- It cannot be spent.
- It cannot be bought directly with Cash.
- It cannot be converted to Gold.
- A completed sale never incurs a walk-away penalty.
- It does not block return travel to an opened location.

## Home career summary

Home shows the player’s current profile, authoritative Reputation, rank, and progress to the next rank in a compact tappable card. The card opens Career; Career returns to Home with Back. The five-item dock is Room, Streets, Market, Watch box, and Chat. Chat opens the private-message inbox; each conversation retains its contextual Back action. Badges remain inside Career.

Home tracks exactly one set. “View all” opens the gallery. The set row opens its detail where the player can replace their selection. Default to The Essentials. Watch details list matching sets and identify the tracked one. During the revised onboarding, show only The Essentials in these views.

## Team Sets

Grail will launch eight Team Sets. Two players collect 10 distinct models together for each set. Both earn 8,000 Rep each and a permanent Team Set badge, regardless of how they split the 10 watches. Completing all eight awards 64,000 Rep per player.

# In scope

- Keep the existing Collection Sets page and add Solo (78) and Team (8) tabs. Show active partnerships first in the Team tab. Use only the Solo “Tracking” label beneath each active set name. Show the partner’s nickname and shared watch count on the detail page.

- All eight Team Sets use Hard difficulty. Each requires 10 distinct models rated Rare or higher with a base value of at least $20,000 each. Include at least three Epic and two Legendary models per set. Models may repeat across sets. With 68 eligible models for 80 slots, at least 12 slots will reuse models.

- Give all eight Team Set badges two interlocking gold borders, a small handshake emblem and readable TEAM SET lettering engraved into the upper rim. Keep the existing illustrated style and make the team details recognizable at gallery size.

- Search by nickname or choose from recent chats. Both lists show only nicknames and avatars. The chat invitation has two actions for the recipient, Accept and Decline. The badge links directly to the usual set details. Until acceptance, the sender cannot see the recipient’s watch ownership or combined progress, even on the sent card.

- Keep players on older builds visible in search and recent chats. If someone tries to invite one, stop the invitation and explain why to the sender only. For example, “SteelRunner’s version of Grail doesn’t support Team Sets yet. Try again after they update.” The recipient gets no invitation card or push notification.

- In the set details before accepting, the invitee can see all 10 required models, which partner owns each, which both own and which are missing. Count each model once. If one player owns three and the other owns five with one overlap, combined progress is 7/10.

- Reuse the usual Set complete celebration for each player. Credit their partner by avatar and nickname.

- Acceptance starts tracking for both players. Notify the inviter when their partner accepts, name the partner, confirm they are collecting together and link to the shared set. If acceptance completes the set immediately, combine acceptance and completion in one alert to the inviter. Either player can withdraw freely before completion, ending tracking for both.

- Blocking a partner immediately ends all unfinished Team Sets between the two players. Stop tracking those sets, free both players to invite new partners, cancel pending invitations between them and remove shared inventory access. Keep earned badges and Rep. Other partnerships are unaffected.

- Each player can have one active partner per Team Set. Accepting an invitation cancels both players’ other pending invitations for that set.

- Players can work on different Team Sets with different partners at the same time.

- Count all owned watches, including the Personal Collection. Each partner contributes at least one distinct required model. Any split that fits both inventories qualifies, including 7/3.

- Each owned watch automatically counts toward every matching active Team Set. Players never need to assign it to a partner.

- Check both inventories when the invitation is accepted. If the pair already owns all 10 distinct required models and each player contributes at least one, immediately award both players the badge and 8,000 Rep each. No new purchase is required.

- When a watch acquisition advances an active Team Set, send the partner a push notification and post a progress card in the pair’s chat.

- Warn the seller before a sale would reduce shared progress. Show the affected set and the change in count. The seller can proceed without approval. Once the sale goes through, post the change in chat only, with no push notification. Selling a spare that leaves progress unchanged does not trigger this warning or update.

- A player who earns a Team Set can never earn it again or help another player complete that same set.

Evaluate the two current inventories together after ownership changes. Count each model once and require a different slot from each player. Never award a Team Set through solo tracking. Keep solo tracking unchanged. Completion takes precedence over normal progress alerts. Leaving frees the partnership, and unblocking never restores it.

| Set | Required models |
| --- | --- |
| Below the Waterline | palermo:flotta, vallier:traverse-77, aubert-rivaz:brisant-plongee, brenwick:pelvar, crownex:aquamariner-date-41-black-gold, crownex:aquamariner-date-41-blue-gold, kingswell:crowntide, pascal-perrane:rivanel-i, palermo:guardia-flotta, palermo:alto-mare |
| Split Seconds | aubert-rivaz:relais-carbone, vallier:corniche, aubert-rivaz:brisant-93, aubert-rivaz:brisant-titane, aubert-rivaz:rempart-chrono-noir, crownex:circuit-40-black, crownex:circuit-40-panda, longpre:chronelle, vallier:compteur-44, palermo:alto-mare |
| Black Tie Only | crownex:terracrest-36-rose-diamond, palermo:levante-calendario, cerar:epure-grenat, cerar:feline-or, pascal-perrane:aurenne, crownex:1905-ivory-bracelet, crownex:1905-onyx, crownex:1905-onyx-bracelet, aubert-rivaz:rempart-mini-givre, pascal-perrane:virelle |
| Private Charter | cerar:aviateur-squelette, crownex:terracrest-40-ice, longpre:astreon, pascal-perrane:tessarive-ii, vallier:grand-large-gmt, vallier:grand-large, aubert-rivaz:rempart-mini-givre, crownex:1905-silver-mist, pascal-perrane:merival-iii, aubert-rivaz:minuit-orbite |
| The Night Workshop | vallier:tourbillon-souverain, cerar:aviateur-squelette, aubert-rivaz:oblique-60, aubert-rivaz:rempart-double-balancier, vallier:coussin-royal, vallier:decalage-21, pascal-perrane:virelle, crownex:1905-midnight, cerar:epure-grenat, crownex:1905-glacier |
| Club Champions | vallier:traverse-77, crownex:terracrest-36-rose-diamond, aubert-rivaz:rempart-72, aubert-rivaz:rempart-41, pascal-perrane:nerivon, pascal-perrane:rivanel, palermo:guardia-emblema, pascal-perrane:valcadre, vallier:traverse-or, crownex:terracrest-36-white |
| Written in the Stars | palermo:levante-calendario, vallier:tourbillon-souverain, aubert-rivaz:almanach-or, vallier:arc-lunaire, vallier:quantieme-perpetuel, crownex:1905-ivory, pascal-perrane:aurenne-ii, pascal-perrane:lignaire, aubert-rivaz:minuit-orbite, crownex:terracrest-40-rose |
| The Admiral’s Cup | palermo:flotta, vallier:corniche, pascal-perrane:talvire, aubert-rivaz:brisant-93, vallier:grand-large, vallier:grand-large-gmt, crownex:terracrest-40-white, crownex:aquamariner-date-41-blue-gold, vallier:traverse-or, palermo:guardia-emblema |

## Career badges

| Collection set | Size | Required models |
| --- | --- | --- |
| The Essentials | 3 | saito:terrapin, saito:reef, saito:metro for the revised opening. The earlier opening uses saito:reef, longpre:valcour-classique, saito:metro. |
| First Date | 3 | saito:metro, longpre:valcour-classique, longpre:bellevoile |
| Shallow Water | 4 | saito:hadal, saito:leviathan, saito:reef, saito:ronin |
| Wedding Weekend | 4 | longpre:noctelle, longpre:valcour, longpre:rivelle, cerar:epure |
| Secret Agent | 3 | saito:waypoint-gmt, sigma:tidemaster-professional, crownex:aquamariner-5513 |
| Space Pioneer | 3 | sigma:orbiter, sigma:moonrunner-professional, brenwick:orvion-24 |
| Class of 1970 | 4 | crownex:datecrest-1601, longpre:velor-68, kingswell:council, pascal-perrane:ovelin |
| Track Legend | 5 | saito:sprint, kingswell:lapcrest, kingswell:ironlap, kingswell:rallymark, crownex:circuit-screw-down |
| Field Commander | 5 | saito:summit, longpre:sentrel, kingswell:moorwatch, crownex:summit-1016, sigma:service |
| Deep Water | 5 | sigma:abyss-professional, longpre:nereval-origin, crownex:aquamariner-date-1680, brenwick:pelvar, kingswell:crowntide |
| Golden Age | 5 | pascal-perrane:orvanel, sigma:heritage, longpre:valcour-classique, longpre:bellevoile, pascal-perrane:virelle |
| Awards Night | 4 | pascal-perrane:talvire, pascal-perrane:aurenne, pascal-perrane:rivanel-i, pascal-perrane:merival-iii |
| Three Generations | 3 | pascal-perrane:merival, pascal-perrane:merival-ii, pascal-perrane:merival-iii |
| Land, Sea & Air | 3 | zephyr:circuit, palermo:abisso-gmt, rheinwerk:field-officer-20 |
| Against the Clock | 3 | zephyr:el-pulso-38, rheinwerk:estuary-chronograph, palermo:vela-rossa |
| Masterpieces | 3 | zephyr:observatory-135, rheinwerk:estuary-perpetual, palermo:levante-calendario |
| Air Patrol | 3 | longpre:aerolis, longpre:aerival, longpre:astreon |
| Captain’s Log | 4 | brenwick:skyran, brenwick:skyran-43, brenwick:aervik, cerar:aviateur |
| Centre Court | 4 | pascal-perrane:nerivon, pascal-perrane:valcadre, pascal-perrane:rivanel, pascal-perrane:rivanel-i |
| Gala Invitation | 3 | pascal-perrane:annelor, pascal-perrane:orvanel-ii, pascal-perrane:virelle |
| First Paycheck | 4 | saito:five, trevote:aulvert, sigma:harbour, sigma:railway |
| After Hours | 3 | saito:facet, saito:nocturne, saito:regent |
| Sunday Best | 4 | kingswell:courtline, longpre:clairval, longpre:clairval-heritage, longpre:elance |
| The Small Seconds Club | 3 | trevote:dorvaux-petite, sigma:regency-petite-seconde, longpre:clairval |
| Future Shock | 4 | saito:nova, trevote:alpivox, trevote:veytra-lcd, trevote:meclaire |
| Harbour Lights | 5 | sigma:harbour-atlantic, sigma:harbour-glacier, sigma:harbour-lagoon, sigma:harbour-midnight, sigma:harbour-signal |
| The Reading Room | 3 | trevote:bellorive, sigma:regency-reserve, rheinwerk:estuary-7 |
| Red-Eye | 4 | saito:ranger-gmt, kingswell:farshore, longpre:merival, crownex:gmt-captain-ii-blue-black |
| Eastbound | 4 | crownex:gmt-captain-1675, sigma:harbour-atlas, vallier:grand-large-gmt, cerar:rivet-deux-fuseaux |
| Around the World | 3 | pascal-perrane:tessarive, pascal-perrane:tessarive-ii, trevote:meridelle |
| Above the Clouds | 3 | cerar:aviateur-laque, cerar:aviateur-soleil, cerar:aviateur-squelette |
| Flight School | 4 | rheinwerk:field-officer, rheinwerk:meridian-7, sigma:flightline, zephyr:air-command |
| Cockpit Timers | 5 | brenwick:vardek, rheinwerk:night-flight, rheinwerk:twin-flight, zephyr:pinto, zephyr:prism-flyback |
| Reef Patrol | 3 | longpre:mareon, kingswell:blackreach, trevote:nerivage |
| The Longpré Coast | 3 | longpre:nereval, longpre:velor, longpre:mareon |
| Beyond the Shelf | 4 | brenwick:pelvar-42, brenwick:pelvar-heritage, kingswell:deepward, aubert-rivaz:brisant-plongee |
| Pressure Test | 4 | sigma:depthline-600, sigma:abyss-1200, sigma:depthline-6000, rheinwerk:undertow-2000 |
| The Salvage Crew | 4 | palermo:abisso-bronzo, rheinwerk:undertow-titanium, rheinwerk:undertow-twin-crown, sigma:tidemaster-bronze |
| Naval Orders | 4 | palermo:flotta, palermo:flotta-mancino, palermo:guardia-1950, palermo:guardia-flotta |
| On Guard | 4 | palermo:guardia, palermo:guardia-blu, palermo:guardia-carbonio, palermo:guardia-emblema |
| The Levant | 3 | palermo:levante, palermo:levante-california, palermo:levante-otto |
| Blackwater | 3 | crownex:aquamariner-41-black, crownex:aquamariner-date-41-black, crownex:aquamariner-date-41-black-gold |
| Tropical Waters | 3 | crownex:aquamariner-date-41-blue-gold, crownex:aquamariner-date-41-blue-two-tone, crownex:aquamariner-date-41-green |
| Tides of Time | 3 | sigma:tidemaster-date-black, sigma:tidemaster-date-blue, sigma:tidemaster-date-white |
| Undercover | 4 | sigma:tidemaster-agent, sigma:tidemaster-onyx, sigma:tidemaster-phantom, sigma:tidemaster-sixty |
| Starting Grid | 4 | trevote:motarq, trevote:ralvere, sigma:slipstream, aubert-rivaz:relais-carbone |
| Photo Finish | 4 | crownex:circuit-40-black, crownex:circuit-40-panda, zephyr:el-pulso-panda, sigma:moonrunner-contrast |
| The Pulse Line | 3 | zephyr:el-pulso, zephyr:el-pulso-fume, zephyr:el-pulso-sport |
| Race Committee | 3 | palermo:alto-mare, trevote:regavif, zephyr:harbor-timer |
| Beyond Seconds | 4 | trevote:dorvaux-echo, trevote:viracel-pulse, trevote:viracel-rs, sigma:chronograph-surveyor |
| Passing the Baton | 4 | brenwick:caldris, brenwick:caldris-42, longpre:chronelle, longpre:chronelle-ii |
| Gold Cup | 3 | vallier:compteur-44, vallier:corniche, aubert-rivaz:rempart-chrono-noir |
| Offshore Weekend | 3 | aubert-rivaz:brisant-93, aubert-rivaz:brisant-titane, aubert-rivaz:brisant-plongee |
| Moonshot | 5 | sigma:moonrunner-57, sigma:moonrunner-arctic, sigma:moonrunner-eclipse, sigma:moonrunner-pioneer, sigma:moonrunner-shadow |
| A Study in Épure | 5 | cerar:epure-grande-date, cerar:epure-grenat, cerar:epure-maillon, cerar:epure-onyx, cerar:epure-vendome |
| Fine Lines | 3 | cerar:ligne, cerar:ligne-atlantique, cerar:ligne-rosee |
| Golden Hour | 3 | cerar:feline-or, cerar:ovale-doree, cerar:virage-bicolore |
| Round Trip | 3 | cerar:orbite-acier, cerar:orbite-ardoise, cerar:virage-marine |
| Riveted | 4 | cerar:rivet-automatique, cerar:rivet-carbone, cerar:rivet-minuit, cerar:rivet-titane |
| Outside the Lines | 4 | aubert-rivaz:oblique-60, vallier:coussin-royal, vallier:decalage-21, trevote:cintreve |
| Portrait Mode | 3 | pascal-perrane:soirelle, trevote:cadrivel, cerar:epure-onyx |
| Stone & Stardust | 3 | sigma:meridian, trevote:graneve, aubert-rivaz:minuit-orbite |
| Ivory & Onyx | 4 | crownex:1905-ivory, crownex:1905-ivory-bracelet, crownex:1905-onyx, crownex:1905-onyx-bracelet |
| Winter Formal | 3 | crownex:1905-glacier, crownex:1905-midnight, crownex:1905-silver-mist |
| Thirty-Six | 4 | crownex:datecrest-36-blue-roman, crownex:datecrest-36-champagne, crownex:datecrest-36-mint, crownex:datecrest-36-silver |
| Forty-One | 4 | crownex:datecrest-41-black, crownex:datecrest-41-blue, crownex:datecrest-41-mint, crownex:datecrest-41-slate-roman |
| The Terrace | 5 | crownex:terracrest-36-rose-diamond, crownex:terracrest-36-white, crownex:terracrest-40-ice, crownex:terracrest-40-rose, crownex:terracrest-40-white |
| The Regent’s Table | 3 | crownex:regent-1803, aubert-rivaz:rempart-mini-givre, vallier:traverse-or |
| The Royal Line | 3 | aubert-rivaz:rempart-duo-29, aubert-rivaz:rempart-72, aubert-rivaz:rempart-41 |
| Steel Geometry | 4 | rheinwerk:works-1832, rheinwerk:works-aqua, trevote:veytra, vallier:traverse-77 |
| Skyline | 4 | zephyr:bastion, zephyr:bastion-skyline, vallier:grand-large, zephyr:el-caballo |
| Signature Series | 3 | vallier:ligne-pure, vallier:signature-56, vallier:signature-moderne |
| Observatory Club | 3 | sigma:meridian-observatory, rheinwerk:estuary-observatory, zephyr:observatory |
| Cracking the Code | 3 | aubert-rivaz:minuit-acier, aubert-rivaz:minuit-orbite, aubert-rivaz:minuit-supreme |
| Open Heart | 3 | aubert-rivaz:rempart-double-balancier, vallier:tourbillon-souverain, cerar:aviateur-squelette |
| Lunar Poetry | 3 | vallier:arc-lunaire, vallier:etoffe-lunaire, vallier:quantieme-perpetuel |
| Leap Year | 4 | aubert-rivaz:almanach-or, aubert-rivaz:rempart-perpetuel-bleu, rheinwerk:almanac-chrono, pascal-perrane:aurenne-ii |
| Calendar Masters | 3 | pascal-perrane:lignaire, pascal-perrane:sonverel, aubert-rivaz:minuit-supreme |

Career uses the approved Home typography, colors and surfaces, with a compact profile, Reputation and rank, a prominent Leaderboard action, collection badges and a horizontal location gallery. Career opens from Home without the primary dock. Back returns to Home. Cash grants and their claim controls do not appear in Career.

Career shows all 78 sets in one gallery after guided onboarding. Players can track any set immediately. Each detail shows the badge, Rep reward and up to five required models. Flight Captain and Court to Gala retire with previous awards and Rep intact. The four replacement sets have independent requirements and awards. Check existing inventory for new completions when loading the account.

The detail shows distinct required models currently owned, using the authoritative inventory snapshot. Multiple instances count once. A related reference does not substitute for an explicitly required model. Owned cards open the existing watch detail and return to their originating collection.

**Set watch details (PRO-455).** Selecting a released model in a set opens a compact Marketplace-style detail screen with its brand, name and model specifications. Show missing artwork in grayscale and owned artwork in color. Once Marketplace is unlocked, **Find in market** opens an exact reference search. An empty result keeps the search editable and Back returns to the originating set. This view grants no ownership or discovery credit.

Every set uses available catalog models. Watches absent from the player’s Watch Box appear in grayscale. Owned watches appear in color. Presentation metadata does not release models, create inventory or award server achievements. Runtime Grail names remain separate from internal historical research.

A small info icon beside the current rank on Career opens a list of Reputation sources and explains the progressive rank thresholds. Location previews with no playable unlock are labeled **Coming soon**. A rank increase alone does not open a location.

Location cards use the Home gallery interaction, with a partial next-card preview, user-controlled horizontal swiping and page controls. The Bronx is labeled **Current location** when current. Manhattan is the next destination; Miami, Tokyo and Dubai are future previews. Locked illustrations are darkened and show a lock. Viewing them cannot unlock or travel to a destination; access continues to come from authoritative story progression.

**Purchase celebrations (29 December 2026).** After a purchase, show set progress or completion only for currently tracked sets that gained a new slot. Skip the set screen entirely when none qualify. Every completed set still earns its permanent badge and one-time Reputation reward.

**Confirmed set completion (13 December 2026).** A player earns a set badge only when the authoritative inventory contains every distinct required model at the same time. A ten-watch set requires all ten together. Selling the only copy of a required model before completion removes its credit until the player owns it again. Album reveals and past ownership never fill a missing slot. Tracking does not affect badge eligibility.

**Permanent set badges (13 December 2026).** The first time a player completes a set, they earn its badge forever. Record the award once in the player’s persistent profile. The badge stays earned even if the player later sells every watch in the set. Reassembling the set never grants a second badge. Show current ownership separately from the permanent award.

Before committing a dealer sale, accepting a Marketplace bid or sending or revising a binding seller counteroffer, warn only about sets the player tracks and has yet to earn. Show the name and badge of each qualifying set that requires this model in one in-app dialog. Explain whether the sale removes the last copy or leaves another copy. Offer a yellow Continue button and a Cancel button. Skip the set warning if no set qualifies. An earned badge permanently exempts that set, even if the player later loses a required watch.

**Confirmed set tracking (13 December 2026).** Exactly one set is always tracked. Preserve the player's valid selection. When none is available, use the first set in the gallery. Choosing another set replaces the previous selection immediately. Players cannot clear tracking. Home shows current progress, opens the tracked set from its row and links to the set gallery through “View all”. The tracked set is public on the player’s profile, even before completion.

**Stalled collectors.** After onboarding, an unearned, publicly tracked Set qualifies after more than 24 real hours without progress when exactly one distinct model is missing. With two or more missing, the threshold remains more than 48 real hours, even at zero progress. Acquiring a missing model restarts the clock. Start existing players at rollout. Restart on every switch, including switching back. Duplicate copies do not reset the timer. An earned badge permanently ends eligibility. See chapter 07.

The server records awards when ownership changes, including the first completion of The Essentials. Existing Saito Starter awards stay on record. The presentation does not add condition, completeness, price or payment requirements.

## Location progression

Cities unlock permanently through completion of specific story missions. Gold and Reputation are not direct requirements to reveal, open, or travel to a core city.

Reputation communicates career standing and may be used as a visible mission objective, but reaching a Reputation value alone does not open a city. Gold remains an optional capacity and acceleration currency rather than a gate on core advancement.

## The Essentials onboarding (24 December 2026)

The opening film starts automatically. If the browser prevents autoplay with sound, start muted and offer a Sound on control. New accounts starting the revised opening keep Fresh Mike’s Saito Terrapin as the first Essentials piece. Read his message, inspect The Essentials, then follow the Streets map to Mike. Watch his introduction on the first visit and hear his recommendation. Take the map to Benny, watch Benny’s first-visit introduction, and buy the Saito Reef. Benny directs the player through Streets to the Auction House for the Saito Metro. Use the regular Auction House screen and its contextual first-visit guide.

After Benny’s introduction, use the existing dealer spotlight to point to the reserved Reef on his Buy tab. Open the standard watch details with Buy and Haggle. Show the three existing Haggle popovers on the first visit to the live negotiation, before the meter starts, then guide the first tap. A direct purchase leaves this walkthrough available for the next negotiation. Buying starts with the player’s turn. Keep the Reef as the active objective until the purchase settles.

Market navigation is available throughout the revised opening. Keep Market listings out of the Room until the guided sourcing step. The first Market visit keeps its walkthrough, and Nico’s order still triggers the Market spotlight after an earlier visit.

Holding the Terrapin, Reef and Metro together awards The Essentials badge and 500 Reputation once. Mike contacts the player after the award and directs them through Streets to Your Shop. Teach the player to sell the Terrapin and Reef to matching customers, then accept Nico’s order for a Longpré Maréon. After Mike’s sourcing message, use the selected-tab style to spotlight the existing Market button and dim the rest of the screen. The Market contains Mara’s private Maréon listing. Streets shows only the regular map destinations. When Mara’s sale settles, show the standard new-watch reveal, then guide the player back to fulfill Nico’s order. On both guided trips to Your Shop, dim Streets around the existing Shop pin and highlight it. The Metro remains in the Watch Box and the badge stays earned. First visits to physical story destinations use Streets. Shop and Market guidance uses existing screen components and normal capacity, sale, price, and order checks.

Show progress for The Essentials alone during onboarding. Other badges may be recorded and awarded under their existing rules. Keep their progress and prompts out of the guided flow. Preserve returning players’ opening version, inventory, balances, story history, trades, tracking selections and earned badges. The original Reef auction, Valcour Market purchase and Metro dealer purchase remain available to accounts already in the earlier opening.

The guided Shop starts with Sol’s Terrapin sale and Alma’s Reef sale. Keep each customer’s request readable, use a pulsing outline on the matching card, and keep Pass and Take order visible and dimmed. After the Reef sale, Rafa asks for an Aquamariner the player does not have. Highlight Pass and show a tooltip above it after 1.5 seconds explaining that it moves to the next customer for no Reputation cost. On Nico’s visit, highlight Take order and show a tooltip above it after 1.5 seconds explaining how to save and fill his request. Keep both buttons in their usual positions and keep the counter fully visible during both tooltips. On the return to Your Shop with the Maréon, pulse the Orders shortcut and Nico’s request, then guide the player to the matching watch card. Show the standard price choices without a tutorial highlight. After Nico’s sale receipt, open Collection Sets. Show the guidance for choosing the next set inline above the badge grid, with the badges immediately tappable. Dismiss the guidance when the player opens a badge.

Playtest tuning uses a $400 opening bid for the tutorial Metro. Mara asks 85% of the Maréon’s catalog value rounded to the nearest $50. These values are open for tuning.

## Previous story missions

These missions remain for compatibility with earlier clients and saved histories. The Essentials above takes precedence for the current onboarding flow.

Missions are the ordered story path of GRAIL. Every player follows the same versioned sequence and has exactly one active mission. Account creation and profile reset activate Mission 1. Each mission presents visible objectives, advances only from authoritative game events or the deal ledger, completes once, and may permanently unlock characters, opportunities, narrative scenes, or cities.

Mission progress never decreases. The client displays progress but does not declare a mission complete. Completion, rewards, and activation of the next mission must settle atomically on the server so retries cannot duplicate progress or rewards. A mission may not ship as completable until its successor is present in the released sequence, preventing a player from reaching an unassigned story state.

Authenticated tester tools may reset the tester's own story profile into any mission in the released sequence. Selecting a mission clears that profile's prior mission events and mission-derived unlocks, then rebuilds the chosen mission from its versioned definition. This control is for reproducible testing and is not part of the player interface.

The Home screen keeps one persistent mission-direction card for the first incomplete objective of the active mission. When that objective is an incoming message, Home shows the closed sender-specific message card instead of a generic objective card. Every other objective uses a concise neutral card with the current objective, essential requirements, and a direct action to the relevant screen. Home omits repeated labels and completed-step history; server mission progress is unchanged. The card disappears when no mission objective is active.

**Mission briefing recovery (PRO-456).** From Next step on Home, a player can reread the active dealer’s instructions and see the current action after an interruption or restart. Keep incoming messages on their existing message control. Reading and dismissing a briefing never advances an objective, restarts a conversation, or grants rewards. Use the current saved objective to resume play.

The first mission is **The Introduction**:

1. A closed text-message card from Fresh Mike appears prominently on the Home screen as “New message from Mike.” Selecting **View** opens a dialogue overlay above the dimmed Home screen with Mike's 2D character art, a typed text bubble, and an action leading to the Streets map.
2. The message remains the active direction until the player enters Fresh Mike's shop.
3. In Mike's shop, Mike appears through the 3D dealer presentation above a dark, scrollable conversation thread. The exchange retains prior lines as left-aligned Mike messages and right-aligned sent player messages, growing upward from a separate reply composer. An unsent response is labeled **Choose your reply** and remains visually distinct from the transcript until selected. The three beats are: Mike asks how the player is doing and the player answers in text; Mike explains that Benny Adler may be interested in the starter Saito Terrapin and the player asks whether Benny will buy it; Mike tells the player to show Benny the watch and hear his number, and the player agrees in text to go meet him. The protagonist is represented only through outgoing text replies, never a second character image. After the final reply is added to the transcript, the conversation stays on screen and a **Go to the streets** action replaces the reply composer; the player leaves only after selecting it.
4. Completing the conversation permanently unlocks Benny on the Streets map. The first time the player enters the map after this event, Benny's destination visibly pops into place with a short scale-and-impact reveal so the new location cannot be missed.
5. After the one-time reveal lands, Benny immediately becomes the current mission destination: his map node uses the same pulsing destination treatment previously used for Mike, and the Home objective changes to **Go meet Benny**.
6. Entering Benny's shop completes that objective and advances Home to **Sell the Saito Terrapin to Benny**. Benny remains the pulsing destination while this objective is active.
7. Settling a new dealer sale of the Saito Terrapin with Benny fulfills Mission 1. The server persists the deal in its idempotent deal ledger and advances the mission inside the same transaction; the browser ledger is never the authority and is never replayed automatically. Meeting Benny completes only **Go meet Benny**. A historical deal recorded before a tester reset or mission selection cannot complete the fresh **Sell the Saito Terrapin to Benny** objective. The sale result shows the exact server-recorded **Cash earned** and **Reputation**; Reputation amounts remain replaceable prototype tuning until the open reward question is resolved.

The second mission is **Mike's Offer**:

1. Completing Mission 1 atomically activates Mission 2 on the server immediately.
2. The client waits five seconds after receiving that transition, then Home shows a closed **New message from Mike** card. Mike asks the player to come back to his shop; before that presentation delay ends there is no early message or destination cue. This short delay is presentation timing rather than server progression state.
3. Opening the message uses the existing 2D Mike overlay and leads to the Streets map. Fresh Mike becomes the pulsing current destination.
4. Entering Mike's shop opens a short 3D conversation. Mike acknowledges the first sale and offers the player a watch from his stock. For the current prototype the offered model is a Rolex Datejust; this model and its balance values are explicitly replaceable content assumptions.
5. The player replies in text and chooses **See the watch**. The offer is then inserted as a stable mission-specific dealer-stock item and opens the normal dealer Buy fact sheet.
6. From that point the player uses the existing Read → Rebut → Press → Decide Buy flow. Purchasing that exact mission offer fulfills Mission 2; inspecting it, leaving, or buying a different Datejust does not.
7. Until Mission 3 is authored, Mission 2 remains the released terminal mission after fulfillment and shows its completed state without inventing an unassigned next objective.

### Mission 4 — The Search

After Mike’s briefing, the sourcing objective is **Get an Aquamariner**. Mike needs a no-date Crownex Aquamariner 5513 in Good condition or better. Box and papers are optional.

Marketplace Browse is the guided route. A direct purchase or a completed offer on a specific watch can supply the Aquamariner. Posting an offer is optional and does not fulfill the objective. Once the player has the watch, the next objective is to bring it to Mike. Mike’s one-time offer covers the player’s acquisition cost plus a Cash premium based on the catalog value. The premium stays the same when the player pays above catalog value, so a better purchase price can earn more profit.

This mission card replaces generic prompts such as “Go find the next deal.” The game leads the player with the current authored mission rather than a permanent sandbox-direction banner.

### Permanent access

Once opened, a location remains available. The player may always travel back to an earlier location.

Earlier locations should continue to have value through:

- Familiar dealers and preferred personalities.
- Lower-priced inventory when Cash is tight.
- Particular watch specialties or configurations.
- Opportunities suitable for a smaller, faster deal.

New locations therefore broaden the market rather than replacing old content.

## Location identity

A location should change the commercial landscape, not merely the background art. It may differ through:

- Dealer personalities and patience profiles.
- Common watch families and price tiers.
- Average condition and completeness.
- Pricing aggressiveness.
- Auction mix.
- Marketplace demand signals.
- Visual atmosphere and room status.

The starting New York environment establishes the basic rules. Later locations can become more specialized and higher stakes.

## Progression rhythm

A healthy progression beat follows this pattern:

1. The player completes deals, advances badge challenges, and earns Reputation.
2. The next city remains visible with its required story mission and partial mission progress.
3. The preview explains why the market is desirable.
4. Completing the required mission unlocks the city automatically.
5. The new city creates a clear step up in opportunity.
6. The old cities remain useful options.

The visible progress period matters. A city should become an earned aspiration rather than an unexplained purchase.

## Inventory progression

New players have five Watch Box slots. Reputation, badges and Gold do not unlock additional slots. Players retain any capacity already unlocked.

A full Watch Box requires a sale before the next acquisition.

## Player flow: opening a location

1. The city appears in the Career track with its required story mission.
2. The progress circle fills as the associated mission objectives are completed.
3. Completing the mission celebrates the story milestone and opens the city permanently.
4. The unlocked city appears in normal travel alongside every earlier location.

## Wireframe implications

The room hub and progression screens must keep the resources visually distinct:

- Cash should read as working capital.
- Gold should read as optional capacity and acceleration.
- Reputation should read as an accumulating career track.

The Career screen needs three unmistakable city states:

1. Visible with little or no Reputation progress.
2. Partially filled toward the required mission completion.
3. Unlocked and permanently travelable.

It also needs incomplete, in-progress, and earned Badge states.

## Open tuning

- Exact starting Cash, Gold, watches, and Reputation.
- Reputation rewards by action.
- Mission ordering, objective pacing, and city-unlock timing.
- Number of MVP locations.
- Whether the player's room itself visually upgrades within the MVP.

