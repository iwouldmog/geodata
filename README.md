# geodata

Merged `geoip.dat` and `geosite.dat` for Xray / V2Ray, rebuilt automatically.
This repo carries **only the output**. It is force-pushed on every build, so its
branch has no history worth reading - the releases are the history.

## URLs

From the release CDN. Prefer these: no per-IP rate limit, no stale cache.

    https://github.com/iwouldmog/geodata/releases/latest/download/geoip.dat
    https://github.com/iwouldmog/geodata/releases/latest/download/geosite.dat

Straight off the branch, if you would rather pin to `main`:

    https://raw.githubusercontent.com/iwouldmog/geodata/main/geoip.dat
    https://raw.githubusercontent.com/iwouldmog/geodata/main/geosite.dat

Drop them in `/usr/local/share/xray/` and reference them as `geoip:direct`,
`geosite:category-ru`, `geosite:category-ads` and so on.

## This build - v2026.12.18-1245


built 2026-12-18T12:45:26.784Z with geodata-studio `184e360`

### geoip.dat

6 categories · 171,004 entries · 2.15 MB · sha256 `6864017e27072a7a4adb861c8db5394ca127a6e78714700fd361610821aa3db6`

```
~ DIRECT — 36,440 -> 36,443 (+29 / -26)
```

### geosite.dat

24 categories · 3,946 entries · 0.09 MB · sha256 `a86406429fa3feee0be046486f0fbcae8d60e47c48feeeb9734385e8de227432`

```
no change
```
