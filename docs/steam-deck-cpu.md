# Steam Deck LCD CPU experiments

Both tests used Linux controls outside dxhrfix. Try affinity first. The optional frequency change needs administrator access and can increase power use and heat.

## What changed at 720p

Tests used one docked LCD Deck, Director's Cut, Proton 11, DX11/DXVK, dxhrfix 0.4.0, in-game VSync off and a 60 FPS cap. The shader pool used automatic sizing and no rate limit.

**Affinity alone.** With the player stationary outdoors, four Gamescope readings on default affinity ranged from 39.88 to 44.52 FPS. Pinning only the main thread and seven game workers to logical CPU 4 gave six readings of 59.95 FPS in a 32-second check at the same spot.

**Adding a 3 GHz minimum.** Both gameplay captures used the same selective affinity.

| Gamescope application frames | Original minimum | 3 GHz minimum |
| --- | ---: | ---: |
| Approximate duration | 340 s | 360 s |
| Mean FPS | 59.64 | 59.90 |
| Lowest FPS in a ~1 s sample | 44.23 | 55.27 |
| Frames over 20 ms | 100 of 20,280 | 15 of 21,565 |
| Over 20 ms per 1,000 frames | 4.93 | 0.70 |
| Longest frame | 116.76 ms | 100.08 ms |

The routes and loads differed, and long hitches remained. Retest on a fixed route, changing one setting at a time. The later 1080p shader comparison held both CPU tweaks constant.

## Try selective affinity

1. Find your `DXHRDC.exe` process. Verify its game directory and `SteamAppId=238010`. Wait for `dxvk-submit` and `audio_client` threads. Thread IDs (TIDs) change each launch.
2. Identify the seven workers below. Record `taskset -pc TID` for each worker and the main thread (TID = PID). All eight had `0-7` here. Skip restricted or inconsistent masks and systems without logical CPU 4.
3. Recheck thread identities and run `taskset -pc 4 TID` with each worker's numeric ID, then the main thread's. Verify each [per-thread mask](https://man7.org/linux/man-pages/man2/sched_setaffinity.2.html). Avoid `-a` or pinning the whole game at launch. Keep DXVK and audio unrestricted and check new threads for inherited restrictions.

<details>
<summary>How the seven workers were identified on this build</summary>

Sample `/proc/PID/task/TID/` every second. Among non-main threads named `DXHRDC.exe`, keep those started no later than the first audio client. Track each TID with its start time (field 22 of `stat`). Use the change in [`schedstat` field 3](https://docs.kernel.org/scheduler/sched-stats.html) to count scheduled timeslices per second.

Select threads at or above both 250 timeslices/s and 65% of the busiest candidate's rate. In parallel, check lifetime counts against both 3,500 timeslices and 65% of the largest count to handle pauses. A valid group has exactly seven threads born within a third of a second of each other. If both tests produce valid groups they must agree. Require the same valid group in two consecutive samples. Skip ambiguous matches. This excluded a nearby idle thread. The seven game workers are separate from dxhrfix's shader workers.

</details>

## Optional frequency test and rollback

After verifying placement, check CPU 4's [CPUFreq policy](https://docs.kernel.org/admin-guide/pm/cpufreq.html). On this Deck, `/sys/devices/system/cpu/cpufreq/policy4/affected_cpus` listed only `4`. Skip this step if the policy is shared, the CPU list differs or `scaling_max_freq` is below 3,000,000 kHz.

In that policy directory, save the value of `scaling_min_freq` (1,702,569 kHz here) and arrange automatic restoration on process exit or cancellation **before** making changes. The test used a process file descriptor (`pidfd`) to detect game exit and a service stop handler as a fallback. If the saved minimum is below 3,000,000 kHz, write `3000000` to that file and verify the readback. Leave the maximum and governor unchanged. This request affects all work on that logical CPU. Actual clocks can vary.

**Undo.** Exiting the game clears its thread masks. CPUFreq needs explicit cleanup. Restore the saved minimum only if the current value is still the one you set, then verify it. To undo affinity mid-game, recheck each changed TID and start time, then use `taskset -pc ORIGINAL_LIST TID` where your pin still applies.
