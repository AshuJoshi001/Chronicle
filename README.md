# CHRONICLE
## A Colony Sim Where an AI Writes Your Civilization's History Forward

**Design Foundation Document â€” v0.2**
**Engine:** Godot 4.x (2D) Â· **Development model:** Solo + Claude Code Â· **Date:** July 2026

---

## 1. Concept

*Chronicle* is a 2D open-world medieval colony simulator built on a single tension: **the AI is the accelerator, the player is the brake, and the colony's carrying capacity is the road.** An AI chronicler observes the settlement, writes its history, and pushes civilization forward â€” granting discoveries, provoking change, demanding growth. Every advance it grants requires more workers, more food, more wages, more coordination. The player's task is to keep society from outrunning its own foundations. If population collapses, the game ends and the chronicler writes the colony's obituary. If the colony endures, history keeps being written â€” without limit.

There is no fixed tech tree. What your people discover, when, and why is decided by the chronicler reasoning over what actually happened in your playthrough. Discoveries are credited to named workers and live *in* those workers: knowledge spreads by apprenticeship and can be lost to death. The economy runs on a hard-capped coin supply that periodically jams in historically authentic ways â€” and escaping each monetary wall is itself progression.

The one-line pitch: **a colony sim where an AI drives your civilization forward faster than is safe, and you are the only brake.**

## 2. Player Role & Agency

The player is the **founder-steward** â€” not a god who moves pieces, not a spectator. Authority is divided three ways: the player decides *what and where*, workers decide *how and who*, and the chronicler decides *what it means and what comes next*.

**Spatial strategy.** Settlement siting, building placement, and layout against rivers, forests, and ore veins. The quietly deepest skill layer: a granary far from the farms bleeds worker-hours; a poorly placed mint bottlenecks the whole economy.

**Allocation and priorities.** How many workers to spawn (each is labor, a wage, and a mouth), job-type priority weights, harvest designations, and â€” through Living Knowledge â€” who apprentices under whom. The player never orders an individual around; they say "wood matters more than stone this season" and watch the colony reorganize.

**Economic policy.** Wages, granary and market prices, when to mint remaining gold ore versus hold it, taxes and decrees. With a capped supply these are real levers: wages too low and workers hoard and starve; too high and the treasury drains and jobs go unclaimed. The player is the central banker of a tiny closed economy.

**Crisis response.** The chronicler's events arrive as *dilemmas with choices* â€” "the church objects to the printing press" â€” and the player answers: side with the church (morale holds, progress delays) or the printers (the reverse). Decisions are the player's direct interface with the chronicler; they don't control the story, but they answer it, and their answers steer the colony toward endurance or collapse.

**The brake.** Because the chronicler accelerates, most player verbs double as restraint: refusing apprenticeships slows a discovery's spread, conservative wage policy dampens boom-bust, declining a dilemma's ambitious branch trades glory for stability. Braking is always a concrete choice with a story attached, never a "pause progression" toggle.

The design razor for every future feature: **the player pulls levers, never puppets.** Policies, zones, placements, and dilemma answers fit; clicking individual workers around does not. And because autonomy-heavy sims fail when players feel ignored rather than obeyed, legibility is a hard requirement: every priority change visibly alters behavior within seconds, every worker shows a hover readout of current job and reason, and the chronicler periodically addresses the player's own pattern ("the founder favors the mines; the fields grow thin"). The chronicle is a mirror: if you starved the miners to rush the mint, the history says so, forever.

## 3. Design Pillars

**Progression is pressure, not reward.** The chronicler's gifts are demands in disguise. Every discovery raises the colony's metabolic cost, and the interesting question is never "can I unlock this" but "can we survive having unlocked this."

**The chronicle is the game's soul.** Progression is narrative and causal, not a shopping menu. Discoveries are credited to named workers, justified by real events, recorded in a written history. Two playthroughs produce visibly different histories.

**Workers feel alive, not scripted.** Layered AI â€” state machines for execution, a job market for coordination, needs for personality â€” produces behavior players attribute intelligence to. The chronicler adds strategy and story on top; it never replaces the fast classical layer.

**Scarcity is real.** A fixed money supply, finite ore, and knowledge that lives in mortal people. Nothing is conjured; everything moves, and everything can be lost.

**The game must be fun with the AI turned off.** Every chronicler feature layers on a complete classical colony sim. Offline mode is a good Banished-like; online, the chronicler awakens.

