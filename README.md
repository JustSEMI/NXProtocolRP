# NXProtocol

Java Edition resource pack for `NXTab` (Minecraft 1.21.11 to 26.4.1, `min_format: [75, 0]`, `max_format: [104, 0]`).

- Zip: `dist/NXProtocol-v2.zip` (`36,487` bytes)
- SHA-1: `1d34ea5efcd0e66440c28d329f5ab3aa5b862db1`
- Negative space glyphs (`\uF801`..`\uF80C`, `\uF821`..`\uF828`) are included for GUI offsets.

## Unicode Map

| Codepoint | File | Height / Ascent | `NXTab` key |
| --- | --- | --- | --- |
| `\uE000` | `logo_tab.png` | `28 / 22` | `{glyph:logo}` |
| `\uE001` | `icon_rank.png` | `9 / 8` | `{glyph:rank}` |
| `\uE002` | `icon_bal.png` | `9 / 8` | `{glyph:bal}` |
| `\uE003` | `icon_claims.png` | `9 / 8` | `{glyph:claims}` |
| `\uE004` | `icon_quest.png` | `9 / 8` | `{glyph:quest}` |
| `\uE005` | `icon_homes.png` | `9 / 8` | `{glyph:homes}` |
| `\uE006` | `icon_online.png` | `9 / 8` | `{glyph:online}` |
| `\uE007` | `icon_ping.png` | `9 / 8` | `{glyph:ping}` |
| `\uE008` | `icon_tps.png` | `9 / 8` | `{glyph:tps}` |
| `\uE009` | `icon_world.png` | `9 / 8` | `{glyph:world}` |
| `\uE00A` | `icon_time.png` | `9 / 8` | `{glyph:time}` |
| `\uE00B` | `logo_sb.png` | `14 / 11` | `{glyph:logo_sb}` |
| `\uE00C` | `divider.png` | `5 / 4` | `{glyph:divider}` |
| `\uE010` | `badge_default.png` | `10 / 8` | `badge_default` |
| `\uE011` | `badge_vip.png` | `10 / 8` | `badge_vip` |
| `\uE012` | `badge_mvp.png` | `10 / 8` | `badge_mvp` |
| `\uE013` | `badge_staff.png` | `10 / 8` | `badge_staff` |
| `\uE014` | `badge_admin.png` | `10 / 8` | `badge_admin` |
| `\uE015` | `badge_owner.png` | `10 / 8` | `badge_owner` |
| `\uE020`..`\uE029` | `logo_tab_0..9.png` | `28 / 22` | `{glyph_anim:logo_tab}` |
| `\uE030`..`\uE039` | `logo_sb_0..9.png` | `14 / 11` | `{glyph_anim:logo_sb}` |

Keep `&#FFFFFF` in front of each bitmap glyph in `config.toml` so Minecraft leaves the PNG colors alone.

## Server Setup

Add this to `pumpkin.toml`:

```toml
[resource_pack.java]
enabled = true
url = "https://raw.githubusercontent.com/JustSEMI/NXProtocolRP/main/dist/NXProtocol-v2.zip"
sha1 = "1d34ea5efcd0e66440c28d329f5ab3aa5b862db1"
prompt_message = "NXProtocol Resource Pack"
force = false
```

Other download URLs if needed:
- GitHub Releases: `https://github.com/JustSEMI/NXProtocolRP/releases/download/v1.1.0/NXProtocol-v2.zip`
- GitHub Pages: `https://justsemi.github.io/NXProtocolRP/dist/NXProtocol-v2.zip`

Then set `enabled = true` under `[glyphs]` in `plugins/data/nxtab/config.toml` and run `/nxtab reload`. Bedrock clients ignore Java font providers and automatically fall back to `[glyphs.fallback]`.
