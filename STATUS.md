# Sholat Face — Status

Last updated: 2026-12-01

## Versions
| Version | Status | Notes |
|---|---|---|
| 1.0 | Live | Forerunner 955 only |
| 1.1.0 | Live | 42 round devices (MIP + AMOLED), scaled layout, AMOLED always-on |
| 1.1.1 | Live (approved 2026-12-01) | Fix for devices without vector fonts + countdown position |

- Store: https://apps.garmin.com/apps/24717b2d-d13f-449a-9e94-3e1ff21bcc09
- App ID (manifest): `5a1e7c3d9b2f4e6a8c0d1f2e3a4b5c6d`
- Website: https://karyakangai.com/sholat (repo `karyakangai-web`, files in `public/sholat/files/`)

## Build
```bash
export PATH=$PATH:/home/claude/sdk/sdk93/bin          # Connect IQ SDK 9.3
# one device
monkeyc -f monkey.jungle -d fr955 -o bin/SholatFace.prg -y <developer_key.der> -r
# store package (.iq, all devices)
monkeyc -f monkey.jungle -e -o bin/SholatFace.iq -y <developer_key.der> -r
```
- Always sign with the SAME developer key (kept outside the repo, never commit it).
- Device definitions: `~/.Garmin/ConnectIQ/Devices/` (simulator does not run here; no fonts).

## Layout notes
- Design is drawn for 260 px; `z(v)` scales every coordinate. Never pass raw numbers to draw calls.
- Bitmap fonts per resolution in `resources-round-WxW/fonts/` (Bebas Neue for time/data, Roboto Condensed for text). Regenerate with `tools/mkfont.py` and `tools/mktext.py`.
- Two layouts:
  - **Vector fonts available** (fr955, fenix, epix, fr265, venu3/4 …): prayer ring drawn with `drawRadialText`.
  - **No vector fonts** (vivoactive 5, venu 2/2S/2 Plus, fr255 family, instinct 3 AMOLED): straight rows — next prayer on top, other four in two rows at the bottom; Hijri date hidden.
- `tools/preview.py` and `tools/fbpreview.py` render PNG previews of both layouts.

## Open items
- [x] Garmin approval of 1.1.1 (live 2026-12-01)
- [ ] Update `.prg` downloads on karyakangai.com/sholat to 1.1.1 (keep fr955 file as the tested 1.0 build)
- [ ] Store description: paste updated text from `store/listing.md` into the Connect IQ listing (Hijri hidden on non-vector-font watches)
- [ ] GitHub Releases + download counter (branch `sholat-github-releases` in karyakangai-web, unmerged)
- [ ] Not yet tested on real hardware: vivoactive 5 layout after 1.1.1
