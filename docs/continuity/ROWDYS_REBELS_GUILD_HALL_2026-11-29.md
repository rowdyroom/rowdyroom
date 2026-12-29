# Rowdys Rebels Guild Hall — November 29, 2026

The public Guild Hall is live at [rowdyroom.site/forever](https://rowdyroom.site/forever/). The launch adds a separate path for the World of Warcraft Forever guild.

The member application, officer review, roster, character profiles, professions, gear and wish lists, calendar, raid RSVPs and waitlist, group finder, and member boards were exercised with disposable local accounts. The production homepage and anonymous roster redirect were checked in a browser. The guild leader account is active, and public applications are open.

The live members-only roster contains 59 WoW Forever characters imported from a verified US armory snapshot. The guild leader’s character profile includes the observed professions and gear snapshot. Direct Blizzard refresh is deferred. The guild Discord application is installed on the verified server and the signed-in site links to both approved channels. Approved message snapshots are active for signed-in guild members.

Protected record: `site/rowdys-rebels-guild-2026-11-29`. Recovery package: `guild-forever-20261129`. See the activation checkpoint below.

## Moderator and voice advice preparation

A local upgrade adds staff-triggered timeouts, allowlisted role assignment, typed guild guidance, and opt-in voice advice. Seven tests passed locally. The upgrade is staged and has not been connected to Discord. Activation still requires the bot credential and scoped Discord access, plus live tests of commands and voice.

## Rebel activation — November 29, 2026

Rebel is live with a custom avatar. Both selected Discord channels refresh on the private Guild Hall while the PC worker is online. An anonymous access check, private typed reply, owner protection during the moderation test, and spoken playback in the advice channel passed. Seven local checks passed, including speech recognition. Live member-microphone input and a live role assignment remain open at this checkpoint.

The owner approved retirement of the legacy streaming integrations. Discord confirmed that these integrations and their managed roles were removed. The guild’s chat and voice features remain available.

## Guild Member role repair — November 29, 2026

Rebel can now manage the zero-permission Guild Member role. A live Discord add-and-remove test passed on the bot itself. The prior empty role was kept under an unused label for recovery. The restarted worker registered all five commands and refreshed the approved chat snapshots. Live member microphone input remains unverified.

## HTTPS sign-in and Discord Voice Chat — November 29, 2026

Guild Hall sends HTTP requests to HTTPS before starting a sign-in session. The redirect and a fresh leader sign-in passed in production. Rebel joins Voice Chat muted and deafened, and spoken advice remains an opt-in request in Rebel Advice.

## Rebel widget, Discord voice, and 21+ application gate — November 29, 2026

Guild Hall now has a bottom-right Rebel launcher. Approved members can ask by typing or using their microphone and can read or hear replies. The same assistant supports Guild Hall and Forever guidance, declared crafting services, dated profession results, and public armory gear lookups. Crafting offers are edited in My Character. Discord returns only offers members chose to share there.

Rebel answered an approved synthetic microphone question in the same Discord Voice Chat. The production website accepted a synthetic WebM recording, transcribed it on the local worker, returned playable audio in Rebel’s upgraded voice, and cleared the one-time results. Applications require 21+ self-confirmation and display the confirmation to officers.

A subsequent live push-to-talk test recognized the request, played the correct answer with the new voice, and returned Rebel to its muted and deafened idle state in Voice Chat.

## Website microphone and exact guild lookups — November 29, 2026

The widget has a microphone selector and input meter. A live browser recording through the PC microphone returned the exact requested shield. Rebel answers specific gear and crafting requests directly and reports when the guild has no confirmed recipe match.

## Automatic Hey Rebel in Voice Chat — November 29, 2026

Members can say Hey Rebel in Voice Chat, wait for the tone, and ask a question. The voice channel displays a notice and each member can save an exclusion. Wake clips are checked locally and discarded. A live request verified detection, follow-up speech recognition, and playback in the same channel without a setup command.

## Guild-wide roster matching — November 29, 2026

The shared Rebel lookup refreshes its roster from the current public guild armory and handles spoken and typed name variants. It asks for clarification when multiple roster entries fit. Eight production cases and a signed-in widget lookup passed.

## Profession rankings and guild schedule answers — November 29, 2026

Rebel ranks published profession skill numerically, handles ties, and reports source coverage. A recurring worker refresh supplies the snapshot. Guild schedule questions use actual activities, capacity and waitlist data. Live lookups and the worker refresh passed, along with local tests for full and open activities.

## Recipe materials and sources — November 29, 2026

Rebel uses the attributed Azebott Forever catalog to answer recipe and enchant questions with reagent quantities, acquisition sources, tools, and recipe unlocks where available. Listed guild crafters retain their existing sharing rules. Published profession skill can suggest whom to ask when no exact craft is listed. The live Guild Hall and Discord lookup passed Runecloth Bag and Minor Speed checks. Learned-recipe and quest progress sync remain unconnected.

## Automatic character progress and conversational Rebel replies — November 29, 2026

Members can pair Rebel Game Sync from My Character. The addon and companion import learned recipes and completed quests after the game saves its data. Discord sharing is optional. A live character import verified learned recipes, quest completion, and partial chain progress. Missing character data remains unknown, and ambiguous quest lines need a specific quest step or ID. Rebel gives the direct answer first and leaves detailed lists and sources in the written reply.

## Simplified Game Sync setup — November 29, 2026

Members follow one Guild Hall setup link. After sign-in, Windows delivers a single setup download and Mac shows one Terminal command. Both use a short-lived personal activation. The Windows setup and automatic snapshot upload passed in an isolated Windows test. Live downloads were checked and Rebel announced the setup in Discord. First-time in-game loading still requires a WoW restart and opening each profession once. Mac installation was untested.

## Spoken name clarification and voice interruption — November 29, 2026

Rebel uses current guild names to help recognize spoken titles and names with multiple parts. Members can spell a name in a question or as a short follow-up. Ambiguous matches prompt a choice. The requesting speaker can interrupt a Discord voice reply with a short stop phrase or `/rebel-stop`. Guild Hall has a Stop reply control. Synthetic interruption tests verified stopping playback and ignoring other speakers in the test harness.

## Discord voice interruption repair — November 29, 2026

Rebel keeps the requesting member’s audio subscription open for the active voice turn and checks short clips for interruption commands such as Stop and Halt. This removes the need for a new speaking event while the bot is answering. The earlier live attempt was reported as missed. The new receiver passed decoded audio tests without a speaking event. The name correction recognizes documented speech spellings of Mr. Peave only while that character is present in the roster.

The owner confirmed both physical checks worked in Discord. The interruption was owner-reported and was not independently recorded as a stop event in the worker log.

## Short conversations and profession totals — November 29, 2026

- Rebel keeps a subject in memory for two minutes of inactivity, scoped to each Discord member or signed-in Guild Hall tab. Members can say “New topic” to clear it. A single turn can contain up to four questions.
- Rebel counts current guild characters with an armory profession, compares professions, and ranks the most or least common. Rankings default to primary professions. Members can include secondary professions, ask how many characters know both skills, or specify a minimum skill level. Ties are shown at the cutoff. Counts include coverage.
- Authenticated live Guild Hall and Discord backend checks verified two independent character follow-ups, reset, a three-part recipe, a profession comparison and ranking in the same turn, and a profession follow-up. Local regression tests also covered duplicate records, departed characters, and missing profiles. The running Discord worker registered nine commands.

## Broader roster questions and longer voice turns — November 29, 2026

- Rebel understands guild class counts, rankings, comparisons, class breakdowns, exact levels and level ranges. Class or level can narrow a profession query. Class results use the current roster and profession results use the armory skill snapshot.
- Rank limits and ties use the same calculation across classes and professions. Questions and follow-ups can mix those topics within one turn.
- Discord listens for up to 20 seconds and gives longer replies time to finish. The production Discord and Guild Hall answer routes passed. The exact blacksmith, engineer follow-up and three-part questions also passed synthetic speech recognition and synthesis against the live guild data.

### Short answers and spoken-query recovery

Routine replies lead with the requested result. Coverage is available when requested. Rebel no longer reads a generic guide list or chat-placement filler when it cannot match a question. Roster questions accept split speech tokens, and Discord retries the same audio locally with the shared class and profession vocabulary when it needs clarification. No transcript is kept for this retry.

The corrected build passed live answer-route tests and a synthetic speech loop for the exact questions. It produced 12 blacksmiths, 1 engineer and 13 paladins, with all three answers in the compound audio and no coverage boilerplate. The first owner microphone attempt before the correction received a generic reply.

The owner retested the corrected release in Discord Voice Chat and confirmed hearing all three counts. The service log shows three completed wake, capture, recognition, and playback turns after the release.

## Expanded guild handbook and live lookups — November 29, 2026

- Added 68 distinct help topics for membership and access, Game Sync and profiles, events, communication, Rebel controls, and gameplay. Both surfaces share one catalog and return short answers with a relevant link when one is available.
- Added live event counts and attendance, role breakdown and waitlist follow-ups, own-account RSVP and sync status on Guild Hall, and quest facts and linked-step follow-ups using the existing catalog. Discord returns aggregate event details and directs personal lookups to Guild Hall.
- Verified all 68 handbook topics through the live Discord answer service. Guild Hall samples and both live routes passed roster, quest, event, and mixed-topic checks. A mixed-topic test used synthetic speech recognition and Rebel voice synthesis. No new physical microphone trial was performed for this release.
- Review covered event privacy, quest ambiguity and follow-up memory, existing access, name lookup, gear, recipes, progression, and calendar regressions.

## Item statistics and equipped gear follow-ups — November 29, 2026

- Rebel remembers an exact item ID when an equipped result is unambiguous. Ask about the item in a follow-up or name an item, its ID, or a character and gear slot directly. Empty slots clear the item reference.
- The live Forever item catalog provides base attributes, equip effects, armor, damage, speed and other listed properties. The spoken answer prioritizes the key stats and the text carries the fuller listing.
- Verified live Discord and Guild Hall lookups and two synthetic spoken turns. Mr. Peave’s Healer’s Staff returned 12 stamina, 67 healing, 22 spell damage, 5 mana per five seconds and 20.8 damage per second. No new physical-microphone trial was performed.

## Private application alerts — November 29, 2026

- New online applications trigger a private Rebel DM to the verified guild owner with a link to Officers. The DM contains no applicant details.
- The alert is queued with the application and sent after submission. Pending delivery retries are processed during the existing Discord refresh. The Officers link resumes the authorized view after sign-in.
- Local application, queue and access tests passed. Discord API readback verified one labeled test DM from the production Guild Hall send path. No test application was created in production.

## Public recruitment placements — November 29, 2026

The guild is recruiting on the North America Normal ruleset as a 21+ Horde guild for leveling, dungeons, and casual raids. Confirmed the [Guild Hall application link](https://rowdyroom.site/forever/?p=apply) in each listing.

- [WoW Forever LFG](https://wowforeverlfg.com/guilds/rowdys-rebels-6csk)
- [Guilds Forever](https://guildsforever.com/guilds/rowdys-rebels)
- [Forever Community](https://forevercommunity.org/guilds/rowdys-rebels)
- [r/wowforever recruitment thread](https://www.reddit.com/r/wowforever/comments/1y6398e/comment/19te0dvy56ydh/)
- [r/wowguilds](https://www.reddit.com/r/wowguilds/comments/1y8sbh3/naforevernormalhorde_rowdys_rebels_21_leveling/)

- [ForeverMeta](https://forevermeta.me/en/guilds/rowdys-rebels-us-kfzp)
- [WoW Forever Tools guild board](https://wowforever.tools/lfg/guilds). The verified Tools card is active through December 13 and directs players to find the guild in game because the site disallows external links.

One in-game listing was verified in Durotar General. The Blizzard forum still shows the subscription and level requirements after a refreshed sign-in and shows no eligible character for the account.

A separate production application-form test confirmed one automatic private Rebel DM and zero pending entries after the disposable application was declined.

## Character and profession leveling guides — December 29, 2026

- Two dedicated Discord guide channels are live beneath Raid Guides, with ten curated, source-linked posts, pinned starting guides and links from the existing guild quick-links post. No permission changes.
- Character guidance covers Horde 1–60 routes, dungeons, nine classes and Legacy milestones. Profession guidance covers twelve professions, detailed Alchemy and Enchanting 1–225 plans and shopping lists, skill/trainer requirements, Legacy points, and linked 1–300 routes.
- Rebel uses one read-only guide catalog for natural questions and the existing `/advice` command. The installed guide routes passed 16 tests; all 448 regression tests and nine health checks passed after the idle-only restart. Deployed code and calendar sync verified; physical microphone playback has not been tested.
- Recovery: dated local deployment receipt and rollback archive preserved in the protected release record. No external contacts, new permission grants or player-record mutations.

## Advanced guide library and private coaching — December 29, 2026

- One new consolidated advanced guide text channel under Raid Guides is live, with 29 silent source-linked posts and an entry in the existing pinned guild directory. 82 catalog entries cover 35 dungeon/wing routes with boss and quest tips, 28 level-60 role/spec playbooks across nine classes, eight gold-making guides and eleven reputation/Legacy entries.
- Rebel routes generic requests to the same validated catalog over text and voice, preserving prior routes. Gear and auction queries continue using their existing sources. Gold projections require current prices; no promised income.
- Private `/advice` coaching accepts an explicitly consented bounded local combat-log excerpt for the active member's own linked main. It counts supported events and provides role-specific observations; no DPS/HPS ranking, public disclosure, remote log submission, or raw-log retention. Personal progression uses linked profile/class/spec/level and own raid readiness checklist when requested; other facts must be supplied and freshness confirmed. Public voice gives only neutral instructions for private workflows.
- Full source regression 558/558, focused installed tests 110/110, 13 isolated authentication tests, exact hosted endpoint and authenticated route guards verified. Existing ten slash commands preserved; `/advice` adds optional log and consent. All nine health checks healthy after idle-only restart, calendar and alert polls healthy. No actual member log, physical utterance, or personal profile lookup was performed in testing.
- No additional bot, subscriptions or access grants. Private rollback backup, source hashes and exact publication receipt preserved. Next: observe an ordinary live guide request and consensual real-format private log if a member chooses, without prompting a test message in the public channel.


## December 29 — Public event signup reliability repair (live)

An access-denied report led to reproducing a stale browser session on a public event signup. The live release refreshes the signup form before submission, recovers a stale roster preview once, and gives a clear retry link if the session cannot be restored. No account is required for eligible guild characters. Existing authorization, roster matching, duplicate, capacity, waitlist and anti-forgery checks are unchanged. Ambiguous first names require the full character name. Three deployed files matched the tested bytes; isolated RSVP and negative cases passed, and live read-only preview and session recovery passed. No live RSVP was created to test this repair. The original member's precise browser/session condition is recovery-required; if needed, retry the public calendar with the full in-game name in a regular browser with cookies enabled.
