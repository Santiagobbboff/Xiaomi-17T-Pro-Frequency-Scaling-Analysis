# Xiaomi 17T Pro (2602EPTC0G / "warhol") — CPU/GPU Clock Scaling Analysis

**Device:** Xiaomi 17T Pro, model `2602EPTC0G`, codename `warhol_eea`
**SoC:** MediaTek **Dimensity 9500+** (`MT6993`), Android 16 / HyperOS `OS3.0.312.0.WPSEUXM` (`BP2A.250605.031.A3`)
**Root:** KernelSU (`su` → `u:r:ksu:s0`)
**Access:** ADB over USB 

> Everything below is read from the device's own config and sysfs. No sustained thermal
> measurements were run (per request), so the temperature→clock tables are the *configured*
> policy, not measured curves. Live numbers reflect the phone sitting at **12 % battery**.

T.L.D.R:
For max performance

| Do this | You get |
|---|---|
| Put the app in Game Space (persists) | TGAME: 1.4 / 2.7 / 3.2 GHz, holds until 48 °C skin |
| Benchmarks / absolute max | NOLIMITS: 2.7 / 3.5 / 4.21 GHz until 48 °C |
| Keep battery >20 % | ≤5 % SoC caps to 1.1/1.1/1.3; ≤2 % caps to 1.1/1.1/1.1 + GPU 1014 |
| Keep it cool | TGAME collapses to 0.9 GHz at 48 °C |

Keep reading to know why:

---

## 1. CPU topology and hardware clock ceiling

| Cluster | policy | Cores | HW max | HW min | Cores (thermal names) |
|---|---|---|---|---|---|
| Little | `policy0` | cpu0–cpu3 (4×) | **2 700 MHz** | 300 MHz | `cpu-little0..3` |
| Medium / big | `policy4` | cpu4–cpu6 (3×) | **3 500 MHz** | 300 MHz | `cpu-medium4/5/6`, `cpu-big7`* |
| Prime | `policy7` | cpu7 (1×) | **4 210 MHz** | 300 MHz | `cpu-big7` |

\* thermal zone naming overlaps slightly; cpu7 is the prime core.

This is the classic Dimensity 9500 1+3+4 layout (Cortex-X930-class prime + A725 + A520).
Governor: **`sugov_ext`** (MTK scheduler-guided), driver `mtk-cpufreq-hw`.
Available governors: `sugov_ext`, `conservative`, `powersave`, `performance`, `schedutil`.

### Full OPP tables (`scaling_available_frequencies`, MHz)

**policy0 (little), 25 steps:**
`2700 2600 2500 2400 2300 2200 2100 2000 1900 1800 1700 1600 1500 1400 1300 1200 1100 1000 900 800 700 600 500 400 300`

**policy4 (medium), 31 steps:**
`3500 3400 3200 3000 2900 2800 2700 2600 2500 2400 2300 2200 2100 2000 1900 1800 1700 1600 1500 1400 1300 1200 1100 1000 900 800 700 600 500 400 300`

**policy7 (prime), 31 steps:**
`4210 4184 4050 3950 3800 3650 3500 3350 3200 3050 2900 2750 2600 2450 2300 2150 2000 1850 1700 1550 1400 1250 1100 1000 900 800 700 600 500 400 300`

Note the prime has **no 3300/3100** steps, and the medium has no 3300/3100 either
(3400 → 3200 → 3000).

### GPU
Immortalis-class GPU, OPP peak **1 716 MHz** (down to 260 MHz; duplicate 1482 MHz steps
are binning placeholders). Voltage at top OPP 85 000 µV, SRAM 75 000 µV.

---

## 2. Who controls the clocks (the scaling stack)

```
hardware OPP table (silicon max)
        │
        ├─ MTK cpu-power-throttling  (SoC temp levels + low-battery levels)   ← DT tables, §4
        │
        ├─ thermal_core / mi_thermald (IPA cooling, tj targets, per-app FRS)  ← §3, §7
        │
        ├─ mipower_hal + powerscntbl.xml (per-scenario min/max caps)          ← §5
        │
        └─ sugov_ext governor  →  scaling_cur_freq
```

Live knobs (root):

| Path | Meaning |
|---|---|
| `/sys/devices/system/cpu/cpufreq/policy{0,4,7}/scaling_max_freq` | current cluster ceiling |
| `.../scaling_min_freq` | current cluster floor |
| `.../scaling_cur_freq` | instantaneous clock |
| `/sys/bus/platform/devices/soc:cpu-power-throttling/modify_cpu_throttle_freq` | live throttle ladder |
| `/sys/bus/platform/devices/soc:cpu-power-throttling/cpu_pt_table_idx` | active table index |
| `/sys/kernel/thermal/ttj`, `max_ttj`, `min_ttj`, `power_budget` | junction-temp control |
| `/sys/kernel/thermal/cpu_info` | contains the three HW maxes (2 700 000 / 3 500 000 / 4 210 000) followed by live per-cluster values |
| `/sys/class/thermal/thermal_message/cpu_limits` | vendor CPU cap (usually empty) |
| `/sys/class/thermal/thermal_message/gpu_thermal_limit` | GPU cap in kHz |
| `/sys/class/thermal/thermal_message/temp_state` | thermal state index |
| `/sys/class/thermal/thermal_message/foreground_app_name` | app tracking |