## 4. Setting and Tone

A medieval frontier at the edge of a mapped kingdom. The player leads settlers founding a colony in wilderness â€” forests, rivers, stone hills, and ruins of an older, forgotten people whose fate quietly foreshadows the player's stakes. Grounded low-fantasy: no magic in systems, but the chronicler's voice lends events a mythic, storybook quality. Seasons matter; winter is the early game's antagonist.

The chronicler is diegetic: a monk-like scribe (rendered as an illuminated manuscript margin in the UI) recording events â€” *"In the third winter, famine took four souls, and the miller Aldric first ground acorns into meal."* The chronicle log doubles as progression log, tutorial voice, and signature feature.

## 5. Core Gameplay Loops

**Minute loop â€” direct and build.** Pan a procedurally generated open world, place blueprints on a grid, designate harvests, spawn and allocate workers. Workers claim jobs autonomously; the player shapes priorities.

**Session loop â€” survive and grow.** Food, warmth, shelter against seasons. Population grows when the colony prospers; each new worker is capacity and cost at once. Buildings unlock capabilities: mint, granary, chapel, workshop.

**Campaign loop â€” outrun collapse.** The chronicler advances the world at milestones and on events; each advance raises the stakes. The player reads the colony's vital signs â€” population trend, money velocity, knowledge redundancy â€” and steers between the chronicler's ambition and the colony's limits. The pull is no longer just "what will my people become?" but "how long can we keep becoming it?"

## 6. Collapse & the Failure Spiral

**Population is the barometer.** Growth signals health; decline signals decay. The game ends when population falls below an absolute threshold or loses a critical percentage within a rolling window â€” at which point the chronicler writes the colony's final entry and closes the book. The save file's chronicle is the run's tombstone and trophy.

**Collapse is a spiral, not a cliff.** Deaths reduce labor â†’ jobs go unclaimed â†’ food and wages falter â†’ morale drops â†’ more deaths. Each loop of the spiral is an opportunity: a well-chosen decision â€” emergency rations, wage decree, abandoning a district â€” can arrest the descent. The player must always be able to see the spiral turning: population trend, unfilled-job count, and food/wage coverage are permanent first-class UI, never buried.

