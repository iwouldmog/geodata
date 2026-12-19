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

## This build - v2026.12.19-1207


built 2026-12-19T12:07:38.118Z with geodata-studio `184e360`

### geoip.dat

6 categories · 171,001 entries · 2.15 MB · sha256 `7201e11ffd5ff7738599aa31a45178675aff3e1392f6594823f1b65b14144362`

```
~ DIRECT — 36,443 -> 36,440 (+12 / -15)
```

### geosite.dat

24 categories · 3,946 entries · 0.09 MB · sha256 `a86406429fa3feee0be046486f0fbcae8d60e47c48feeeb9734385e8de227432`

```
no change
```