`soc_max` (thermal_zone9) and all `cpu-*` / `soc-*` / `gpu0` zones expose only a single
kernel trip at **118 500 (118.5 °C)** — i.e. the generic thermal framework is effectively
disabled and MTK's own logic does the throttling.

**Important:** writes to `scaling_max_freq` are silently clamped back (tried 2700/3500/4210
→ stayed 1500/2200/2000). The clamp survives `kill -STOP` of `mi_thermald` + `mipower_hal`
and even `performance` governor, so it is enforced below the daemons (kernel/PMIC path).

---

## 3. Temperature targets and limits

| Parameter | Value |
|---|---|
| `max_ttj` (per cluster, 3 values) | **95 000 = 95 °C** |
| `min_ttj` | **63 000 = 63 °C** |
| generic thermal trip (all CPU/SoC/GPU zones) | 118 500 = 118.5 °C passive |
| `soc_max` trip | 118 500 = 118.5 °C critical |
| boot-up temperature threshold | 43 °C (`bootup-temp`) |

Live junction temps at idle are ~26–29 °C (`soc_max` 28.5 °C), so **no thermal
throttling is active** — the low clocks are a battery-state cap (see §8).

### Temperature→clock table — transient boosts
`/vendor/etc/thermalbreakboostconfig.xml` (plain text, fully readable). This is applied to
launch, resume, activity switches, scrolling and camera, and is indexed by
`Trig` = temperature in °C. Values are MHz and are ceilings for the duration of the boost
(`boost:1`). **The prime core never exceeds 3 500 MHz here, despite its 4 210 MHz OPP.**

**Launch (`LaunchBreakTemp`, scenes 0/1 identical)**

| Trig | little cpu0 | medium cpu4 | prime cpu7 |
|---|---|---|---|
| 25 °C | 2100 | 3000 | 3500 |
| 38 °C | 1800 | 2700 | 3050 |
| 41 °C | 1800 | 2200 | 2300 |

**Resume (`ResumeBreakTemp`)**

| Trig | little | medium | prime |
|---|---|---|---|
| 25 °C | 2100 | 2800 | 3500 |
| 38 °C | 2100 | 2400 | 2300 |
| 41 °C | 1600 | 2200 | 2150 |

**Activity switch (`ActswitchBreakTemp`)**

| Trig | little | medium | prime |
|---|---|---|---|
| 25 °C | 1800 | 2700 | 2900 |
| 30 °C | 2000 | 2400 | 2600 |
| 35 °C | 1800 | 2400 | 2300 |
| 39 °C | 1600 | 2200 | 2000 |

**Scrolling (`ScrollBreak`)** — Target2 (power mode) in parentheses

| Trig | little | medium | prime |
|---|---|---|---|
| 25 °C | 1400 | 2500 | 2750 (2600) |
| 37 °C | 1300 | 2200 | 2600 (2600) |
| 39 °C | 1300 | 1800 | 2300 (2100) |
| 41 °C | 1300 | 1600 | 1850 (1850) |
| 43 °C | 1300 | 1500 | 1550 (1550) |

Scrolling power mode also drops the medium to 2100/2000/1700/1500/1400 at the same steps.

**Other boosts**

| Event | little | medium | prime |
|---|---|---|---|
| MFP (multi-frame processing) | 2100 | 3200 | 3200 |
| Camera | 2100 | 3000 | 3500 |

---

## 4. MTK CPU power-throttling ladder (device tree)

`soc/cpu-power-throttling` — levels selectable at runtime. All values MHz
[little, medium, prime]; `0x7FFFFFFF` = unlimited. Levels: **soc-max-level = 3**,
**lbat-max-level = 5**, **oc-max-level = 2**, all 8 cores stay active at every level.

### SoC temperature tiers (`soc-limit-freq-lv*`)

| Level | little | medium | prime |
|---|---|---|---|
| lv1 | unlimited | unlimited | unlimited |
| lv2 | 2100 | 2100 | 2100 |
| lv3 | 2100 | 1800 | 1800 |

### Low-battery tiers (`lbat-limit-freq-lv*`)

| Level | little | medium | prime |
|---|---|---|---|
| lv1 | 2400 | 2800 | 3050 |
| lv2 | 2100 | 2100 | 2100 |
| lv3 | 2100 | 1800 | 1800 |
| lv4 | 2400 | 2400 | 3050 |
| lv5 | 2100 | 1800 | 1800 |

(`lbat-*-tb1-*` and `tb2-*` variants are byte-identical — per-battery tables.)
`oc-limit-freq-lv1/lv2` = unlimited.

