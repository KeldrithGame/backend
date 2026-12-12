# Fight API contract

Status: Draft · Issue: KeldrithGame/project#23 · Last change: 2026-12-12

## Purpose

This contract describes how the front-end plays a fight through the back-end. The server is the
only authority in a fight: it computes turn order, damage, heals, monster turns, the end of the
fight and the reward. The client only sends what the player wants to do (an intent) and shows the
state and events the server returns. Front-end, back-end and the front-end mock follow this file.

## General rules

- Every request needs a valid JWT: `Authorization: Bearer <token>`. Without one the server answers
  `401` (no body).
- JSON is camelCase. Enums are strings (`"Attack"`, `"Won"`), never numbers.
- Errors are Problem Details (RFC 9457). `400` carries an `errors` object with messages per field;
  `409` carries a `detail` text for debugging. The client decides by the status code, never by the text.
- A character or fight that does not exist and one that belongs to another user both give `404`,
  so nobody can find out which ids exist.
- Checks run in the order of the error tables below. The first failed check decides the answer.
- A character has at most one running fight. Starting a new fight cancels the running one
  (status `Cancelled`, no reward). Closing or reloading the page is not detected; the next start
  cancels the old fight.
- HP and mana are full at the start of every fight.

## Endpoints

| Method | Path                            | Success | Purpose                             |
| ------ | ------------------------------- | ------- | ----------------------------------- |
| POST   | `/api/characters/{id}/fights`   | `201`   | Start a fight for the own character |
| POST   | `/api/fights/{fightId}/actions` | `200`   | The player takes one action         |

### Start a fight

`POST /api/characters/{id}/fights`

`{id}` is the `characterId` of the own character.

#### Request

| Field   | Type   | Required | Meaning                                                                                                 |
| ------- | ------ | -------- | ------------------------------------------------------------------------------------------------------- |
| `npcId` | string | yes      | The monster to fight. Temporary: will be replaced by a server-issued `encounterId` once the map exists. |

```json
{ "npcId": "wolf" }
```

#### Response `201`

