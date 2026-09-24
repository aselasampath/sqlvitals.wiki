# Health Dot and Background Monitoring

Every saved connection has a **health dot** in the sidebar's connection selector. It tells you at a glance whether each of your servers is fine, without opening them one by one.

> **Where:** sidebar → *Active connection* selector · **Configure:** ⚙️ Settings → *Health Thresholds*

## What the colours mean

| Dot | Meaning |
|---|---|
| 🟢 | Healthy. Every indicator is inside its limits. |
| 🟠 | Warning. At least one indicator passed its **warning** threshold. |
| 🔴 | Critical. An indicator passed its **critical** threshold, or the server can't be reached. |
| ◯ | Not monitored, or monitoring is paused. |

**Hover the dot** to see which indicator caused the colour and its current value.

The dot shows the state **now**. When an indicator stays past a threshold for a few samples in a row, SqlVitals also records an **alert**, so you can see later when it started and ended. See [Alerts](Alerts).

## What is checked

| Indicator | In plain words | Warning | Critical |
|---|---|---|---|
| **CPU** | How busy SQL Server's processors were over the last minute | ≥ 75 % | ≥ 90 % |
| **Blocking** | How long the longest-blocked query has been stuck waiting for another | ≥ 30 s | ≥ 120 s |
| **Page life expectancy** | How long data stays in memory before it's pushed out. *Lower is worse.* | < 300 s | off |
| **Memory grants pending** | Queries queued because there isn't enough memory to start them | ≥ 1 | off |
| **Log space used** | The fullest transaction log on the server. The tooltip names the database. | ≥ 80 % | ≥ 90 % |
| **TempDB space used** | How full TempDB's data files are | ≥ 80 % | ≥ 90 % |

These are the defaults. **off** means that level isn't checked.

## Change the thresholds

1. Go to **⚙️ Settings → Health Thresholds**.
2. Each indicator has a **Warning** box and a **Critical** box. **Leave a box blank to turn that level off.**
3. Click **💾 Save thresholds**. The dots update straight away, and [alerts](Alerts) use the new values from the next sample. **↺ Defaults** puts the default values back in the boxes; click Save to use them.

The critical value must be past the warning one: higher, or lower for page life expectancy.

### Per-connection thresholds

Some servers always run hot, such as a reporting server that sits at 85 % CPU all night. To stop it showing 🟠 all the time without changing every other server:

1. Open that connection in **Settings**.
2. Tick **Use its own health thresholds** and enter its values.
3. Click **Save**.

Other connections keep using the shared thresholds.

## Background monitoring

With **Monitor in background** ticked (the default), a connection keeps collecting Live Metrics while you're looking at another one. That means:

- its **health dot stays current**;
- when you switch back, **its charts already show** what happened while you were away: the last 60 samples, about 10 minutes at the default 10-second interval;
- its **history** keeps filling, so you can look back later. See [History, Time Ranges and Baselines](History-Time-Ranges-and-Baselines).

Good to know:

- The **interval** and **Start / Stop** on the Live Metrics page control that connection's collector, including while it runs in the background.
- A server that **can't be reached** is retried less and less often, up to every 5 minutes, so it isn't hammered.
- **Entra MFA** connections, and SQL logins without a saved password, start background collection only after you've switched to them once in the session. This avoids surprise sign-in or password prompts.
- Untick **Monitor in background** for servers you rarely care about. Their dot shows ◯.

---

### Under the hood

- **Sources:** CPU comes from `sys.dm_os_ring_buffers` (scheduler monitor). Blocking is the longest `wait_time` of a blocked request in `sys.dm_exec_requests`. Page life expectancy and memory grants pending are Buffer Manager and Memory Manager counters. Log space is the maximum `Percent Log Used` across databases. TempDB is `Free Space in tempdb` against `Data File(s) Size`. All come from `sys.dm_os_performance_counters`.
- **No extra query:** blocking, log and TempDB are read by the same Live Metrics query that feeds the charts. Their figures aren't saved to history, but [alerts](Alerts) on them are.
- **Missing counters:** an indicator the server doesn't report (some counters are missing on certain Azure SQL tiers) is left out of the grade, not flagged.
- **Validation:** values out of range in a hand-edited `settings.dat` fall back to the defaults.
- **Code:** thresholds and grading are in `SqlVitals/Engine/Monitoring/` (`HealthThresholds`, `HealthRules`, `LiveMetricSample`). `HealthRules.Grade` grades each indicator separately; `Evaluate` (the dot) and the [alert tracker](Alerts#under-the-hood) both use it. Collectors are run by `Desktop/Services/MonitoringManager.cs`, one `MonitoringSession` per connection. The editor is `Desktop/Controls/HealthThresholdsEditor`.
- **Backoff:** unreachable servers retry with exponential backoff, capped at 5 minutes.
