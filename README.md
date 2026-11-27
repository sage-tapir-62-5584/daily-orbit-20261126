# The Daily Orbit — 26 November 2026

[![make.fun bounty](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126?ref=75k23xv8)
[![make.fun rank](https://make.fun/badge/news-image-20261126/sage-tapir-62-5584/daily-orbit-20261126/rank.svg)](https://make.fun/bounty/news-image-20261126/leaderboard)
[![make.fun reward](https://make.fun/badge/news-image-20261126/sage-tapir-62-5584/daily-orbit-20261126/reward.svg)](https://make.fun/bounty/news-image-20261126/leaderboard)

One image that sums up the world's news of Thursday 26 November 2026 —
[make.fun bounty: "Sum up 26 November's world news in one image"](https://make.fun/bounty/news-image-20261126?ref=75k23xv8).

## The day in the picture

- **Lead story:** Iranian drones strike a Kuwaiti air-defence site, killing two Italian technicians; Kuwait blames Iran, Tehran denies any role.
- Houthis hit Saudi Aramco's Jazan refinery; Saudi air defences intercept missiles fired at Riyadh.
- Ukrainian drones set Russia's Slavyansk refinery ablaze, hitting it again while it is under repair.
- Guinea-Bissau's junta delays elections to November 2028, a year after the coup.
- UK net migration falls to 77,000, the lowest since 1997.
- Also that day: a driver is held after the Cairo fuel-tanker fire that killed 31; Nvidia halts server shipments to four Southeast Asian countries; Trump uses his Thanksgiving message to lash out at foes and demands a probe of GDP data; Mumbai marks 18 years since the 26/11 attacks.

Every story was confirmed from at least two independent outlets reporting on 26 November 2026; see [SOURCES.md](SOURCES.md).

## How it works

The poster is a finished 1024×1024 PNG in `assets/entry.png`. The entry
program is `main.py` (Python 3, standard library only): it validates the
image — whole PNG, every chunk checksum checked, exactly 1024×1024, at
most 1 MiB — then copies it byte-for-byte to `<output>/entry.png`.

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
# or
python3 main.py --output out
```

## License

See [LICENSE](LICENSE).
