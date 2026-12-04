# HOSHITOURANAI Relocation Chart

Release source with annual ephemeris loading. Compare natal and relocated charts, including
house cusps, angles and selected celestial points. The browser computes
the comparison and exports a 1920 × 1080 PNG.

## Build and verify

Use Python 3.12 or later. Keep the three input archives inside `inputs/`
as supplied. The build verifies the input archive hashes and the list
and SHA-256 of all 1,071 static output files.

```sh
python3 restore.py restored
python3 -m http.server 8000 --directory restored/dist
```

Open http://127.0.0.1:8000/ in a browser. Restore into a fresh directory
on each build. The Cloudflare Pages output directory for a dedicated
project is `restored/dist`.

The integration test requires Node.js and `@napi-rs/canvas` 0.1.100:

```sh
node restored/tests/relocation-preview.mjs restored/dist
```

The checks cover charts, time and location inputs, aspect modes,
retrograde marks, house systems, house cusps and PNG encoding. Device
behavior for the simulated browser controls requires separate testing.

Run `node restored/check-yearly.mjs` to compare annual data with the original segments.

## Source and notices

The base is the HOSHITOURANAI Common Engine v1.3.0 LOCKED input kit.
Source, reproducible data inputs and their notices are bundled in
`inputs/`; the relocation application and derived-data scripts are
in `site/`. See `LICENSE` and
`site/dist/engine/SWISS-LICENSE.txt`. Source and deployed assets should
identify the same revision. The HOSHITOURANAI name and logo are brand
assets.

## Production integration

The alignment rule in `site/dist/style.css` is synchronized with the
[locked website release](https://github.com/hoshitouranai/hoshitouranai-website/tree/6c6ab51261185b60d5f06750d3554a84491e3916).
`restore.py` copies this stylesheet from `site/dist/` and checks the
rebuilt distribution against `DIST_SHA256SUMS.txt`.

The dedicated release has its own browser entry point and renderer.
To reproduce the official website, restore the full locked website and
serve its `public/` directory. The relocation host files are in
`public/apps/horoscope-relocation/`. Keep `public/apps/shared/` available
at the same relative path for shared wheel controls, degree display,
and personal data storage. The production app mounts its degree toggle
before the two-chart grid. Its entry point and shared dependencies
must come from the same website revision.

The bundled Common Engine v1.3.0 supplies the pinned base data for the
standalone restoration. The alignment is a relocation host stylesheet
rule. See the [website release and archive record](https://github.com/hoshitouranai/hoshitouranai-website/blob/224c5402e93d00a1620b2a3759c54f941c31640b/docs/releases/2026-12-05-relocation-alignment.md)
for the complete website archive, checksums, and verification.