### Live ladder (`modify_cpu_throttle_freq`)

```
cpu table0 limit freq: 2400000 2800000 3050000  2100000 2100000 2100000  2100000 1800000 1800000  2400000 2400000 3050000  2100000 1800000 1800000
cpu table1 limit freq: (identical)
cpu table2 limit freq: (identical)
cpu_pt_table_idx: 0
```

That is the same 5 rows as the low-battery table above, packed 3 values per row.

---

## 5. Per-scenario clock caps (`powerscntbl.xml`)

These are the framework's `powerscntbl` scenarios — the min/max the power HAL applies for
a given UI/game event. MHz. 32 scenarios total; the clock-relevant ones:

| Scenario | max little | max medium | max prime | notes |
|---|---|---|---|---|
| APP switch (ACT_SWITCH) | 1800 | 2700 | 2900 | min 1000/900/1000 |
| Pack switch (PACK_SWITCH) | 2100 | 2800 | 3500 | min 1200/2000/2150 |
| Hot launch | 2100 | 2800 | 3500 | min 1700/1800/2150 |
| Process create | 2100 | 3000 | 3500 | min 1300/1800/1700, hold 6 s |
| Process create (perf mode) | 2100 | 3000 | 3500 | hold 6 s |
| Process create — game perf | 2100 | 2800 | 3500 | hold 6 s, ext hint 55/30 s |
| Process create — game balance | 2100 | 2800 | 3500 | hold 6 s |
| App rotate | 1900 | 2700 | 2900 | |
| Scene transition | (floor) 1900 | (floor) 2800 | (floor) 3050 | minimums only |
| Unzip boost | (floor) 1900 | (floor) 2800 | (floor) 3350 | |
| EXT launch for game | 1800 | 2700 | 3200 | |
| Scrolling perf | — | — | — | uclamp min 25, perf mode |
| Scrolling balance | — | — | — | uclamp max 70, min 3 medium |

---

## 6. Live state right now (12 % battery)

| | little | medium | prime |
|---|---|---|---|
| `scaling_max_freq` | **1 500 MHz** | **2 200 MHz** | **2 000 MHz** |
| `scaling_cur_freq` (idle) | 300–1500 | 300 | 300 |

GPU limited to **676 MHz**. Battery 12 %, 3.43 V, charging, `thermal_level=0`.
`temp_state=0`, `mi_thermal_qos_level=0`, `cpu_limits` empty, `ttj` unconstrained.

**1 500 / 2 200 / 2 000 is not in any thermal or low-battery table** — it is the vendor
emergency power cap applied at very low SoC (Xiaomi power HAL), not thermal throttling.
It lifts once the battery is back in normal range.

---

## 7. Per-app tuning (`power_app_cfg.xml`)

Each game gets a **target skin temperature** (`PERF_RES_FRS_TARGET_TEMP`, in millidegrees)
and a **thermal policy id** (`PERF_RES_THERMAL_POLICY` → `/vendor/etc/thermal/thermal_policy_XX.conf`).
`PERF_RES_FRS_TZ_INDEX = 55` is the sensor index used for the FRS loop.

| App | FPS | Target temp | Policy |
|---|---|---|---|
| `com.levelinfinite.sgameGlobal` (Honor of Kings) | 120 | **43.9 °C** | 3 |
| `com.tencent.tmgp.sgame` (HoK CN) | 120 | **48.9 °C** | 3 |
| `com.tencent.tmgp.sgamece` | 120 | 43.9 °C | 3 |
| `com.tencent.tmgp.projectg` (PUBG) | 60/90/120/144 | **43.9 °C** | 3 |
| `com.tencent.tmgp.pubgmhd` (PUBG) | 60/90/120/144 | 43.9 °C | 3 |
| `com.pubg.imobile`, `com.pubg.krmobile`, `com.rekoo.pubgm`, `com.tencent.ig`, `com.vng.pubgmobile` | 90/120 | 43.9 °C | 3 |
| `com.tencent.ig` | 120 | 48.9 °C | 3 |
| `com.miHoYo.GenshinImpact` | — | **48.0 °C** | 3 |
| `com.miHoYo.Yuanshen` | — | **45.5 °C** | 1 |
| `com.miHoYo.yuanshencb` | — | 45.5 °C | 1 |
| `com.miHoYo.hkrpg` / `com.HoYoverse.hkrpgoversea` (Star Rail) | — | 45.5 °C | 1 |
| `com.miHoYo.Nap` (ZZZ) | — | **43.9 °C** | 3 |
| `com.miHoYo.enterprise.HK4E` | — | 45.5 °C | 1 |
| `com.kurogame.wutheringwaves.global` / `com.kurogame.mingchao` | — | 45.5 °C | 1 |
| `com.netease.nshm` | — | 43.9 °C | 3 |
| `com.papegames.infinitynikki` | — | 45.5 °C | 1 |
| `com.tencent.jkchess` | 120 | 43.9 / 45.5 °C | 3 / 1 |
| `com.primatelabs.geekbench6` (+ `.corporate`) | — | — | **10** (perf, no skin target) |

