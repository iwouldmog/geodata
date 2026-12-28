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

## This build - v2026.12.28-2228


built 2026-12-28T22:28:30.244Z with geodata-studio `9c213a3`

### geoip.dat

6 categories · 156,695 entries · 2.02 MB · sha256 `1a6b867cfe0f133d735300db14746820e71d806c7c2a5600139a7d582c177cfb`

```
~ DIRECT — 36,288 -> 22,134 (+1,480 / -15,634)
```

### geosite.dat

24 categories · 3,946 entries · 0.09 MB · sha256 `a86406429fa3feee0be046486f0fbcae8d60e47c48feeeb9734385e8de227432`

```
no change
```
