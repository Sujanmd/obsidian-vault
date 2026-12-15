
### 1. Major Updates in This Version of `SPEC-ASM-OBS-LOGS`

- **Naming, Prefixes, & Lane Semantics (`N-1` to `N-8`):**
    
    - **New Component Prefixes:** Added `subtitle.` (`prpdvbsub`) and `lane_monitor.` (`prplanemonitor`), and updated `detessify.*` and `restamp.*` to dot notation.
        
    - **`lane` vs. `element`:** In `detessify` and `restamp` records, `lane` now strictly refers to the **source lane name** (e.g., `video`, `audio_0`), while the GStreamer element's own name moved to `element`.
        
    - **Record Renames (`N-7`):** Standardized names across `app.*`, `timeline.*`, `fetch.*`, and `source.*` (tools accept both old and new names for one tagged release).
        
- **Per-Lane Slate Visibility & Episode Tracking (Step 7):**
    
    - Every video and audio lane now emits its own `source.slate_push_start` (replaces `source.starvation_onset`) at **Warn** after boot (or **Info** with `boot=true` during startup), so a second starving lane is no longer masked behind the first.
        
    - `source.slate_push_end` (replaces `source.content_resumed`) closes the slate run and carries `channel_skipped_air_ns` when the entire channel leaves slate.
        
    - Added `run_id` and `run_ranges` on `source.*` and `lane_monitor.*` records for deterministic run lookups, plus 17 standardized **Slate Reasons** (e.g., `plan_unavailable`, `plan_gap`, `render_pending`, `short_tail`, `download_failed`, `download_late`, `start_trim`, `boot_content_lead`).
        
- **Severity Downgrades / Noise Reduction (`§12.2`):**
    
    - `fetch.coverage_missing` (formerly `fetch.boundary_miss`) and `fetch.uncovered_span_booked` (formerly `fetch.gap_slate`) for video and audio are downgraded from **Warn** to **Info** (first in streak / holes & short tails) and **Debug** (repeats / other gaps) once the new slate records are live, since a fetch miss or gap booking does not by itself prove on-air slate.
        
    - `fetch.asset_lookup_started` (formerly `fetch.item_started`) is lowered to **Debug** in step 7, and `source.content_started` is removed.
        
- **Cross-Plane Cause Alignment & Security Redaction (`N-9`, `B-OBS-9`):**
    
    - `N-9` aligns log `cause`/`reason` strings with Prometheus metric labels (e.g., `asm_air_channel_slate_seconds_total{cause}`, `asm_air_starvation_total{cause}`).
    - `B-OBS-9` strips query strings, userinfo, and bearer tokens from URLs in error messages and pipeline dumps.
        

### 2. How to Know Whether Slate or Content Is Playing

Under the redesigned spec, you determine on-air state from the **egress/air records** rather than fetch misses or gap bookings (because `fetch.uncovered_span_booked` can still be filled before air time):

- **To Detect Slate Playback:**
    
    - **Transition Edge (Primary):** Watch for **`source.slate_push_start`** (which replaces `source.starvation_onset`).
        
        - Check `lanes_slating=1` to identify the start of a **channel-level slate episode** (when the first dense lane enters slate).
            
        - Check `boot=true` vs. absent/false to distinguish designed startup boot slate (**Info**) from an unexpected mid-stream slate onset (**Warn**).
            
        - Read the `reason` field (one of the 17 slate reasons, such as `download_late`, `render_pending`, or `plan_gap`) to see _why_ slate is airing.
            
        - Optionally check **`lane_monitor.slate_start`** / **`lane_monitor.slate_end`** for downstream verification on `prplanemonitor`.
            
    - **Periodic State Check:** Check **`source.heartbeat`** (or `lane_monitor.heartbeat`). The `mode` field explicitly reports **`slate`** (whenever any dense lane is airing slate) alongside `slate_streak_ns` and `last_content_air_ns`.
        
- **To Detect Content Playback:**
    
    - **Transition Edge (Recovery / Start):** Watch for **`source.slate_push_end`** (which replaces `source.content_resumed`), or **`source.row_push_start`** (which replaces `source.row_aired`).
        
        - When **`source.slate_push_end`** fires with **`channel_skipped_air_ns`**, the channel has fully exited slate and resumed content; `channel_skipped_air_ns` gives the exact total duration of the channel slate episode, and `row_start_ns` identifies the playlist row content resumed into.
            
        - **`source.row_push_start`** marks a content row beginning to push to air (join `row_start_ns` to `fetch.row_started` to get the `item_uuid`).
            
    - **Periodic State Check:** Check **`source.heartbeat`** where `mode=content`