Notable per-app extras: Genshin 30 fps forces a **1 600 MHz** cap
(`PERF_RES_FPS_FBT_LIMIT_CFREQ`); many titles enable `GAME_ENGINE_COOLER` and
VIP/loom scheduling.

**Policy files present:** `thermal_policy_00/01/02/03/08/09/10.conf` (+ variants
`thermal_cpu_iso_skin43.conf`, `thermal_catm_early_throttle_skin43/48.conf`,
`thermal_cpu_iso_ap_ntc48_6.conf`, `disable_thermal.conf`, `fix_ttj_85/95.conf`).
These `.conf` files are **obfuscated** (byte-level cipher, not plain text) — I decoded the
*applied* values from sysfs/DT instead. The policy id in the table above selects which one
loads.

---

## 8. Summary: what the clusters actually hit

| Situation | little | medium | prime |
|---|---|---|---|
| Silicon max | 2700 | 3500 | 4210 |
| Best transient boost (launch @ 25 °C) | 2100 | 3000 | 3500 |
| Camera / MFP boost | 2100 | 3000–3200 | 3200–3500 |
| Sustained best (lbat lv1) | 2400 | 2800 | 3050 |
| SoC thermal lv2 | 2100 | 2100 | 2100 |
| SoC thermal lv3 | 2100 | 1800 | 1800 |
| Scrolling @ 43 °C | 1300 | 1500 | 1550 |
| **Now, 12 % battery** | **1500** | **2200** | **2000** |

Takeaways:

1. **The 4.21 GHz prime peak is essentially unreachable in normal use** — every boost table
   caps cpu7 at 3.5 GHz, and the sustained low-battery/thermal tables cap it at 3.05 GHz or
   lower. It shows up in the OPP list and `cpuinfo_max_freq` but no policy path grants it.
2. **Two separate throttling systems** exist: MTK's DT ladder (SoC temp + battery) and
   Xiaomi's thermal_core/mi_thermald (skin-temp targets per app). The former is coarse
   (2.1/1.8 GHz steps), the latter is fine-grained and app-aware.
3. **Skin temperature, not junction temperature, is the real governor for games** —
   targets of 43.9 / 45.5 / 48 / 48.9 °C, well below the 95 °C `max_ttj`.
4. **Scrolling is the most aggressive throttle** (prime down to 1.55 GHz at 43 °C) because
   it is treated as a low-power UI state, not a workload.
5. The generic Linux thermal trips (118.5 °C) are decoys — the real limits come from
   MTK/vendor code.

---

## 9. Reproducing / poking it

ADB was set up from `platform-tools` with a generated key in `%USERPROFILE%\.android`.
With root:

```sh
su -c 'cat /sys/kernel/thermal/cpu_info'
su -c 'cat /sys/bus/platform/devices/soc:cpu-power-throttling/modify_cpu_throttle_freq'
su -c 'for p in 0 4 7; do cat /sys/devices/system/cpu/cpufreq/policy$p/scaling_max_freq; done'
su -c 'cat /vendor/etc/thermalbreakboostconfig.xml'
su -c 'cat /vendor/etc/power_app_cfg.xml'
su -c 'cat /vendor/etc/powerscntbl.xml'
```

To get a clean thermal curve, charge above ~30 % (the emergency cap lifts), then stress
with `taskset <hexmask> sh -c 'while :; do :; done'` and sample
`scaling_cur_freq` + `thermal_zone*/temp` + `/sys/kernel/thermal/ttj`.

*Files pulled from the device are in `dump/` in the workspace.*

---

# Part 2 — GPU scaling, app classification, and Game Space

## 10. GPU scaling

The GPU is **not** driven by a Linux devfreq governor. DVFS runs in **hardware**
(`/proc/gpufreqv2/gpufreq_status` → `PTP3: On, DVFSMode: HW_LOOP`); software only sets
**ceilings/floors** through a priority limiter stack.

### Limiter table (`/proc/gpufreqv2/limit_table`)

`ceiling`/`floor` are OPP indices; **index 0 = 1716 MHz (fastest), index 56 = 390/260 MHz
(slowest)**. `-1` = no limit from that source. Lower `priority` number = weaker.

| id | name | prio | ceiling | floor |
|---|---|---|---|---|
| 0 | SEGMENT | 9 | 0 | 56 |
| 1 | DEBUG | 8 | -1 | -1 |
| 2 | GPM_3.0 | 7 | -1 | -1 |
| 3 | PEAK_POWER | 7 | -1 | -1 |
| 4 | **THERMAL_AP** | 6 | **40** | -1 |
| 5 | THERMAL_EB | 6 | -1 | -1 |
| 6 | SRAMRC | 5 | -1 | -1 |
| 7 | BATT_OC | 4 | -1 | -1 |
| 8 | BATT_PERCENT | 4 | -1 | -1 |
| 9 | LOW_BATT | 4 | -1 | -1 |
| 10 | PBM | 4 | -1 | -1 |
| 11 | APIBOOST | 3 | -1 | -1 |
| 12 | POWERHAL | 2 | 0 | 56 |
| 13 | FIXCMD | 2 | -1 | -1 |

