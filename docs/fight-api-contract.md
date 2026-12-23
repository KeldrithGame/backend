# Fight API contract

Status: Draft · Issue: KeldrithGame/project#23 · Last change: 2026-12-23

## Purpose

This contract describes how the front-end plays a fight through the back-end. The server is the
only authority in a fight: it computes turn order, damage, heals, monster turns, the end of the
fight and the reward. The client only sends what the player wants to do (an intent) and shows the
state and events the server returns. Front-end, back-end and the front-end mock follow this file.

## General rules

- Every request needs a valid JWT: `Authorization: Bearer <token>`. Without one the server answers
  `401` (no body).
- JSON is camelCase. Enums are strings (`"Attack"`, `"Won"`), never numbers.
- New gameplay routes start with `/api/v1`, as in the architecture explorer (`project` repo).
- Errors are Problem Details (RFC 9457) with a stable `code` ([Error codes](#error-codes)). `400` also
  carries an `errors` object with messages per field; `409` also carries `currentRevision`. The client
  decides by the status code and `code`, never by the text.
- A character or fight that does not exist and one that belongs to another user both give `404`,
  so nobody can find out which ids exist.
- Checks run in the order of the error tables below. The first failed check decides the answer.
- A character has at most one running fight. It stays saved until it ends with `Won`, `Lost` or `Fled`.
  Closing or reloading the page does not end it: the client reads the save and goes on.
- HP and mana are full at the start of every fight.

### Commands and revisions

Every save has a `revision`. Both `POST` requests carry two fields that protect against double and
outdated requests:

- `commandId`: a unique id for one player choice, created by the client. A retry of the same choice
  keeps the same id.
- `expectedRevision`: `state.revision` of the state the player saw when choosing.

An accepted command raises `revision` by exactly 1. The change, the receipt of the command and a reward
are saved in one transaction. A rejected command changes nothing and leaves no receipt.

After `409 DuplicateCommand` or `409 StaleRevision` the client reads the save again. It never changes
`expectedRevision` on its own to send the same choice again.

## Endpoints

| Method | Path                                | Success | Purpose                                         |
| ------ | ----------------------------------- | ------- | ----------------------------------------------- |
| POST   | `/api/v1/characters/{id}/fights`    | `201`   | Start a fight for the own character (temporary) |
| POST   | `/api/v1/fights/{fightId}/actions`  | `200`   | The player takes one action                     |
| GET    | `/api/v1/characters/{id}/adventure` | `200`   | Read the save, e.g. to resume a running fight   |

### Start a fight

`POST /api/v1/characters/{id}/fights`

`{id}` is the `characterId` of the own character.

**Temporary:** as soon as the map exists, a step into an enemy (`POST /api/v1/characters/{id}/steps`)
opens the fight and this endpoint is removed.

#### Request

| Field              | Type    | Required | Meaning                                               |
| ------------------ | ------- | -------- | ----------------------------------------------------- |
| `commandId`        | string  | yes      | See [Commands and revisions](#commands-and-revisions) |
| `expectedRevision` | integer | yes      | See [Commands and revisions](#commands-and-revisions) |
| `npcId`            | string  | yes      | The monster to fight                                  |

```json
{ "commandId": "c11", "expectedRevision": 10, "npcId": "wolf" }
```

#### Response `201`

A [command response](#command-response). `state.fight.status` is `Running`. The first event is
`FightStarted`. If the monster is faster, it has already acted: its turns follow in `events` and
`turn` is above 0.

#### Errors

| #   | Check                                                | Code  | `code`                                 |
| --- | ---------------------------------------------------- | ----- | -------------------------------------- |
| 1   | Valid JWT                                            | `401` | —                                      |
| 2   | Character exists and belongs to the user             | `404` | `Missing`                              |
| 3   | `commandId`, `expectedRevision`, `npcId` are present | `400` | `InvalidAction`                        |
| 4   | `commandId` was not used before by this character    | `409` | `DuplicateCommand` / `CommandIdReused` |
| 5   | `expectedRevision` equals the saved revision         | `409` | `StaleRevision`                        |
| 6   | No fight is running                                  | `409` | `FightActive`                          |
| 7   | Monster with this `npcId` exists                     | `400` | `InvalidAction`                        |

### Take an action

`POST /api/v1/fights/{fightId}/actions`

#### Request

| Field              | Type                 | Required                 | Meaning                                                      |
| ------------------ | -------------------- | ------------------------ | ------------------------------------------------------------ |
| `commandId`        | string               | always                   | See [Commands and revisions](#commands-and-revisions)        |
| `expectedRevision` | integer              | always                   | See [Commands and revisions](#commands-and-revisions)        |
| `type`             | [ActionType](#enums) | always                   | What the player does                                         |
| `skillId`          | string               | for `Skill`              | The skill to use; must be learned by the character           |
| `targetId`         | string               | for `Attack` and `Skill` | `combatantId` of the target. Omitted for `Defend` and `Flee` |

```json
{ "commandId": "c12", "expectedRevision": 11, "type": "Attack", "targetId": "m1" }
```

```json
{
  "commandId": "c12",
  "expectedRevision": 11,
  "type": "Skill",
  "skillId": "shield-bash",
  "targetId": "m1"
}
```

```json
{ "commandId": "c12", "expectedRevision": 11, "type": "Defend" }
```

```json
{ "commandId": "c12", "expectedRevision": 11, "type": "Flee" }
```

Heal and buff skills target the caster: `targetId` is the player's own `combatantId`. Fleeing always
works.

#### Response `200`

A [command response](#command-response). The server has played the player's action **and** all monster
turns that follow, until it is the player's turn again or the fight has ended. `events` lists
everything in time order. When the fight has ended, `state.fight` is `null` and `state.lastOutcome`
holds the result.

#### Errors

| #   | Check                                                                                               | Code  | `code`                                 |
| --- | --------------------------------------------------------------------------------------------------- | ----- | -------------------------------------- |
| 1   | Valid JWT                                                                                           | `401` | —                                      |
| 2   | Fight exists and belongs to the user                                                                | `404` | `Missing`                              |
| 3   | `commandId`, `expectedRevision` and a valid `type` are present                                      | `400` | `InvalidAction`                        |
| 4   | Required fields for the type are present (`skillId` for `Skill`, `targetId` for `Attack` / `Skill`) | `400` | `InvalidAction`                        |
| 5   | `commandId` was not used before by this character                                                   | `409` | `DuplicateCommand` / `CommandIdReused` |
| 6   | `expectedRevision` equals the saved revision                                                        | `409` | `StaleRevision`                        |
| 7   | Fight is `Running`                                                                                  | `409` | `FightOver`                            |
| 8   | The character has learned the skill                                                                 | `400` | `InvalidAction`                        |
| 9   | The character has enough mana for the skill                                                         | `400` | `InvalidAction`                        |
| 10  | The target exists, is alive and fits the action (no attack on oneself)                              | `400` | `InvalidAction`                        |

There is no check "not your turn": a saved running fight always waits for the player.

### Read the save

`GET /api/v1/characters/{id}/adventure`

The client calls it when the fight screen opens, after a reload and after a `409`. It never advances a
fight and never creates a receipt. The response has the same shape as a command response; `events` is
always empty. If `state.fight` is not `null`, the client shows that fight.

| #   | Check                                    | Code  | `code`    |
| --- | ---------------------------------------- | ----- | --------- |
| 1   | Valid JWT                                | `401` | —         |
| 2   | Character exists and belongs to the user | `404` | `Missing` |

### Error codes

| `code`             | Status | Meaning                                                                       |
| ------------------ | ------ | ----------------------------------------------------------------------------- |
| `Missing`          | `404`  | Not found or not owned by the user                                            |
| `InvalidAction`    | `400`  | The request is incomplete or the choice is not allowed; `errors` names fields |
| `DuplicateCommand` | `409`  | This exact command was already accepted                                       |
| `CommandIdReused`  | `409`  | The `commandId` was already used for a different request                      |
| `StaleRevision`    | `409`  | The save has changed since the client read it                                 |
| `FightActive`      | `409`  | Not possible while a fight is running                                         |
| `FightOver`        | `409`  | The fight has already ended                                                   |

```json
{ "status": 409, "code": "StaleRevision", "currentRevision": 16 }
```

## Command response

All three endpoints answer with the same shape:

```json
{
  "state": {},
  "events": []
}
```

- `state`: how the save looks **now** ([AdventureState](#adventurestate)).
- `events`: what happened **through this command**, in time order ([Events](#events)).

### AdventureState

| Field           | Type                              | Meaning                                                                     |
| --------------- | --------------------------------- | --------------------------------------------------------------------------- |
| `revision`      | integer                           | Version of this save. Send it back as `expectedRevision`                    |
| `lastCommandId` | string \| null                    | Last accepted command, `null` before the first one                          |
| `rulesVersion`  | string                            | Which fight rules the server uses                                           |
| `character`     | PlayerCharacterDto                | The current character, including XP and level-ups from finished fights      |
| `fight`         | [FightState](#fightstate) \| null | The running fight, otherwise `null`                                         |
| `lastOutcome`   | [FightState](#fightstate) \| null | The last finished fight (`Won`, `Lost`, `Fled`) until the next fight starts |
| `releaseId`     | string \| null                    | Content version. `null` until the map exists                                |
| `world`         | object \| null                    | Position and visible map objects. `null` until the map exists               |
| `skillTree`     | array \| null                     | Defined by the skills epic (KeldrithGame/project#17). `null` until then     |

### FightState

| Field               | Type                      | Meaning                                                                             |
| ------------------- | ------------------------- | ----------------------------------------------------------------------------------- |
| `fightId`           | integer                   | Id of the fight, used in the action URL                                             |
| `source`            | object                    | `runId`, `levelId`, `placementId` (all `null` until the map exists) and `monsterId` |
| `status`            | [FightStatus](#enums)     | `Running` until the fight ends                                                      |
| `turn`              | integer                   | Number of actions taken by all combatants so far. Starts at 0                       |
| `activeCombatantId` | string \| null            | Whose turn it is: always the player while `Running`, `null` after the end           |
| `preview`           | string[]                  | The next six `combatantId`s, starting with the current turn. Empty after the end    |
| `legalActions`      | LegalAction[]             | What the player can do now (`type`, `skillId?`, `targetId?`). Empty after the end   |
| `combatants`        | [Combatant](#combatant)[] | All fighters, the player first                                                      |
| `reward`            | [Reward](#reward) \| null | Set only when `status` is `Won`                                                     |

The client builds its buttons from `legalActions` and the turn-order bar from `preview`, so it needs no
fight rules of its own. The server still checks every action.

```json
{
  "fightId": 17,
  "source": { "runId": null, "levelId": null, "placementId": null, "monsterId": "wolf" },
  "status": "Running",
  "turn": 4,
  "activeCombatantId": "p1",
  "preview": ["p1", "m1", "p1", "m1", "m1", "p1"],
  "legalActions": [
    { "type": "Attack", "targetId": "m1" },
    { "type": "Defend" },
    { "type": "Skill", "skillId": "shield-bash", "targetId": "m1" },
    { "type": "Flee" }
  ],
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

| Field                   | Type    | Meaning                                                                       |
| ----------------------- | ------- | ----------------------------------------------------------------------------- |
| `xpGained`              | integer | XP from the monster                                                           |
| `levelsGained`          | integer | Number of level-ups, can be more than 1. 0 = no level-up                      |
| `newLevel`              | integer | Level after the fight                                                         |
| `skillPointsGained`     | integer | One per level-up                                                              |
| `attributePointsGained` | integer | Attribute points from level-ups. 0 until they exist (KeldrithGame/project#22) |

`reward` is `null` while the fight runs and when it ends with `Lost` or `Fled`. The updated character is
in `state.character`; the combatants in `lastOutcome` keep the values from the fight.

## Events

An event is one thing that happened. The field `type` decides which other fields the event has
(a discriminated union). The client plays the events in order, e.g. as fight log lines.

| `type`         | Fields                                                   | Meaning                                                                            |
| -------------- | -------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `FightStarted` | `fightId`                                                | A new fight begins                                                                 |
| `Damage`       | `actorId`, `targetId`, `amount`, `critical`, `skillId?`  | `actorId` hit `targetId` for `amount` HP. Without `skillId` it was a normal attack |
| `Heal`         | `actorId`, `targetId`, `amount`, `skillId`               | `targetId` got back `amount` HP (the HP really restored, can be 0 at full HP)      |
| `Buff`         | `actorId`, `targetId`, `attackGained`, `skillId`         | `targetId` gained `attackGained` attack for the rest of the fight                  |
| `Defend`       | `actorId`                                                | `actorId` defends until its next turn (incoming damage halved)                     |
| `Defeated`     | `combatantId`                                            | `combatantId` has 0 HP; ends the fight in 1 vs 1                                   |
| `FightEnded`   | `fightId`, `status`                                      | The fight ended with `Won`, `Lost` or `Fled`                                       |
| `LevelUp`      | `newLevel`, `skillPointsGained`, `attributePointsGained` | One level-up through the reward                                                    |

`critical` is always `false` until crits exist (KeldrithGame/project#16).

Example: the events of the response that led to the state above. The wolf is faster, so it acted once
at the start (`turn` 1). Then the player sent Shield Bash, and the wolf acted twice
before it was the player's turn again (`turn` 4).

```json
[
  {
    "type": "Damage",
    "actorId": "p1",
    "targetId": "m1",
    "amount": 14,
    "critical": false,
    "skillId": "shield-bash"
  },
  {
    "type": "Damage",
    "actorId": "m1",
    "targetId": "p1",
    "amount": 13,
    "critical": false,
    "skillId": "bite"
  },
  { "type": "Damage", "actorId": "m1", "targetId": "p1", "amount": 7, "critical": false }
]
```

## Enums

| Enum        | Values                                                                                  |
| ----------- | --------------------------------------------------------------------------------------- |
| FightStatus | `Running`, `Won`, `Lost`, `Fled`                                                        |
| ActionType  | `Attack`, `Defend`, `Skill`, `Flee`                                                     |
| Team        | `Player`, `Monster`                                                                     |
| EventType   | `FightStarted`, `Damage`, `Heal`, `Buff`, `Defend`, `Defeated`, `FightEnded`, `LevelUp` |
| SkillType   | `Damage`, `Heal`, `Buff`                                                                |

## Storage

- `Adventures`: one row per character with `revision`, `lastCommandId` and `lastOutcomeFightId`. Created
  in a minimal form with KeldrithGame/project#25; the map epic adds position and release later.
  Existing characters get a row with revision 0 in the migration, new ones together with the character.
- `Commands`: one receipt per accepted command (`characterId` + `commandId`, digest of the request,
  applied revision).
- `Fights`: `runId`, `levelId` and `placementId` stay empty until the map exists.

## Planned extensions

- **Map:** a step into an enemy opens the fight; the start endpoint is removed. `world`, `releaseId` and
  `source` get values.
- **Stats** (KeldrithGame/project#16): new stats (Strength, Agility, Focus, Endurance, Intelligence,
  Wisdom); `critical` can be `true`, and new events `Miss` / `Dodge`.
- **Status effects** (KeldrithGame/project#27): `effects[]` per combatant (`effectId`, `sourceId`, `stacks`,
  `remaining`), events `EffectApplied` and `Tick`.
- **Regeneration** (KeldrithGame/project#28): event `Regen` (`actorId`, `resource`: `hp` or `mana`, `amount`) at
  the start of each own turn; no event when nothing was restored.
- **More fighters / PvP:** more entries in `combatants`, more `Team` values; `targetId` already exists.

## Changelog

- 2026-12-23: aligned with the architecture explorer: `/api/v1` routes,
  `commandId` + `expectedRevision` instead of `turn` in requests, error codes, running fights continue after a
  reload (no `Cancelled`), `GET /adventure`, `levelsGained` + `attributePointsGained` instead of `leveledUp` and
  `character` in the reward, `preview` and `legalActions`, event names of the explorer.
- 2026-12-12: first draft.
