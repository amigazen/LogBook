# LogBook

The system log for Amiga Workbench — a unified logger where applications, libraries, and tools send syslog-style messages to a central engine for display, file storage, listeners, and optional serial mirror.

## [amigazen project](http://www.amigazen.com)

*A web, suddenly*

*Forty years meditation*

*Minds awaken, free*

**amigazen project** is using modern software development tools and methods to update and rerelease classic Amiga open source software. Projects include a new AWeb, Amiga Python 2, and the ToolKit project – a universal SDK for Amiga.

Key to the amigazen project approach is ensuring every project can be built with the same common set of development tools and configurations, so the ToolKit project was created to provide a standard configuration for Amiga development. All *amigazen project* releases will be guaranteed to build against the ToolKit standard so that anyone can download and begin contributing straightaway without having to tailor the toolchain for their own setup.

LogBook 3.0 continues the FarPrint debug-harbour concept originated by Olaf Barthel and developed through FarPrint v2.2 by Torsten Juergeleit. The amigazen project reimplementation is not affiliated with those authors.

The amigazen project philosophy is based on openness:

*Open* to anyone and everyone – *Open* source and free for all – *Open* your mind and create!

PRs for all projects are gratefully received at [GitHub](https://github.com/amigazen/). While the focus now is on classic 68k software, it is intended that all amigazen project releases can be ported to other Amiga-like systems including AROS and MorphOS where feasible.

## About LogBook

LogBook is the Workbench desktop log. Programs and libraries that cannot use the console or serial port directly — shared libraries, device code, CLI tools, and ARexx scripts — send messages to a central **LogBook** engine. The engine applies RFC (syslogd) timestamps, routes output by priority and facility, and delivers lines to log files, registered listeners, an optional Commodity log viewer, and (when enabled) a serial port mirror.

LogBook 3.0 replaces the FarPrint v2.2 dependency on intuisup.library and arp.library with AmigaOS 3.1 native components (gadtools, Intuition, ASL). It combines the FarPrint harbour model with BSD syslog semantics (priority, facility, log mask, configurable routing) and a drop-in replacement **debug.lib** that routes `kprintf` to LogBook instead of the UART.

## New Features in LogBook 3.0

- **logbook.library:** Shared library LVO API (`LbLog`, `LbLogFmt`, `OpenLog`, `SetLogMask`, `LbLogEnabled`, listeners) with task-name caching and fallback logging when the engine is not running
- **Unified debug.lib:** Replace Commodore's `debug.lib` with the LogBook build; existing `kprintf` / `KPutStr` debug code works without source changes
- **Syslog semantics:** BSD priorities and facilities, global log mask, RFC 3164-style output with deferred timestamps applied by the engine
- **Logbook commodity:** Workbench commodity with **Ctrl-Alt-L** hotkey to open/close the viewer; auto-open on high-severity messages
- **Listeners:** External tasks subscribe via `AddLogBookListener()` and receive stamped RFC lines on a private MsgPort
- **LOG: assign:** DOS handler redirects file writes to the log
- **ARexx:** Port `LOGBOOK`, command `LOG "message" PRI=err`
- **Serial mirror:** Optional replication to serial (off by default); when on, serial is written first

## Features

- **Client API:** `logbook.library` LVOs, `logbook.lib` link stub (`SendText`, `LB_PRINTn`), trace macros (`LB_TRACE`, `LB_ENTER`, `LB_EXIT`)
- **Engine:** MsgPort `LogPort`, repeat suppression, config reload, serial-first dispatch when mirroring
- **Viewer:** GadTools listview, flush/clear/mark/save, interactive `LM_REQTXT` / `LM_REQNUM` requests (FarPrint compatible)
- **Fallback:** When the engine is absent, clients log to `RAM:logbook.log` and optionally `RAW:LogBook/AUTO/CLOSE/WAIT`
- **Runtime log level:** Clients call `LbLogEnabled()` at startup — no separate DEBUG build required to branch logging code
- **Wire compatibility:** `LM_LOG` (formerly `LM_ADDTXT`) on `LogPort`; legacy plain-text clients still work



## Frequently Asked Questions

### What is LogBook?

LogBook is the system logging service for Amiga Workbench. Applications send messages to the LogBook engine, which timestamps them, applies routing rules, and delivers output to files, the Commodity log viewer, registered listeners, and optionally the serial port.

### How is LogBook related to FarPrint?

LogBook 3.0 is the amigazen project evolution of FarPrint — same `LogPort` message protocol for basic text (`LM_LOG`), extended with syslog priority/facility, `logbook.library`, and a unified debug.lib. 

### Can I use my existing kprintf debug code?

Yes. Link LogBook **debug.lib** and **logbook.library** instead of the NDK `debug.lib`. No `#ifdef DEBUG` changes are required if you use `LbLogEnabled()` for runtime branching; kprintf calls route to LogBook automatically.

### Does LogBook work without the commodity running?

Yes. `logbook.library` falls back to `RAM:logbook.log` (and optionally a RAW console window) when `LogPort` is not available. Centralized routing, the viewer, listeners, and ARexx require the `Logbook` engine to be running.

### Can I contribute?

Yes. Code, testing, documentation, and example clients are welcome. See the repository and [amigazen project](https://github.com/amigazen/) for how to submit pull requests.

## Contact

- **GitHub:** https://github.com/amigazen/LogBook/
- **Web:** http://www.amigazen.com/toolkit/ (Amiga browser compatible)
- **amigazen:** toolkit@amigazen.com

## Acknowledgements

*Amiga* is a trademark of **Amiga Inc**.

Original FarPrint concept by **Olaf Barthel** (1990). FarPrint v2.2 by **Torsten Juergeleit** (1992). LogBook 3.0 unified system logger by **amigazen project** (2026). SysLog and debug.lib patterns draw on classic Amiga work by Petri Nordlund, Michael Letowski, and Commodore.
