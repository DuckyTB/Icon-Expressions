# Icon-Expressions
Your geometry dash icon is now animated!
# Icon Expressions — about

A Geode mod that swaps the cubes sprite for hand-drawn expression artwork.

## How it works

A GD cube icon is drawn as two stacked sprites: the body (`m_iconSprite`, tinted with your
colour 1) and the eye pupil (`m_iconSpriteSecondary`, tinted with colour 2). For cube 75 the
game's own frames are:

| layer | frame | size |
| --- | --- | --- |
| body | `player_75_001.png` | 30x30 points |
| pupil | `player_75_2_001.png` | 14x14, offset `{0,15}` |

The drawn expressions already contain the eye, so the mod:

1. swaps `m_iconSprite`'s display frame for one of the drawn faces,
2. forces that sprite's colour to white so the artwork isn't tinted,
3. hides `m_iconSpriteSecondary` so the game's pupil doesn't show through,
4. gives `m_iconSpriteWhitener` the same frame so the game's flash effect keeps the
   right silhouette.

Steps 2 and 3 are reasserted every frame in `update`, because the game re-applies player
colours whenever they change.

### Art size and scaling

The art is shipped at its native **128x128**, copied from `F:\Icon 75` with no resampling.
Geode treats a source sprite as the UHD (4x) variant and halves it for the 2x and 1x
versions, so the frames come out 128/64/32 px — i.e. **32 points** at any texture quality,
where the game's own cube frame is **30 points**.

That 32/30 difference is corrected at runtime rather than by resizing the files, so the
original pixels are preserved. The correction is applied *on top of* whatever scale the icon
sprite already has (`m_baseScale * m_scaleFix`, tracked per axis), because the game shrinks
this sprite when the cube rides inside a ship or UFO, and mods like Jelly Cube squash it. Any
scale value the mod didn't write itself is treated as somebody else's intent and becomes the
new base.

### Playing nicely with other icon mods

`MoreIcons` and `MegaHack` hook `PlayerObject::updatePlayerFrame` and `PlayerObject::update`
too, and re-apply the game's own frame every frame. On first release this caused the face to
strobe and the death expression to never appear. Two things fix it:

1. `onModify` sets both hooks to `Priority::VeryLatePost`, so this mod's post-original code
   runs after every other mod's.
2. `enforceExpression()` re-asserts the frame, colour, pupil visibility and scale **every
   frame** rather than only when the expression changes, and it cheaply no-ops when nothing
   has been overwritten (it compares texture pointer and texture rect first).

If a future conflict shows up, the log at `geode/logs/` lists which mods hook what — grep for
`Enabled PlayerObject::`.

## Building

The environment is already set up (`GEODE_SDK` points at the SDK, the CLI is on PATH). From
this folder:

```bash
geode build
```

That compiles, packages, and installs the `.geode` into the Geometry Dash mods folder.
**Geometry Dash must be closed** — restart it to pick up a new build.

## Two traps worth remembering

**`PlayerObject::update`'s `dt` is not real time.** The game passes a constant `0.25` and
calls it several times per frame — it's a physics step, not seconds elapsed. Counting a timer
down with it drains it roughly 60x too fast, which made the first blink build toggle the eye
every single frame. All expression timing therefore runs off `std::chrono::steady_clock`.

**The game fades the player on death, it doesn't hide it.** Logging showed the node staying
visible with opacity dropping 255 → 233 → 212 → 191. Forcing visibility alone does nothing;
the dead face has to be pinned at full opacity for the hold, then handed back.

**Settings defaults only apply once.** Geode writes the resolved values to
`%LOCALAPPDATA%\GeometryDash\geode\mods\<id>\settings.json` on first run. Editing `default`
in `mod.json` afterwards changes nothing for anyone who has already run the mod — edit that
file (with the game closed) or change it in the in-game settings UI.