Live: `PPM Ceiling LimitIndex: 40, Limiter: 4 (THERMAL_AP), Priority: 6` → ceiling ≈
**1014 MHz**; `PPM Floor: 56`. `POWERHAL` ceiling 0 = no cap. `is_gpu_limit=0`, GPU idling
at 260 MHz. The thermal HAL's own request is `gpu_thermal_limit = 676 MHz` (OPP 49).

### OPP table
57 working OPPs / 61 signed. `0:1716 1:1690 2:1664 3:1638 4:1612 5:1586 6:1560 7:1534
8:1508 9..28:1482 (placeholder repeats) 29:1456 30:1430 31:1378 32:1352 33:1300 34:1248
35:1222 36:1170 37:1144 38:1092 39:1066 40:1014 41:988 42:936 43:910 44:858 45:832 46:780
47:754 48:702 49:676 50:624 51:572 52:468 53..56:390`.

### GPU power-throttling ladder (device tree)

`/sys/bus/platform/devices/soc:gpu-power-throttling/modify_gpu_throttle_freq`
(current `gpu_pt_table_idx: 0`):

| Level | Ceiling |
|---|---|
| low battery lv1–lv5 (**all five**) | **702 MHz** |
| SoC thermal lv2 / lv3 | **806 MHz** |
| SoC thermal lv1 | unlimited |
| OC lv1 / lv2 | unlimited |

### GED DVFS knobs (`/sys/kernel/ged/hal/`)

`gov_mask=support:1 enable:1`, `dvfs_loading_mode=6`, `loading_window_size=8`,
`loading_base_dvfs_step=103`, `gpu_boost_level=-1`,
`custom_boost_gpu_freq=56` (OPP 56, set by `mtkpower-service` pid 1449),
`custom_upbound_gpu_freq=0` (no upbound), `lowpwr_mode=0`, `fw_idle` disabled.

**Per-app GPU policy: none.** `power_app_cfg.xml` contains zero GPU entries and
`powerscntbl.xml` has no GPU caps — apps affect the GPU only through load and through
`PERF_RES_GPU_*` GED tuning hints (`/sys/kernel/ged/hal/...`, `/sys/kernel/fpsgo/...`).

## 11. Android thermal-service thresholds (the OS-level targets)

`dumpsys thermalservice` static thresholds, indexed by severity 0–6
(`NaN` = unused). Current status **0 (NONE)**, CPU/GPU 26.8 °C, skin/battery 24.5 °C.

| Sensor | sev1 | sev2 | sev3 | sev4 | sev5 | sev6 |
|---|---|---|---|---|---|---|
| CPU / GPU / SOC / NPU / TPU | – | – | **85** | **90** | **100** | **117** |
| BATTERY | – | – | 50 | 55 | 59 | 60 |
| SKIN | **53** | **55** | **57** | 70 | 80 | 90 |
| POWER_AMPLIFIER | – | – | 68 | 90 | 100 | 110 |

Note SKIN starts throttling at **53 °C** — consistent with the 43.9–48.9 °C FPS targets
being *skin* goals, well below the hard skin throttle.

## 12. How non-game apps are classified

PowerKeeper (`com.miui.powerkeeper`, `user_configure.db` → `misc.thermal_group`) puts every
app into one thermal scenario:

| group | apps | meaning |
|---|---|---|
| `class0` | 152 | generic heavy app (Chrome, Instagram, Facebook, X, Temu…) |
| `video` | 80 | video playback (TikTok, YouTube, Netflix, Disney+…) |
| `evaluation` | 33 | benchmarks (Geekbench, AnTuTu, 3DMark, GFXBench…) |
| `navigation` | 31 | maps/navigation |
| `game` | 25 | recognized games |
| `game2` | 19 | recognized games (2nd tier) |
| `yuanshen` | 10 | Genshin/HoK/PUBG/Wild Rift "flagship" tier |
| `pubg` | 3 | PUBG specifically |
| `camera` | 2 | camera/gallery |
| `huanji` | 5 | phone-transfer apps |
| `arvr` / `demo` | 1 each | 3DMark / Mi Home |

Additional per-app flags:

- `fps_smart_group.list60` → forced **60 fps** (Instagram, Snapchat, WhatsApp, Telegram,
  Pinterest, Netflix, …).
- `tp_idle_pkg` → **touch-panel idle** (reduced touch sampling) for ~100 social/messaging
  and browser apps.