# The logs that we are querying


``` 
{namespace="prp-channels", pod=~"<pod_prefix>.*"} |~ "fetch\\.(?:row_lookup_started|row_started|asset_lookup_started)|source\\.row_push_start|source\\.slate_push_start|source\\.slate_push_end|fetch\\.uncovered_span_booked|source\\.heartbeat"
```



Log Record NameTierRole in `validate_loki_asm.py`
**`fetch.row_lookup_started`**`DEBUG`

Maps `row_start_ns` to `item_uuid` and `duration_ns` when the scheduler begins resolving a timeline row.

**`fetch.row_started`**`DEBUG`

Legacy/alternate scheduler row-start record mapping `row_start_ns` to `item_uuid`.

**`fetch.asset_lookup_started`**`DEBUG`

Scheduler asset-level lookup record mapping `row_start_ns` to `item_uuid`.

**`source.row_push_start`**`DEBUG`

Primary egress content record; reports the exact `air_start_ns`, `row_start_ns`, `lane`, and `at` (`row_start` vs. `mid_row`) when content begins pushing to air.

**`source.slate_push_start`**`INFO` / `WARN`

Opens a slate episode on a lane (`air_start_ns` / `onset_air_ns`, `reason`, `boot=true/false`).

**`source.slate_push_end`**`INFO`

Closes an open slate episode on a lane (`air_end_ns` / `resume_air_ns`, `channel_skipped_air_ns`) when content resumes.

**`fetch.uncovered_span_booked`**`INFO` / `WARN`

Records when the fetcher books slate to bridge an uncovered span (`cause`, `start_ns`, `end_ns`) such as `plan_unavailable`, `plan_gap`, `interior_hole`, `render_pending`, or `short_tail`.

**`source.heartbeat`**`INFO`Periodic liveness/state record (`mode=content


### What Two Consecutive `source.heartbeat` Lines Tell You

Comparing two consecutive beats (60 seconds apart) answers five operational checks immediately:

1. **Is air advancing?** (`air_pos_ns` increased by ~60,000,000,000 ns)
    
2. **Are buffers healthy?** (`media_buffer_depth` is steady, not draining toward zero)
    
3. **Is pipeline lead holding?** (`air_lead_ns` is stable, not shrinking)
    
4. **Is the clock sane?** (no backward jumps or stalls)
    
5. **Is the channel on content or stuck in slate?** (`mode=content` vs. `mode=slate` with growing `slate_streak_ns`)

# Why there was no logs in assembler in row 14

`source.row_push_start` was missing for Row 14 (`16:18:04 IST` / `10:48:04 UTC`) because of two compounding factors at that exact transition:

- **1. Promtail/Loki `DEBUG` Filtering & High-Volume Drops:** `source.row_push_start` is emitted at `DEBUG` severity, and in this cluster Promtail/Loki only retains a small subset of `DEBUG` lines (or drops `DEBUG` lines during bursty intervals). Your direct Loki query across the 45-minute window (`10:30:00Z` to `11:15:00Z`) returned **zero** `source.row_push_start` records for Row 14—only the pair for Row 15 (`row_start_ns=1796814612863000000` at `16:40:12 IST`).
    
- **2. Concurrent FCS Timeline Pull Deadline Timeout (`16:18:02 IST`):** Two seconds before Row 14 started (`10:48:02Z`), the Assembler hit a 4.1-second FCS deadline timeout (`timeline.plan_update_failed class=deadline` -> `timeline.plan_update_recovered lasted_ms=4097`). Because the fetcher had already pre-fetched Row 14's segments ahead of air (`fetch.heartbeat book_intents=5 awaiting_positions=1`), egress continued playing Row 14 seamlessly without slate—as confirmed by the 19 `source.heartbeat (mode=content)` records inside `16:21:46..16:39:52 IST`—even though the `DEBUG`-tier `source.row_push_start` line was never ingested into Loki.

![[Attachments/Pasted image 20261209191223.png]]