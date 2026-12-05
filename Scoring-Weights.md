# Lineup scoring

The Trusts page ranks suggested parties from the files in `web\ref\lineups\`. The weights are design choices, not game data. Game facts (trust abilities, content rules, synergies) come from the JSON files, and each fact there cites FFXIclopedia, BG-Wiki or the Square Enix forums.

## Files the site reads

| File | Contents |
|---|---|
| `situations.json` | Content where trusts are allowed: party template, threat profile, `traits_that_matter` and `need_weights`. Also an `excluded` list and `other_allowed_not_modeled`. |
| `trust_features.json` | One record per trust (every Trust spell; lineups use only the character's learned trusts): role, job/subjob, `character_id`, `unity_concord`, tags, self-only buffs, weapon skills, and hard rules. |
| `tags.json` | The controlled tag vocabulary, plus `needs`, which groups tags into party functions. |
| `job_profiles.json` | All 22 jobs at Lv99: `covers` (full/partial), `gaps`, `mp_user`, ability tags and sources. |
| `synergy_pairs.json` | Documented trust-trust pairs, trust + tag pairs, and trust + player-job reactions. Each has a basis (`sourced` or `community_practice`) and a URL. |
| `scoring_weights.json` | The default weights, the exclusive-buff list, the search settings, the positional categories used by **Swap**, and the farming modes. The Scoring page never overwrites this file. |
| `scoring_factors.json` | Per-trust data for the Refresh-reach, survivability and pull-risk weights, the pull-risk level of each open-field situation, and the level at which each job learns Refresh (BG-Wiki, one source link per value). |
| `weights.json` | Your saved weights, if you have clicked **Save** on the Scoring page. **Reset** discards this and returns to the defaults. Copy this file aside before an upgrade; the zip can replace it. A file saved before a weight existed still loads: missing weights take their defaults, and the next **Save** writes the full set. |

The Python builders and validation helpers that regenerate this data stay in the source repository and are not in the release zip.

## Hard constraints (filter, never traded off)

1. **Learned trusts only.**
2. **Five trusts plus the player** (after "Rhapsody in Crimson").
3. **One trust per `character_id`.** Alter versions of the same person share an id: Zeid/Zeid II, Lion/Lion II, Prishe/Prishe II, Shantotto/Shantotto II, Excenmille/Excenmille [S], Nashmeira/Nashmeira II, Tenzen/Tenzen II, Lilisette/Lilisette II. D. Shantotto is its own character.
4. **At most one Unity Concord trust.**
5. **Situation constraints:** `constraints.ban_unity_concord` (Odyssey Sheol Gaol) removes Unity Concord trusts. `trust_lockout_battles` means the UI should pass trusts already used in the current Gaol run as `exclude`.
6. **User exclusions:** `exclude` removes trusts that are not available right now (for example Unity Concord trusts when accolades have lapsed).

## Party template and the healer slot

Each situation has 6 slots. Slot 0 is the player; slots 1–5 each have `role`, `required`, `accept_roles` and `require_any_tags`.

- Solo templates have a **dedicated healer slot**: `required: true`, role Healer, tags `cure_tier_5`, `cure_tier_6` or `curaga`. Domain Invasion has no tank slot because it is a large multi-party target.
- If the player job fully covers **tank** (PLD, NIN, RUN per `job_profiles.json`), the tank slot becomes an optional flex slot, and any trust tank counts as an extra tank (penalized).
- If the player job fully covers **healing** (WHM), the healer slot becomes an optional flex slot.
- Trusts are assigned to slots by the best permutation (maximum role fit).

## Score

`score = role_fit + trait_match + gap_coverage + redundancy + synergy + derived_synergy + survivability + aoe_pull`

| Component | Weight key | Default | Rule |
|---|---|---|---|
| Role fit | `role_fit` | 10 | Trust role is in the slot's `accept_roles`. |
| Slot tag match | `slot_tag_match` | 4 | Role fits and the trust has one of the slot's `require_any_tags`. |
| Missing required slot | `required_slot_missing` | -40 | A required slot (healer; tank unless the player tanks) has no qualifying trust. |
| Situation trait, first provider | `trait_first_provider` | 1.0 × trait weight | First provider of each tag in `traits_that_matter`. If the player job has the tag, the player is the first provider. |
| Situation trait, extra provider | `trait_extra_provider` | 0.25 × trait weight | Each further provider. |
| Job gap covered | `gap_full` | 4 × need weight × level | A need in the job's `gaps`, filled at 1.0 (full) or 0.5 (partial). |
| Job partial need topped up | `gap_partial_job` | 1.5 × need weight × level | The job covers this need only partially. |
| Partial provider factor | `partial_provider_factor` | 0.5 | Credit for a trust that meets a need only through `partial` tags. |
| Redundant exclusive buff | `redundant_exclusive_buff` | -3 per extra | Same exclusive buff (Haste II, Refresh II, March, Madrigal, the same roll, Indi, and so on) from 2+ sources, counting the player job. |
| Extra tank | `extra_tank` | -8 per extra | More than one tank, counting a tanking player job. |
| Extra healer | `extra_healer_beyond_2` | -8 per extra | More than two Healer-role trusts. |
| Synergy base | `synergy_base` | 3 | Points per documented pair: base × strength × basis multiplier. |
| Synergy multiplier: sourced | `synergy_sourced_multiplier` | 1.0 | The source states the interaction as game behavior. |
| Synergy multiplier: community practice | `synergy_community_multiplier` | 0.4 | The source states a recommendation or opinion; always lower than sourced. Cannot be set higher than the sourced multiplier. |
| Job synergy base | `job_synergy_base` | 2 | The trust documents a reaction to the player's main job. Uses the same basis multipliers. |
| Refresh supply vs MP users | `refresh_per_mp_user` | 1.5 per MP user reached, cap 4 (`refresh_mp_user_cap`) | Counted per target: each MP user counts once, at the best reach any supplier in the party has for it (see [Refresh reach](#refresh-reach)). MP users are Healer / Offensive Caster trusts, caster-job trusts outside melee roles, and the player if `mp_user`. |
| Conditional refresh share | `refresh_conditional_factor` | 0.5 (range 0–1) | Reach that needs a condition, such as Ulmia's Ballad waiting for your MP to drop. |
| Emergency refresh share | `refresh_emergency_factor` | 0.25 (range 0–1) | Reach only in an emergency, such as Devotion at low MP. |
| Your own Refresh from your support job | `refresh_subjob_factor` | 0.5 (range 0–1) | Share of your own Refresh when it comes from your support job (see [Your own Refresh](#your-own-refresh)). |
| Skillchain pair | `sc_pair_bonus` | 3 × `need_weights.sc_support` | 2+ trusts tagged `sc_partner`. |
| Burst on chains | `mb_with_chain_bonus` | 2 × max(`mb_damage` need, 0.5) | A `magic_burst` trust plus 2+ `sc_partner` trusts. |
| AoE-fragile trust | `fragile_aoe` | -2 × AoE threat (range -20–0) | The trust is documented as fragile to enemy AoE, scaled by the content's AoE threat level. |
| Tank innate damage taken | `tank_innate_dt_per_10pct` | 1.0 per 10% (range 0–5) | A trust in the tank slot with a documented innate damage-taken reduction. |
| AoE pull risk | `aoe_pull_risk` | -3 × strength × pull-risk level (range -20–0) | A trust whose documented AoE attacks can pull nearby monsters. Open-field situations only; the level comes from the situation or the [farming mode](#farming-modes). |

The six weights added in this version sit in the **Party-level synergy** (the three Refresh shares) and **Survivability and pull risk** groups on the Scoring page, which checks each against the range above before it saves.

### Refresh reach

Each Refresh, Ballad, Evoker's Roll or Devotion source counts only for the targets its wiki entry names: you (by main job), trusts by role or job, and how often:

- **always** counts in full;
- **conditional** counts at `refresh_conditional_factor`;
- **emergency** counts at `refresh_emergency_factor`.

Each MP user counts once, at the best reach in the party. Koru-Moru's and Arciela II's Refresh II on you also covers "any character with WHM subjob" ([BG-Wiki Trusts](https://www.bg-wiki.com/ffxi/Trusts#Koru-Moru)).

**Ulmia's Ballad:** the wikis say she sings Ballad on you under 75% MP ([BG-Wiki Trusts](https://www.bg-wiki.com/ffxi/Trusts#Ulmia)). In play she is observed to sing it later, at about 50% MP. That 50% is stored and shown as a **player observation**, not as a documented value, and her Ballad on you counts as conditional.

### Your own Refresh

Your own Refresh comes first. The more it covers, the less a trust's Refresh on you is worth:

1. **Main job:** counts in full once your main job level reaches the level the job learns Refresh.
2. **Support job:** counts at `refresh_subjob_factor` once your support job level reaches that level.
3. **Otherwise** it does not count. A level that is not confirmed never counts.

| Spell | Job | Learned at | Source |
|---|---|---|---|
| Refresh | Red Mage | 41 | [BG-Wiki: Refresh](https://www.bg-wiki.com/ffxi/Refresh) |
| Refresh | Rune Fencer | 62 | [BG-Wiki: Refresh](https://www.bg-wiki.com/ffxi/Refresh) |
| Refresh II | Red Mage | 82 | [BG-Wiki: Refresh II](https://www.bg-wiki.com/ffxi/Refresh_II) |
| Refresh III | Red Mage | 1200 job points (gift) | [BG-Wiki: Refresh III](https://www.bg-wiki.com/ffxi/Refresh_III) |

No other job learns any tier.

The levels come from your character data (`status.json`):

- **The job you pick:** its level in `jobLevels`. Your main job's recorded level is used only when you pick your current main job and `jobLevels` lacks it. If the level is still unknown, the Lineups tab says so and assumes the Lv99 job profile. Level 0 means the job is not unlocked, and the tab says that too.
- **Your support job:** your current support job. For your current main job its recorded level is used as is. For any other job it is capped at half that job's level, rounded down ([BG-Wiki: Support Job](https://www.bg-wiki.com/ffxi/Support_Job): "their level is limited to half that of the main job (rounded down)"); for example BLM55 with a WHM50 gives /WHM27. Master Level raises are not applied to jobs other than your current main job.
- Without character data the job is scored at Lv99.
- The levels decide your own Refresh credit; job profiles and trust data are Lv99 data.

### Farming modes

The **Farming mode** on the Lineups tab changes only the AoE pull-risk level, and only in open-field situations (EXP, capacity and exemplar camps, NM camps, dungeon link camps and similar). Battlefields and other closed content ignore it.

| Mode | Pull-risk level | Effect |
|---|---|---|
| Situation default | the situation's own level | default |
| Mass farming (AoE helps) | -1.0 | AoE that pulls more monsters counts as a plus |
| Linking camps / dungeons (AoE hurts) | 1.5 | the AoE pull penalty is 1.5 × as strong |

The pull-risk levels per situation are community practice, not game data.

Anti-synergies use a negative strength (for example Mildaurion with Refresh casters). Community-practice synergy cannot count for more than sourced synergy; the site rejects a save that breaks that rule.

The `magic_tank` trait rule (`situations.json` > `magic_tank_rule`): +1.5 when the content's magic damage is high or extreme, -1.5 when physical damage is medium or higher and magic is at most medium.

## How three lineups are picked

1. **Candidates:** for each slot, the top `per_slot_candidates` trusts by solo value, plus documented synergy partners of any candidate whose role fits that slot.
2. **Scoring:** score every valid combination, then run local search on the top 20, repeated `local_search_passes` times.
3. **Picking:** pick greedily by score, keeping only lineups that differ from every earlier pick by at least `min_difference` (2) trusts. Ties are broken by sorted names, so the output is deterministic.
4. **Reasons:** each pick gets a one-line reason (role, job/subjob and slot, then up to six drivers).
5. **Swap:** you can replace any pick with another learned trust in the same positional category (tank; healer; support = Support and Special; damage = Melee Fighter, Ranged Fighter and Offensive Caster) as long as the lineup stays legal. The swapped lineup is scored by the same rules.

The search is a heuristic and does not guarantee the global optimum.

## Basis labels

- `sourced`: a wiki or forum states it as game behavior.
- `community_practice`: a common habit or a wiki recommendation. It is shown as such and never as fact, and synergies with this basis are weighted lower.
- `player_observation`: seen in play, not documented (Ulmia's Ballad at about 50% MP). Always shown as such.
- `confirmed: false`: not verified (for example the NM camp and dungeon link camp situations, which rest on the general open-field rule only).

The documented synergy pairs themselves live in `synergy_pairs.json` (36 sourced, 5 community practice as of site 0.7.8, which added the documented pairs for trusts outside the Trust Guide, such as the Ark Angels and the Serpent Generals).
