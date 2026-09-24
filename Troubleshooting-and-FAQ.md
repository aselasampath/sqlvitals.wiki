# Troubleshooting and FAQ

## Connecting

**"Save" fails with a connection error.**
SqlVitals checks every connection before saving it. Check, in order:
1. The **server name**: include the instance (`host\INSTANCE`) or port (`host,1433`).
2. **Firewall**: can this PC reach the SQL port?
3. **Encryption**: an on-premises server with a self-signed certificate needs **Trust server certificate** ticked. An old server may need **Encrypt: Optional**.
4. **Credentials**: try the same login in SSMS.

**A screen shows a permission error.**
Your login lacks `VIEW SERVER STATE` (or `VIEW DATABASE STATE` on Azure SQL Database). See [Installation → Ask your DBA](Installation#ask-your-dba-for-permission).

**I'm asked for my password every time I start the app.**
**Remember password** is unticked for that connection. That's deliberate: passwords then never reach disk. Tick it if you prefer.

**My Entra MFA connection's health dot stays ◯.**
MFA connections start background monitoring only after you've switched to them once in the session, so you never get unexpected sign-in windows. Select it once after starting the app.

## Alerts

**The Alerts page has no alerts, but the health dot went 🟠.**
An alert needs the indicator past its threshold for **3 samples in a row** (30 seconds at the default interval), so a brief spike changes the dot without raising one. Lower **Settings → Alerts → Raise an alert after** to alert sooner. Alerts are also raised only for monitored, saved connections: the active one and those with **Monitor in background**. See [Alerts](Alerts).

**An alert ended with "Monitoring stopped".**
Nothing was watching any more: collection was stopped on Live Metrics, the connection was edited or removed, or SqlVitals closed (or was killed). If the problem is still there, a new alert starts once monitoring resumes. See [Alerts → When monitoring stops](Alerts#when-monitoring-stops).

## Screens and data

**A screen says a query timed out.**
Large servers can take longer than 30 seconds on heavy screens (Index Health, Implicit Conversions, Plan Cache Health). Raise **Settings → Command Timeout**.

**Query Store shows "Not Enabled".**
Query Store is off for the connected database. Ask your DBA: `ALTER DATABASE [YourDb] SET QUERY_STORE = ON;`. [Query Regressions](Query-Regressions) falls back to monitoring history in the meantime.

**Unused Indexes lists indexes I know are used.**
Usage counters reset when SQL Server restarts (and on Azure SQL failovers). "Unused" means *since the last restart*. Don't drop an index without checking how long the server has been up.

**Top Waits hasn't changed even though last night was terrible.**
Top Waits accumulates since the last restart, so one night barely moves months of totals. Use **Wait Trend** with a **24h** or **Custom** range instead.

**The history ranges (1h / 24h / 7d) are greyed out.**
You're on the ad-hoc connection, which isn't recorded. Save the connection in Settings.

**A history chart is empty or has gaps.**
History is only recorded while SqlVitals is running and the connection has **Monitor in background** on. Gaps are periods when it wasn't. Perfmon history exists only from version 0.30.

**Compare to baseline shows no dashed line.**
Nothing was recorded at the same time last week. Keep history for at least 14 days (**Settings → Monitoring History**).

**The Cardinality Misestimates or Skewed Parallelism tab is empty.**
These *(live)* tabs only show queries running at that moment, and need lightweight query profiling (default from SQL Server 2019 and in Azure SQL). Refresh while the problem is happening.

**A page stopped updating, and the status bar shows an error.**
When automatic refresh fails, SqlVitals shows the error in the status bar instead of popping up a dialog every few seconds. Fix the cause (often connectivity), then press **↻ Refresh**.

## SP Trace

**The badge says "DMV fallback".**
Your login can't create Extended Events sessions. You still get per-procedure totals. For per-call rows, see [SP Trace → Permissions](SP-Trace#permissions).

**Is a trace session left running on my server?**
No. It's dropped on Stop, when you leave the page, and when the app closes. A session left by a crash is removed at the next Start. To check or remove it by hand, see [SP Trace → Under the hood](SP-Trace#under-the-hood).

## General

**Does SqlVitals change anything on my server?**
No. It only reads diagnostic views. The one exception is SP Trace's temporary event session. Generated scripts are never run. See [Server Impact and Permissions](Server-Impact-and-Permissions).

**Does it send my data anywhere?**
No. There's no telemetry. Everything stays on your PC. See [Security and Privacy](Security-and-Privacy).

**The dark theme resets when I restart.**
Known limitation: the theme choice isn't saved yet.

**How do I report a bug?**
**Settings → Diagnostics → Open log folder**, take the latest `SqlVitals-yyyyMMdd.log` (passwords are already removed), and attach it to a [new issue](https://github.com/aselasampath/sqlvitals/issues) with what you did and what you expected.
