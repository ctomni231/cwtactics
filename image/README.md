# Image Format

The image naming convention and the ID lists that used to live here have moved to the
Custom Wars Tactics spec:

- **Image naming, folders, fallbacks and connection lookup:** `projects/cwt/docs/12-assets.md`
- **Object, faction, weather and group IDs:** `projects/cwt/docs/13-id-catalog.md`

Short version:

```
image/<tileset>/<category>(<weather>)/<Tileset>_<ObjectID>[(<Connects>)][_<Faction>][-<Direction>][$<8-way> | !<list>].png
```

- All uppercase. `$` = 8-way connections in the order N, S, W, E, NW, NE, SW, SE; `~` = wildcard.
- `!` = list connections (replaces `%`, which breaks URLs), e.g. `!OX-1Y0`.
- Fallbacks: weather `C`, faction `OS`, tileset `CWT`.
- Rules, stats and unit groups live in the JSON data files, not in file names.

The previous version of this file is in git history.
