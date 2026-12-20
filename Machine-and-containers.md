# Machine and containers

On the phone, open **Host** for Containers, Machine and Journal. At a desk, Containers and Machine have their own sections, with logs or processes beside the main view.

## Containers and logs

Choose a stack to see its containers, state, health, CPU, memory and disk use. Use **All / Running / Down / Unhealthy** or search to narrow the list. Matching stacks stay open while filtering.

Open a container to see its image, ports and load, then **Start**, **Stop**, **Restart** or logs. Stack controls bring its supported Compose stack **Up** or **Down**. Read the confirmation before affecting a whole stack.

Live logs distinguish stderr and follow the end until you scroll up. On the phone the dock stays through tab changes; at a desk logs use the right panel. The panel's own container cannot be stopped from its screen.

The panel offers these closed-list actions, not arbitrary Docker exec, package management or volume removal. [Terminal](Terminal-and-repository) is a separate raw-input facility.

## Resources and checks

**Machine** shows CPU, memory, disks, network, processes and probes, with history. Select a resource and period; distinguish a host process's current reading from a container's historical average or peak.

The status area names a stale or failed collector, Docker source or snapshot block. Do not treat an old chart as proof the host is quiet. Probes show reachability and latency of configured ports and external services; they are not an authenticated application test.

## Heavy runs

If the **Heavy-run queue** kit is enabled, supported heavy tests and builds wait for admission rather than competing without a limit. **Heavy runs** shows running and waiting entries, queue positions, requested memory, memory held and why the first entry waits.

Admission depends on available slots, host memory reserve, the agents' slice and memory/disk pressure. A free slot alone does not guarantee a start. The queue's host settings include `AACP_HEAVY_SLOTS`, `AACP_HEAVY_RESERVE`, `AACP_HEAVY_MEM` and `AACP_HEAVY_CPUS`; changes need the host configuration and executor restart described by the setting, not a button on this card.

The optional hook directs heavy launches through `aacpanel-exec -heavy -- COMMAND`. A waiting build is different from a hung model turn: inspect this card before interrupting the session. See [Troubleshooting](Troubleshooting#heavy-runs).

## Host shutdown

**Machine → Host shutdown** (`host.shutdown`) coordinates a planned reboot or poweroff. It sends a save cycle to all active managed sessions, collects `session_ready` replies, issues a stop and final warning one minute before the deadline (or halfway for a one-minute countdown), and marks saved sessions (`shutdown_saved`) so two-phase revival after reboot resumes them with a continuation message.

## Agents, panel release and certificate

**Agents** shows installed Claude and Codex versions and **Update now**. Codex updates check the protocol before moving daemons and can wait for busy turns. Claude's update also runs a short Stream contract check on Haiku, spending account usage. Updating `agy` stays outside **Agents**; the panel tracks `agy`'s release against its checked protocol contract and sends an `agy` notification when it moves past it. Sessions can keep the version they started with until restarted.

The panel's **Release** view reports its built version and a newer GitHub release when known. The automatic check can be disabled with `AACP_UPDATE_CHECK=0`. A failed check retains the last known release; offline operation is supported.

When LAN TLS is configured, the **Certificate** view shows the **served** name and expiry (read-only status, not a self-signed certificate download). With fourteen days or less left, an expiry alert asks you to inspect renewal; a replacement closes that certificate's alert. Managed renewal is described in [Access](Access#lan-tls).

## Subscription limits

Contour limit cards show Claude's and Codex's account windows and reading age, and Gemini quotas (`gemini-5h` / `gemini-weekly`) appear in **Sessions** and the desktop status bar. Claude readings come from the status line and a small model probe when due. The probe consumes usage; `AACP_LIMITS_EVERY` can lengthen its interval. Codex readings come from its daemon.

These are account windows, separate from [Usage](Usage-and-journals)'s Claude and Codex transcript totals (which do not include Gemini). A reset that has passed without a new reading does not prove an exact current API balance.