A [fight response](#fight-response). `status` is `Running`. If the monster is faster, it has already
acted: its turns are in `events` and `turn` is above 0. Otherwise `events` is empty.

#### Errors

| #   | Check                                    | Code  | `errors` field |
| --- | ---------------------------------------- | ----- | -------------- |
| 1   | Valid JWT                                | `401` | —              |
| 2   | Character exists and belongs to the user | `404` | —              |
| 3   | `npcId` is present and not empty         | `400` | `npcId`        |
| 4   | Monster with this `npcId` exists         | `400` | `npcId`        |

A running fight of the character is not an error: it becomes `Cancelled` and the new fight starts.

### Take an action

`POST /api/fights/{fightId}/actions`

#### Request

| Field      | Type                 | Required                 | Meaning                                                                                        |
| ---------- | -------------------- | ------------------------ | ---------------------------------------------------------------------------------------------- |
| `type`     | [ActionType](#enums) | always                   | What the player does                                                                           |
| `skillId`  | string               | for `Skill`              | The skill to use; must be learned by the character                                             |
| `targetId` | string               | for `Attack` and `Skill` | `combatantId` of the target. Ignored for `Defend` and `Flee`                                   |
| `turn`     | integer              | always                   | `state.turn` of the last response the client got. Protects against double or outdated requests |

```json
{ "type": "Attack", "targetId": "m1", "turn": 1 }
```

```json
{ "type": "Skill", "skillId": "shield-bash", "targetId": "m1", "turn": 1 }
```

```json
{ "type": "Defend", "turn": 4 }
```

```json
{ "type": "Flee", "turn": 7 }
```

Heal and buff skills target the caster: `targetId` is the player's own `combatantId`.

#### Response `200`

A [fight response](#fight-response). The server has played the player's action **and** all monster
turns that follow, until it is the player's turn again or the fight has ended. `events` lists
everything in time order. When `status` is `Won`, `reward` is set.

#### Errors

| #   | Check                                                                                               | Code  | `errors` field                     |
| --- | --------------------------------------------------------------------------------------------------- | ----- | ---------------------------------- |
| 1   | Valid JWT                                                                                           | `401` | —                                  |
| 2   | Fight exists and belongs to the user                                                                | `404` | —                                  |
| 3   | `type` is present and a valid ActionType                                                            | `400` | `type`                             |
| 4   | `turn` is present                                                                                   | `400` | `turn`                             |
| 5   | Required fields for the type are present (`skillId` for `Skill`, `targetId` for `Attack` / `Skill`) | `400` | `skillId` / `targetId`             |
| 6   | Fight is `Running`                                                                                  | `409` | — (`detail`: "The fight is over.") |
| 7   | `turn` equals the server's current turn                                                             | `409` | — (`detail`: "Outdated turn.")     |
| 8   | It is the player's turn                                                                             | `409` | — (`detail`: "Not your turn.")     |
| 9   | The character has learned the skill                                                                 | `400` | `skillId`                          |
| 10  | The character has enough mana for the skill                                                         | `400` | `skillId`                          |
| 11  | The target exists, is alive and fits the action (no attack on oneself)                              | `400` | `targetId`                         |

A failed check never changes the fight.

## Fight response

Both endpoints answer with the same shape:

```json
{
  "state": {},
  "events": []
}
```

- `state`: how the fight looks **now** ([FightState](#fightstate)).
- `events`: what happened **since the last request**, in time order ([Events](#events)).

### FightState

| Field               | Type                      | Meaning                                                                    |
| ------------------- | ------------------------- | -------------------------------------------------------------------------- |
| `fightId`           | integer                   | Id of the fight, used in the action URL                                    |
| `status`            | [FightStatus](#enums)     | `Running` until the fight ends                                             |
| `turn`              | integer                   | Number of actions taken by all combatants so far. Starts at 0              |
| `activeCombatantId` | string                    | Whose turn it is. While `Running`, this is always the player in a response |
| `combatants`        | [Combatant](#combatant)[] | All fighters, the player first                                             |
| `reward`            | [Reward](#reward) \| null | Set only when `status` is `Won`                                            |

```json
{
  "fightId": 17,
  "status": "Running",
  "turn": 4,
  "activeCombatantId": "p1",
  "combatants": [
    {
      "combatantId": "p1",
      "team": "Player",
      "name": "Niko",
      "level": 3,
      "hp": 33,
      "mana": 20,
      "stats": {
        "maxHp": 60,
        "maxMana": 30,
        "attack": 12,
        "defense": 5,
        "speed": 8
      },
      "defending": false,
      "skills": [
        {
          "skillId": "shield-bash",
          "name": "Shield Bash",
          "description": "Shield Bash: a damage skill.",
          "type": "Damage",
          "power": 8,
          "manaCost": 10
        }
      ]
    },
    {
      "combatantId": "m1",
      "team": "Monster",
      "name": "Wolf",
      "level": 2,
      "hp": 66,
      "mana": 10,
      "stats": {
        "maxHp": 80,
        "maxMana": 15,
        "attack": 12,
        "defense": 6,
        "speed": 13
      },
      "defending": false,
      "skills": [
        {
          "skillId": "bite",
          "name": "Bite",
          "description": "Sharp teeth.",
          "type": "Damage",
          "power": 6,
          "manaCost": 5
        },
        {
          "skillId": "howl",
          "name": "Howl",
          "description": "A howl that raises attack.",
          "type": "Buff",
          "power": 3,
          "manaCost": 10
        }
      ]
    }
  ],
  "reward": null
}
```

### Combatant

| Field         | Type           | Meaning                                                                                                                                                                   |
| ------------- | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `combatantId` | string         | Id of the fighter **in this fight** (`p1`, `m1`, …). Not the `characterId` or `npcId`: two wolves in one fight need different ids                                         |
| `team`        | [Team](#enums) | Which side the fighter is on                                                                                                                                              |
| `name`        | string         | Display name                                                                                                                                                              |
| `level`       | integer        | Level                                                                                                                                                                     |
| `hp`          | integer        | Current HP, 0 = defeated                                                                                                                                                  |
| `mana`        | integer        | Current mana                                                                                                                                                              |
| `stats`       | StatsDto       | `maxHp`, `maxMana`, `attack`, `defense`, `speed` (same type as in the class and character endpoints). `attack` includes active buffs                                      |
| `defending`   | boolean        | True from a `Defend` until the fighter's next turn                                                                                                                        |
| `skills`      | SkillBase[]    | Learned skills (player) or monster skills, same fields as in the game data endpoints. The client uses them for the skill buttons and to show skill names in the fight log |

Monster values (HP, mana, stats, skills) are visible to the player on purpose.

### Reward

Same fields as the reward of the removed `fight-results` endpoint.

| Field               | Type               | Meaning                                |
| ------------------- | ------------------ | -------------------------------------- |
| `xpGained`          | integer            | XP from the monster                    |
| `leveledUp`         | boolean            | True if at least one level-up happened |
| `newLevel`          | integer            | Level after the fight                  |
| `skillPointsGained` | integer            | One per level-up                       |
| `character`         | PlayerCharacterDto | The updated character                  |

`reward` is `null` while the fight runs and when it ends with `Lost`, `Fled` or `Cancelled`.

## Events

An event is one thing that happened. The field `type` decides which other fields the event has
(a discriminated union). The client plays the events in order, e.g. as fight log lines.

| `type`     | Fields                                           | Meaning                                                                            |
| ---------- | ------------------------------------------------ | ---------------------------------------------------------------------------------- |
| `Damage`   | `actorId`, `targetId`, `amount`, `skillId?`      | `actorId` hit `targetId` for `amount` HP. Without `skillId` it was a normal attack |
| `Heal`     | `actorId`, `targetId`, `amount`, `skillId`       | `targetId` got back `amount` HP (the HP really restored, can be 0 at full HP)      |
| `Buff`     | `actorId`, `targetId`, `attackGained`, `skillId` | `targetId` gained `attackGained` attack for the rest of the fight                  |
| `Defend`   | `actorId`                                        | `actorId` defends until its next turn (incoming damage halved)                     |
| `Fled`     | `actorId`                                        | `actorId` ran away; the fight ends with `Fled`                                     |
| `Defeated` | `combatantId`                                    | `combatantId` has 0 HP; ends the fight in 1 vs 1                                   |

Example: the events of the response that led to the state above. The wolf is faster, so it acted once
at the start (`turn` 1). Then the player sent Shield Bash with `turn: 1`, and the wolf acted twice
before it was the player's turn again (`turn` 4).

```json
[
  {
    "type": "Damage",
    "actorId": "p1",
    "targetId": "m1",
    "amount": 14,
    "skillId": "shield-bash"
  },
  {
    "type": "Damage",
    "actorId": "m1",
    "targetId": "p1",
    "amount": 13,
    "skillId": "bite"
  },
  { "type": "Damage", "actorId": "m1", "targetId": "p1", "amount": 7 }
]
```

## Enums

| Enum        | Values                                                 |
| ----------- | ------------------------------------------------------ |
| FightStatus | `Running`, `Won`, `Lost`, `Fled`, `Cancelled`          |
| ActionType  | `Attack`, `Defend`, `Skill`, `Flee`                    |
| Team        | `Player`, `Monster`                                    |
| EventType   | `Damage`, `Heal`, `Buff`, `Defend`, `Fled`, `Defeated` |
| SkillType   | `Damage`, `Heal`, `Buff`                               |

## Planned extensions

These come later and only **add** fields, events or enum values; nothing above changes its meaning.

- **Map:** `encounterId` (issued by the server) replaces `npcId` in the start request.
- **Stats** (KeldrithGame/project#16): new stats (Strength, Agility, Focus, Endurance, Intelligence,
  Wisdom) in `stats`; events may get `crit`, and new events `Miss` / `Dodge`.
- **Status effects** (KeldrithGame/project#27): `effects[]` per combatant (type, strength, remaining
  turns), events `EffectApplied`, `EffectTick`, `EffectExpired`.
- **Regeneration** (KeldrithGame/project#28): event `Regen` (`combatantId`, `hp`, `mana`) at the start
  of each own turn; no event when nothing was restored.
- **More fighters / PvP:** more entries in `combatants`, more `Team` values; `targetId` already exists.

## Changelog

- 2026-12-12: first draft.