**Dark ages: the survivable middle.** Between "healthy" and "dead" lies regression. A battered colony can survive a crisis but *forget* â€” losing discoveries whose knowers died (see Living Knowledge), falling back an era, watching the forge go cold. The chronicler narrates dark ages as tragedies, and recovering lost knowledge ("rediscovering the old ways" from a dead master's workshop) is designed to be the best comeback arc in the game. Regression is a relief valve that makes the hard fail-state rarer without making danger toothless.

**The chronicler and collapse.** The chronicler is ambitious, not malicious: it accelerates, provokes, and tempts, but its dilemmas always contain a survivable path. Difficulty settings are personalities â€” a patient chronicler versus a reckless one â€” mirroring RimWorld's storytellers, but where the threat is advancement itself.

## 7. Living Knowledge

Discoveries live in people, not menus. When the chronicler unlocks iron tools and credits the smith Aldric, the knowledge *resides in Aldric* mechanically, not just narratively.

**Spread by apprenticeship.** Workers laboring alongside a knower gradually learn the discovery. The player assigns apprenticeships as a labor allocation â€” training costs productivity now to buy redundancy later. A discovery known by one person is a single point of failure the player can watch walking around the map.

**Loss by death.** If every holder of a discovery dies, the colony forgets it. Buildings that depend on it degrade or fall idle; the chronicle records what was lost. This is historically honest â€” pre-print societies genuinely lost technologies this way â€” and it fits the chronicle's thesis: history is what survives.

**What this couples together.** Population (the collapse barometer) becomes the tech tree's substrate: every death potentially costs knowledge, so the failure spiral threatens progression itself. The chronicler pushes discoveries in faster than they can safely spread; the player's apprenticeship choices are the natural brake. Protecting a specific worker in a plague year becomes an emotional decision, not a spreadsheet one.

**Skill books â€” civilization's backup drive.** Once the chronicler grants *Writing* (before that, the colony is an oral society and knowledge lives only in people), discoveries can be committed to skill books. Writing a book requires a scriptorium, a literate worker who holds the knowledge, materials, and a season of labor â€” a knower writing is a knower not working â€” so the player chooses *which* discoveries deserve archiving, and can rarely afford all of them. In crisis, the player assigns a book to a worker to relearn a lost discovery: book-learning is slower and weaker than apprenticing beside a living master (and may require literacy in the reader), making books the emergency parachute rather than the primary transmission path. Books are physical and fragile: they live on scriptorium and library shelves, decay without upkeep, and burn â€” a library fire is among the most devastating crisis events the chronicler can author, and "all our knowledge in one library" is a single point of failure the player chose. The historical resonance is exact: monasteries copying manuscripts were precisely this system.

**Recovery.** Lost knowledge returns three ways: reading a surviving skill book (the reliable path the player engineered in advance), rediscovery at a dead master's workshop or in the ruins of the older people, or the chronicler granting it anew when conditions echo the original discovery. Across the tiers the knowledge system thus traces an arc â€” **oral â†’ written â†’ printed** â€” each stage changing how fragile civilization is. The printing press is an era-defining unlock precisely because it turns rare handwritten insurance into mass redundancy, largely ending dark ages.

## 8. Economy: The Crown Ledger & the Monetary Walls

**The ledger.** A single autoload owns all money. Total supply is hard-capped (e.g. 1,000,000 crowns). Coins enter circulation only through the Mint, which consumes finite gold ore â€” mining is literally minting. Once ore is exhausted or the cap reached, no new coin ever exists.

**Circulation loop.** Treasury pays wages for completed jobs â†’ workers spend at granary, tavern, market â†’ revenue returns via prices and taxes â†’ wages are paid again. Money velocity is a visible, first-class metric ("coins changed hands N times this season") â€” the monetary walls below must be visible approaching, never scripted gotchas.

**Why fixed money never truly caps progression â€” and why it jams anyway.** In principle a fixed supply supports an economy of any size: prices fall and velocity rises as real wealth (grain, iron, buildings, knowledge) grows; coin is the measuring stick, not the thing measured. In practice, three authentic deadlocks emerge â€” by design, roughly one per era â€” and **escaping each wall is itself progression**:

**Wall 1 â€” The Coin Shortage (indivisibility).** Deflation drives prices down until goods should cost less than one crown and can't. Small transactions become impossible; the bottom of the economy demonetizes. Escape: *denomination* â€” the chronicler grants shillings and pence, finer division of the same fixed supply. No new value, restored flow.

**Wall 2 â€” The Hoarding Winter (liquidity trap).** When money appreciates by sitting still, holding beats spending. Coins pool, velocity collapses, wages go unpaid in a colony rich on paper. Escapes the chronicler can offer, each with costs: taxation, demurrage decrees, festivals and public works that force circulation.

**Wall 3 â€” The Birth of Credit (the big one).** The historical answer to fixed coin in a growing economy: the counting-house takes deposits and issues letters of credit, expanding the *effective* money supply while physical coin stays capped. The mint never prints another crown, yet the economy breathes. Credit imports its own dangers â€” bank runs, bubbles, a paper economy that can crash back to the metal floor â€” supplying late-game crises (The Bank Panic) that feed the collapse spiral.

**Non-monetary escapes.** The chronicler can also route around money entirely, as medieval life did: corvÃ©e labor, payment in kind, tithes, the commons. Facing a deadlock it may decree "workers shall be paid in bread and shelter" â€” solving the coin shortage by partially demonetizing the colony, at a morale or freedom cost the player weighs.

**Deflation as texture.** Between walls, fixed supply plus growth means each coin slowly appreciates â€” prices drift down, hoarding tempts, and the player watches the next wall build on the velocity readout.

**Ledger integrity.** Every transaction appends to a hash-chained in-memory log â€” cosmetic cryptography, no blockchain â€” powering an auditable in-game "ledger book" UI and tamper-evident saves. Any real token experiment happens on a testnet, post-launch, as a separate project; gameplay always runs on this off-chain ledger.

## 9. World

Chunk-based, effectively unbounded map. Terrain from layered FastNoiseLite: elevation drives water/land/hills, moisture drives forest density, ore veins seed rocky regions. Chunks stream around the camera; far chunks unload to disk. Ruins of the older people seed rarely per region â€” scavenge sites, foreshadowing, and later, lost-knowledge recovery sites.

Tier-1 terrain: deep water, shallow water (fishable), grassland (farmable, buildable), forest (wood), rocky hills (stone, iron ore, rare gold ore), ruin tiles.

## 10. Workers and Intelligence

A three-layer stack, built bottom-up:

**Layer 1 â€” Execution (FSM).** States: Idle, MoveTo, Work, Haul, Eat, Sleep. AStarGrid2D pathfinding with per-chunk region caching. Staggered think intervals (0.3â€“0.8 s) so workers never decide in lockstep.

**Layer 2 â€” Coordination (job market).** Buildings and designations post jobs (Chop, Mine, Haul, Build, Farm) to a global queue. Idle workers claim by score â€” priority weight / (1 + distance) â€” with reservation on claim, release on interruption, and 30-second cooldowns on unreachable jobs (the single biggest contributor to workers appearing smart). Jobs bucket by chunk so search stays local.

**Layer 3 â€” Personality (needs, traits, knowledge).** Hunger, energy, morale meters plus traits (diligent, lazy, brave, devout) arbitrated by a utility scorer against the job market. Traits are the chronicler's hooks for believable stories about specific people. Living Knowledge extends this layer: each worker carries a set of known discoveries, gained by apprenticeship proximity, that gate which jobs they can perform at full effect.

Design rule: the classical stack must fully function alone. The chronicler only re-weights, interrupts, and narrates.

## 11. The Chronicler (AI Director)

An LLM-driven director on a slow, event-driven cadence â€” never in the frame loop.

**Inputs.** A compact structured snapshot: population and named notables with traits and known discoveries, knowledge-redundancy map (which discoveries are one death â€” or one fire â€” from loss, counting both living knowers and surviving books), stockpiles and trends, recent significant events, season, economy metrics (treasury, velocity, wages, proximity to the next monetary wall), and the currently legal unlock set from the content pool.

**Outputs.** Strict JSON against a schema of legal actions only: `unlock(content_id, credited_worker, narrative)`, `adjust_priorities(job_type, weight)`, `trigger_event(event_id, params, narrative)`, `pose_dilemma(dilemma_id, options, narrative)`, `chronicle_entry(text)`. Anything outside the schema is discarded; free text is only ever chronicle prose.

**Cadence.** Milestones (population thresholds, firsts, deaths of knowers, season changes, wall proximity) plus a slow heartbeat (every 30â€“60 game-days). Fully asynchronous; the simulation never blocks. A rule-based fallback director implements the identical interface for offline play and API hiccups.

**Temperament.** The chronicler is ambitious, not malicious â€” tuned to accelerate slightly faster than comfortable, with dilemmas that always contain a survivable path. Difficulty = chronicler personality (patient scribe â†’ reckless dreamer).

**Model strategy.** Cloud LLM (Anthropic API) for the flagship experience; small local model via Ollama as free/offline option; rule-based fallback always present. Quality degrades gracefully across the three tiers.

## 12. Content Tiers (Scope Gates)

Each tier must be a complete, enjoyable game before the next begins.

**Tier 1 â€” Founding (the shippable core).** ~10 buildings: campfire, tent/house, woodcutter's lodge, quarry, farm plot, granary, well, mint, market stall, chapel. Jobs: chop, mine, haul, build, farm, fish. Seasons, food, warmth. Full economy loop with wages and prices, Wall 1 (Coin Shortage) as the tier's economic climax. Population collapse fail-state and the spiral UI. Chronicler in pacing-and-narration mode.

**Tier 2 â€” Craft and Coin.** Iron tools (first Living Knowledge discovery), workshops, apprenticeships, *Writing* (unlocks the scriptorium and skill books), tavern, bakery, brewery, trader caravans (controlled money in/outflow), professions, morale systems, first dark-age possibility. Wall 2 (Hoarding Winter). Chronicler begins genuine discovery-ordering and dilemmas.

**Tier 3 â€” Institutions.** Laws, guilds, the counting-house and credit (Wall 3), the library (concentrated knowledge storage â€” and its fire risk), watermill and early machines, ruins expeditions and knowledge recovery, neighboring settlements, chronicler-driven crises (plague, famine, schism, bank panic, library fire) with narrative arcs.

**Tier 4+ â€” Open horizon.** Renaissance-flavored data packs: printing press (turns handwritten insurance into mass redundancy, largely ending dark ages â€” an era-defining rules change), gunpowder, shipbuilding. "No limit on progression" as a live content pipeline.

## 13. Technical Architecture (Godot 4)

**State/render separation.** All simulation state â€” grid contents, stockpiles, job queue, worker stats and knowledge, ledger, chronicle â€” lives in plain data owned by autoloads (`World`, `JobMarket`, `Econo 