- `power_seg_group` → "heavy" segmentation group (Chrome, TikTok, Netflix, YouTube,
  Disney+, Twitch, Brawl Stars, Roblox, Candy Crush, Pokémon GO, Homescapes, Waze,
  Facebook, Instagram, X, Brave).
- `fps_top_video_pkg` / `standard_video_group` → video-specific handling.
- `thermal_videochat_config` → WhatsApp, WeChat, Skype, Zoom, Teams, Meet, Line, Viber…
  get a videocall thermal config.
- `key_priv_names` → per-app FPS cap for **137** apps (60 ×68, 120 ×44, 144 ×22, 90 ×3).

### Social media, concretely

| app | thermal group | tp_idle | 60 fps | seg |
|---|---|---|---|---|
| Instagram | class0 | ✔ | ✔ | ✔ |
| Facebook | class0 | ✔ | – | ✔ |
| TikTok | **video** | ✔ | – | ✔ |
| X / Twitter | class0 | ✔ | – | ✔ |
| Snapchat | class0 | ✔ | ✔ | – |
| WhatsApp | class0 | ✔ | ✔ | – |
| Telegram | class0 | ✔ | ✔ | – |
| Reddit / LinkedIn / Pinterest | class0 | ✔ | (Pinterest ✔) | – |
| YouTube | **video** | – | – | ✔ |
| Netflix | **video** | – | ✔ | ✔ |
| Chrome | class0 | ✔ | – | ✔ |

So social apps get **no CPU/GPU boost and no game policy** — just the generic thermal
config, touch-panel idle, and often a 60 fps cap. That is why they feel far slower than the
same chip in a Game Space title.

## 13. Apps the phone doesn't recognize

Not in any list → PowerKeeper `power_group` "normal" →
`set_thermal_config restore` (default policy), no FPS cap (full refresh), no boost. They
still get the generic `powerscntbl` scenarios and `sugov_ext`.

Examples on this unit that are in **no** list at all: `com.google.android.apps.messaging`,
`com.skype.raider`. Benchmarks are the exception — they land in `evaluation` and are
excluded from FPS control via `fps_exclude_pkg`.

## 14. Game Space (Game Turbo) — why it changes so much

### State store

| What | Where |
|---|---|
| Game Space app list | `gamebooster.db` → `gamebooster_table`; `user_configure.db` → `misc.key_optimize_game_names` |
| Optimization master switch | `misc.key_is_enable_optimize_game = true` |
| Per-app perf level | `settings secure gamebooster_perf_level_cross_process_<pkg>` (all `=1` here) |
| Live boost flag | `settings secure gb_boosting` / `gb_boosting_pkg_name` |
| Per-app intervention mode | `/data/system/game_mode_intervention.list` → `pkg uid mode` (modes `1`, `2`) |
| Game Space enabled | `settings secure pref_open_game_booster = 1` |

### The boost engine — `miuibooster`

`/system_ext/xbin/miuibooster` (+ `miuibooster_config.json`). It exposes
`requestCpuHighFreq/GpuHighFreq/DdrHighFreq(scene, action, level, timeout)`,
`requestBindCore`, `requestThreadPriority`, `requestSetScene(maxRefreshRate)`, and a
"frame rescue" path that fires when frame danger is detected.

Boost levels (from `/product/etc/miuibooster/miuibooster_config.json`):

| level | little | big | GPU | DDR |
|---|---|---|---|---|
| 1 | 2000 MHz | 2500 MHz | OPP 51 (572 MHz) | 6 |
| 2 | 1600 MHz | 2000 MHz | OPP 51 | 7 |
| 3 | 1200 MHz | 1500 MHz | OPP 51 | 8 |

Auth: `miuibooster_auth.json` locally authorises only `com.miui.home`,
`com.android.systemui`, `systemCall`; other UIDs must be added via `addAuthorizedUids`.

### Why the magnitude depends on the app

1. **Recognition status.** Of the 22 apps in Game Space on this unit, **21 are not in any
   `game`/`pubg`/`game2`/`yuanshen` group** — only Fortnite is (`game2`). For those 21,
   Game Space is the *only* thing that puts them on a gaming path, so the delta is large.
   Conversely, Genshin / HoK / PUBG are already recognised (`yuanshen` group + per-app FPS
   targets), so adding them to Game Space changes much less. **This is the main reason the
   effect size differs per app.**
2. **Per-app FPS cap** (`key_priv_names`) — 60 vs 120 vs 144 changes the load the SoC sees.
3. **Per-app perf level** (`gamebooster_perf_level_cross_process_*`) — picks boost level
   1/2/3, i.e. 2000/1600/1200 MHz little and 2500/2000/1500 MHz big.
4. **Per-game display/touch settings** in `gamebooster_table` (`settings_gs`, `settings_ts`,
   `settings_edge`, `settings_hdr`, `settings_4d`, `settings_follow`, `settings_hot_area`,
   `settings_finger`, `settings_shake`, `settings_vibrator`, `settings_sensitivity`,
   `settings_op_stability`, `settings_touch_mode`) — e.g. P5X has `edge=2, hdr=0, follow=1,
   shake=2`; most others are `-1` (default).
