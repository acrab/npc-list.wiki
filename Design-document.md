NPCList is intended to aid the GM in tracking NPC-player interactions in an RPG. It is intended to be generic, supporting any ruleset you choose to use.

GM should be able to:
- Create NPCs with as little or as much detail as required
   - Use random generators for rapid creation
   - Enter custom details to tailor characters to your campaign
   - Fill in additional details when needed
- Track NPCs as part of a Campaign, including
   - Location (Castle Ruins, Waterdeep Sewers, ...)
   - Status (Alive, Dead, Possessed by demons, ...)
- Share NPCs between multiple Campaigns
-- Or copy NPC data from one Campaign to another
- Share restricted NPC details with players
- Import pre-generated NPC sets from an external source.
- Work with any ruleset

## Campaign
A campaign is used to track a specific game. It collects all NPCs within that game, and allows game specific notes and statuses to be recorded.

## NPC
An NPC is a set of data relating to a single character in the game.
- Name (free text, short)
- Description (free text, long)
- Location (defined list, for faster lookup)
- Tags (multiple, defined list, for faster lookup)
NPCs should be searchable by any of these fields.

## Tags
A tag is a user-defined string. They can be associated with one or more NPCs, and NPCs can have any number of tags.

## Location
A location is a special case of Tag.
Potential for hierarchical behaviour/other special treatment (e.g. Region->City->District->Building)