# Compatibility samples

The shared [deckstring vectors](deckstrings.json) store the original input,
expected DBF IDs and counts, and a canonical code when re-encoding changes the
bytes. Tests run offline on all four implementations.

## Reign of the Black Empire

| Vector | Source | What the test preserves |
| --- | --- | --- |
| `standard-assemble` | [Chef Druid, Dec 12, 2026](https://hearthstone-decks.net/chef-druid-9-legend-unknown-score-24-4/) | Steward of the Vale in the main deck. Choices made during play are absent from the code. |
| `standard-cthun` | [C’Thun Druid, Dec 19, 2026](https://hearthstone-decks.net/cthun-druid-20-legend-unknown-score-12-5/) | C’Thun, Eye of the Empire and its supporting cards. |
| `standard-herald` | [Herald Blood Death Knight, Dec 21, 2026](https://hearthstone-decks.net/herald-blood-death-knight-226-legend-unknown-score-8-6/) | Deathwing, Worldbreaker and the Old Gods in one list. |
| `wild-multiple-sideboard-owners` | [Clone Mech Paladin, Dec 20, 2026](https://hearthstone-decks.net/clone-mech-paladin-108-legend-nikita163-score-113-42/) | Three entries for Zilliax Deluxe 3000 and one for Commander Beatrix. Canonical encoding sorts by owner, then by card ID. |

The [wire contract](../spec/README.md) defines ordering and legacy inputs.
The [API vectors](api.json) cover validation and normalization. The
[export vectors](exports.json) cover clipboard text and display names.