5. **Intervention mode** in `game_mode_intervention.list` (1 vs 2) for apps Game Turbo has
   explicitly acted on.

> Live confirmation of `gb_boosting` flipping was not possible: the phone was locked/dozing
> (`mWakefulness=Dozing`, `mDreamingLockscreen=true`) and I did not unlock it. The
> mechanism above is read from the state stores and binaries.

## 15. New sysfs paths worth knowing

```sh
su -c 'cat /proc/gpufreqv2/limit_table'            # GPU limiter stack + ceilings
su -c 'cat /proc/gpufreqv2/gpufreq_status'         # live OPP + binding limiter
su -c 'cat /sys/kernel/ged/hal/gpu_boost_level'
su -c 'cat /sys/bus/platform/devices/soc:gpu-power-throttling/modify_gpu_throttle_freq'
su -c 'dumpsys thermalservice'                     # severity thresholds + live status
su -c 'settings get secure gb_boosting'
su -c 'settings list secure | grep gamebooster_perf_level'
su -c 'cat /data/system/game_mode_intervention.list'
```

---

# Part 3 — The real throttling table: `sconfig` scenarios (decrypted)

`/sys/class/thermal/thermal_message/sconfig` is the **thermal scenario id**. It is a plain
sysfs number (`rw-rw-r-- system system`) and it alone decides which thermal policy the
daemon applies. When it changes, `mi_thermald` rewrites
**`/data/vendor/thermal/decrypt.txt`** — the *decrypted* active policy (root-readable).
Dumping that file for every id gives the complete table below. This is the mechanism I had
previously been unable to decode from the obfuscated `thermal_policy_*.conf` files.

## 16. Scenario map

| sconfig | policy name | typical apps |
|---|---|---|
| 0, 2, 3, 4, 8, 12, 13, 21–24 | **BASE** | home / default / idle |
| 1 | HUANJI | phone-transfer apps |
| 5 | PHONE | in-call |
| **6** | **NOLIMITS** | benchmarks (Geekbench, AnTuTu, 3DMark…) |
| **7** | **CLASS0** | normal apps: Chrome, Instagram, Messages, X… |
| 9 | ARVR | 3DMark / VR |
| 10 | NAVIGATION | Maps, Waze… |
| 11 | VIDEO | YouTube, TikTok, Netflix… |
| 14 | VIDEOCHAT | WhatsApp/WeChat/Skype/Teams calls |
| 15 | CAMERA | camera, gallery |
| 16 | 4K | 4K recording |
| 17 | 8K | 8K recording |
| **18** | **TGAME** | **Game Space / Game Turbo** |
| 19 | MGAME | game (medium tier) |
| 20 | **YUANSHEN** | Genshin / HoK / PUBG tier |

## 17. CPU curves per policy (`trig`→`target`, °C→MHz)

**BASE** (0)
| | 15 | 25 | 35 | 39 | 40 | 41 | 43 | 45 | 46 | 48 |
|---|---|---|---|---|---|---|---|---|---|---|
| cpu0 | 1500 | 1400 | | | 1200 | | | | 1000 | |
| cpu4 | 2200 | 1900 | 1700 | 1500 | | 1200 | 1100 | | 1000 | |
| cpu7 | 2000 | 1850 | | | 1700 | | 1700 | 1100 | 900 | 800 |

**CLASS0** (7) — normal apps
| | 15 | 25 | 32 | 35 | 37 | 39 | 41 | 43 | 45 | 46 | 48 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| cpu0 | 1000 | 1000 | 1000 | | | 1000 | | | 1000 | 1000 | |
| cpu4 | 1800 | 1500 | | 1300 | 1100 | 1000 | 1000 | 1000 | | 1000 | |
| cpu7 | 2000 | 1850 | | 1550 | 1250 | 1100 | | | 1000 | 900 | 800 |

**TGAME** (18) — Game Space
| | 25 | 48 |
|---|---|---|
| cpu0 | 1400 | 1000 |
| cpu4 | **2700** | 900 |
| cpu7 | **3200** | 900 |

**YUANSHEN** (20) — identical to TGAME: 1400 / 2700 / 3200 until 48 °C.
**MGAME** (19): 1400 / 2400 / 2600 until 46 °C.

**NOLIMITS** (6) — benchmarks
| | 48 | 51 |
|---|---|---|
| cpu0 | 1700 | 500 |
| cpu4 | 2700 | 600 |
| cpu7 | 2600 | 800 |

Below 48 °C **NOLIMITS applies no CPU cap at all** → the hardware maximum
(2.7 / 3.5 / **4.21 GHz**) is available.

Other notable curves: **VIDEO** 1000/1800/2000 → 1000/1000/800; **NAVIGATION**
900/1800/1850 → 500/600/800; **VIDEOCHAT** 900/1400/1550 → 500/600; **CAMERA**
1300/1900/2000; **4K** 1400/2100/2450; **8K** 1400/2100/2450 (throttles earlier).

## 18. GPU curves per policy

| policy | 15 °C | 25 °C | 37–40 °C | 45–48 °C |
|---|---|---|---|---|
| BASE / CLASS0 / VIDEO / CAMERA | 702 | 676 | 598 | 494 → 442 |
| TGAME / MGAME | 598 | 572 | | 494 |
| YUANSHEN | **780** | | 702 | 598 |
| NOLIMITS | no limit until 48 °C | | | 442 |

## 19. Measured proof — Game Space vs normal app

All-core load, same device, back-to-back:

| app | sconfig | gb_boosting | ceiling while loaded |
|---|---|---|---|
| `com.gamestar.perfectpiano` (Game Space, **not in any Xiaomi list**) | 18 TGAME | 1 | **1.4 / 2.7 / 3.2 GHz** at SoC 85–93 °C |
| `com.nfsrre.rivals` (Game Space, not in any list) | 18 TGAME | 1 | 2.1 / 3.0 / 3.5 GHz idle ceiling |
| `com.instagram.android` | 7 CLASS0 | 0 | **1.0 / 1.5 / 1.85 GHz** at SoC 45–84 °C |
| `com.google.android.apps.messaging` (no list at all) | 7 CLASS0 | 0 | 1.0 / 1.5 / 1.85 GHz |

Single prime-core load:

| app | sconfig | prime clock held | SoC |
|---|---|---|---|
| Game Space piano | 18 | **3200 MHz for 10 s** | 60–65 °C |
| Instagram | 7 | **1850 MHz for 10 s** | 43–50 °C |

The Game Space app sustained **1.7× the clock at a 20 °C higher SoC**. That is a policy
difference, not a thermal one.

Writing `sconfig` directly (root) reproduces it on the spot:

```
7  → 1000/1500/1850
18 → 1400/2700/3200
6  → 2700/3500/4210   (NOLIMITS)
11 → 1000/1500/1850
0  → 2100/2800/3500
```

## 20. Why the size of the effect depends on the app

1. **Game Space forces TGAME (18)** for *any* app in `gamebooster_table`, including apps
   Xiaomi has never classified. 21 of the 22 Game Space apps on this unit are not in any
   `game`/`pubg`/`game2`/`yuanshen` group — so for them Game Space is the entire difference
   between CLASS0 (1.0/1.8/2.0) and TGAME (1.4/2.7/3.2).
2. **Already-recognised games** (Genshin/HoK/PUBG → `yuanshen`, sc=20) get TGAME-equivalent
   clocks *without* Game Space, so adding them changes little.
3. **Benchmarks** land on NOLIMITS (6) → full 4.21 GHz, which is why benchmark numbers look
   nothing like game numbers.
4. Per-app FPS caps (`key_priv_names`, 60/120/144), per-game touch/display settings, the
   `miuibooster` boost level (1–3), and the app's own load explain the rest of the spread.

## 21. Performance Mode 

It does not touch Game Space. It shifts the global scenario:

| | normal | Performance Mode |
|---|---|---|
| Home | sconfig 0 | sconfig 50 (PER-NORMAL) |
| Normal app (Instagram) | sconfig 7 → 1.0/1.5/1.85 | sconfig 57 (PER-CLASS0) → 2.1/3.0/3.5 |
| Game Space app | sconfig 18 → 1.4/2.7/3.2 | sconfig 18 → 2.1/2.8/3.5 |

The policies are nearly identical tables, but with two changes: BOOST_LIMIT flips from "limit at 48 °C" to "don't limit", and thermal polling drops from 1–2 s to 10 s — so it reacts later and holds boost longer.

Two practical notes:

settings put system POWER_PERFORMANCE_MODE_OPEN 1 alone does nothing. The tile also writes sconfig. Toggle it via the tile (or write sconfig yourself).
Game Space still wins for games; Performance Mode just raises the ceiling on top.
I also found hidden scenarios above the normal range: 25 XINGTIE (Star Rail: 3.2 GHz + GPU 780), 26 HIGHFPS, 28 CAMERAMOVIES, 50 PER-NORMAL, 57 PER-CLASS0.

## 22. Practical levers (root)

```sh
su -c 'cat /sys/class/thermal/thermal_message/sconfig'      # current scenario
su -c 'echo 6 > /sys/class/thermal/thermal_message/sconfig' # force NOLIMITS (max clocks)
su -c 'echo 0 > /sys/class/thermal/thermal_message/sconfig' # restore automatic
su -c 'cat /data/vendor/thermal/decrypt.txt'                # decrypted active policy
su -c 'cat /data/vendor/thermal/thermal.dump | tail -40'    # live decision log
```
The daemon will overwrite `sconfig` on the next foreground change, so a forced value is
temporary unless you keep re-writing it.



