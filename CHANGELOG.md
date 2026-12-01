# Changelog

All dates are 2026.

## v0.9.5 (test build) — 1 Dec
The 0.9.4 diagnostics showed `fopen(..., "w")` working and the log set-up failing at step 1, with Windows error 0 and errno 0: nslog_init() opens the `-V` log with `"a+"`, and nxdk's `_PDCLIB_open()` has no case for the flags of `"a+"` (append|write|read-write: its switch has `"a"` = append|write, and for `"a+"` a case without the write flag that `_PDCLIB_filemode()` never produces), so it returns an invalid handle without setting any error. Patch 28 opens the log with `"a"`. No other use of `"a+"` exists in the sources.
- Hardware report 0.9.4: NSX-HANG.LOG, main thread stopped 8778 ms in phase "scheduler" on en.wikipedia.org/wiki/Xbox with 2672 KB free memory; no NETSURF.LOG to analyse yet.

## v0.9.4 (test build) — 1 Dec
Hardware report: with JavaScript on, 5 minutes of Wikipedia with images left 22 MB free on the home page (0.9.3 fix confirmed); but `NETSURF.LOG` could not be created on D: nor on E:, with Windows error 0 and "remove/rename: 2" (no old copy), so no log of the session exists.
- `fopen()` of the C library needs a heap block, a kernel mutex (`NtCreateMutant`) and then `CreateFile`; error 0 means the failure was not in `CreateFile`, or the open worked and `nslog_init()` failed afterwards. Patch 27 records the failing step of `nslog_init()` (open, stream set-up, libnslog filter/callback/uncork) and the error at that moment; `NSX-ERROR.LOG` also gets the `fopen` error and errno, a direct `CreateFile` probe, a direct `NtCreateMutant` probe and the free memory. The open is retried once after 100 ms.
- No behaviour change otherwise. Normal log path checked on the PC build under ASan.

## v0.9.3 (test build) — 26 Nov
Memory audit after the console ran out of memory on Wikipedia with JavaScript on. New PC test: `leak0..7.html` (250 paragraphs, a 120-row table, 400 script-made elements with closures and a self-referencing `window` object) follow each other by meta refresh for 150 s; heap figures from glibc `mallinfo2` on the PC build.
- QuickJS GC point beyond the memory limit (`tools/qjs_nsx_patch.py`, applied by `build_quickjs.sh`): after each GC the next one was set at 1.5× the memory in use, so at 4.5 MB of a 6 MB limit no GC could happen before "out of memory", while the scripts of pages already left waited as garbage. The point is now halfway between use and limit. Patch 26 also runs a GC when a page's context is freed (the window's runtime is shared by all its pages).
- Pages no longer shown (DOM, layout, script context) were destroyed by an hlcache sweep every 20 s; now every 2 s (patch 26).
- PC result, JavaScript on: before, 44 pages in 150 s, only 7 script contexts created, "out of memory" errors, heap rising to 91 MB; after, 135 pages, 135 contexts, no errors, heap 18–26 MB. JavaScript off: heap peaks 86 MB → 16 MB. ASan/TSan/our-libc suites clean, and the leak run is clean under ASan and TSan.

## v0.9.2 (test build) — 26 Nov
- Memory guard used only the kernel's free pages (`MmQueryStatistics`). pdclib's dlmalloc (Win32 mmap emulation) keeps freed memory in its segments and rarely returns it, so after Wikipedia with JavaScript the console showed 2.5 MB free on the home page and every navigation was stopped as "Low memory". When the kernel figure is below 12 MB, the guard and the status bar now count `nsx_mem_avail_kb()` = free pages + (heap footprint − heap in use), and the purge also calls `dlmalloc_trim()`; the log line gives both figures.
- Log could not be opened on hardware (`could not open D:\NETSURF.LOG (errno 0)`; pdclib does not map every Windows error). The log now falls back to `D:\NETSURF2.LOG`, then `E:\NETSURF.LOG`; `NSX-ERROR.LOG` records the Windows error codes of the open, remove and rename attempts.

## v0.9.1 (test build) — 26 Nov
- TLS cipher order (`tls_suites()` in `src/fetch_xbox.c`): ChaCha20-Poly1305 suites first (TLS 1.3 and 1.2 ECDHE), then every other suite mbedTLS supports in its own order. Logged once at start (`[NET] TLS cipher order`); the negotiated suite is now part of each `[NET]` line. On the PC, a server that honours client preference picks ChaCha20 for both TLS 1.3 and 1.2.
- JPEG decode-time scaling (patch 22): `scale_denom` 2/4/8 while the result keeps at least 800×600 pixels; `c->width/height` stay the original size, so layout is unchanged. 4000×3000 → 1000×750 (3 MB instead of 48 MB).
- `runtime.js` bytecode cache (patch 23): compiled once per session with `JS_EVAL_FLAG_COMPILE_ONLY`, serialised with `JS_WriteObject` (without source text: 120 KB instead of 390 KB), and loaded with `JS_ReadObject` + `JS_EvalFunction` for every later page. PC: 11 ms to compile vs 1 ms to load.
- Per-site JavaScript (`src/xbox_sites.c`, patch 24): `D:\data\js-sites.txt` (`+site` / `-site`, subdomains included, longest match wins) overrides `enable_javascript` in `html_create_html_data`; *Settings → JavaScript on <site>* cycles default / always on / always off.
- Reader mode (Start menu): toggles `author_level_css` (reset to on at every start). Upstream already skipped `<link>` sheets and `style=""`; patch 25 leaves `<style>` sheets out of the selection context too.
- Dark mode (*Settings*): `resource:dark.css` (new `res/dark.css`, `!important` user rules) replaces `user.css` (patch 25).
- Bookmarks: Black on a bookmarked page offers to remove it; Black on the bookmarks page lists them for removal (`nsx_bookmark_button`).
- Screenshots (Start menu): 24-bit BMP of the screen to `<download drive>:\Screenshots\NSXnnnn.BMP`, falling back to `D:\Screenshots`.
- Screensaver (`xbox_screensaver`, default 5 min, *Settings*): idle time tracked in `nsfb_xbox.c`; the saver keeps calling `schedule_run()` so loads and downloads continue, swallows the waking input and repaints the page.
- Host tests: jpeg.c is now built on the PC (IJG libjpeg 9b from SDL2_image) with `WITH_JPEG`; new scripts for the features above; all suites clean under ASan, TSan and the our-libc build.

## v0.9.0 (test build) — 23 Nov — JavaScript (experimental)
- QuickJS-ng v0.17.0 built for nxdk (`tools/build_quickjs.sh`, shims in `qjsshim/`) with the netsurf-switch QuickJS backend and its hand-written DOM bindings and `runtime.js` web-platform shim (embedded by `tools/gen_runtime_js.py`). Off by default; *Settings → JavaScript*.
- Limits (patch 17): `xbox_js_memory` MB per runtime (default 6, clamped 2–24), 384 KB JS stack, GC threshold 512 KB, `script_timeout` 5 s. A page's script context costs about 1 MB (patch 21 logs `[PERF] JS context ready`).
- pdclib leaves `acosh asinh atanh cbrt exp2 expm1 log1p log2 logb fdim fma nextafter scalbn scalbln nan ilogb lrint lround` as `assert(0)` stubs (which halt the console); real implementations in `src/xbox_libc.c` (≤ 2 ulp against glibc, exact for powers of two in `log2`), redirected by `xbox_compat.h`.
- `tools/audit_stubs.py`: finds every `assert(0)` stub in nxdk's pdclib/xboxrt/winapi sources and fails if the linked program calls one. Clean for this build.
- NetSurf fixes found with JavaScript on: form-less controls leaked on every box-tree rebuild after DOM changes (patch 19); `write_entries`/`write_blocks` leaked path strings (patch 18); form-less `<button>` showed "form can not be submitted" (patch 20).
- Host tests: `run_js.sh` (DOM/Math/JSON/RegExp/timers, endless loop stopped after 5 s, memory hog stopped by the limit, inline and `addEventListener` click handlers) clean under ASan, TSan and the our-libc build; full suites clean.

## v0.8.4 (test build) — 23 Nov
- Memory guard (`fb_memory_guard`): below 12 MB free `llcache_clean(true)` every 5 s; below 7 MB the loading page is stopped with an on-screen message. The full CNN page had taken a 64 MB console to 7.4 MB. Testable on the PC with `NSX_FAKE_FREE_KB`.
- Local history window: the page that was still loading painted over it (fbtk has no occlusion); the browser widget now skips drawing while it is shown, closing it (click or any controller command) repaints the page, and the graph is plotted at the widget position minus the scroll offset.
- Single-word hosts (`https://google/`) are searched instead of failing DNS.

## v0.8.3 (test build) — 23 Nov
- Crash on exit to the dashboard (IGR) in a session whose `NETSURF.LOG` could not be opened: `nslog_finalise()` called `fclose(NULL)`, and logging after finalise would write to a NULL stream (patch 16). A failed log open is now recorded in `NSX-ERROR.LOG` with `errno`. Reproduced and verified on the PC by making the log path unopenable.
- Data race (TSan, intermittent): the fetch worker wrote `t_end` outside `g_lock` while the main thread read it; now written under the lock and snapshotted with the result.
- `run_all.sh` keeps the log of every failing script (`fail_*.log`).

## v0.8.2 (test build) — 23 Nov
- **Crash on html.duckduckgo.com fixed** (first crash captured by the v0.8 crash handler: access violation in `qsort` under `g_setup` in `layout_grid.c`). The netsurf-switch grid code sorted items with a comparator that compared item addresses and never returned 0, not even for an item against itself; pdclib's quicksort has no bounds checks in its partition scans and walked off the array. The comparator now uses a document index (patch 15 in `tools/patch_netsurf.py`), and `qsort` is replaced program-wide by a bounds-safe insertion sort/heapsort in `src/xbox_libc.c` that cannot leave the array whatever the comparator returns (unit-tested with inconsistent and random comparators under ASan).
- Settings menu: no repaint of the page between successive menus (`nsx_menu_keep`), which caused the flicker on every change.
- Start-up splash: `res/splash.png`, generated by `tools/make_splash.py` from NetSurf's own logo with "Original Xbox Edition" and the version; shown while fonts, history and cookies load, at least 2 s, skippable with any button; edge pixels extend it to larger video modes.

## v0.8.1 (test build) — 23 Nov
Compared against the other NetSurf console ports (Switch, 3DS) and upstream NetSurf. The Switch fork has no newer commits and the 3DS port is older than our base; upstream NetSurf and its libraries had fixes the fork lacks. They are now kept as patches in `tools/upstream/<tree>/` and applied in order by `tools/patch_netsurf.py` (verified on a pristine fork):
- libcss: `calc()` division by zero (SIGFPE crash, 113dc45), reads past the token vector in `calc()` and media lists (499f1c4, 006ffc4), `vh`/`vw` swapped (cbbeaaf), lengths rounded to the nearest pixel instead of truncated (5a55fad, dd7fad1, 5400b30, 204bad0, e6f6795, 2212165), saturating fixed-point add/subtract (625edc4, d1e0b2a ported), flex shorthand (ef5dbb1, 0c4f519), inline-style cascade origin (6d1a9ff), relative positioning (1e18694, 58bff86), column-gap percentages (83c4d9a), `calc()` whitespace (383b7bc), `::first-letter` (628abea).
- libnsgif: LZW off-by-one (2255b2f), use of an unallocated previous frame (69c1120), background restore (5f64dc9).
- libnsbmp: RLE trailing padding and odd widths (c958054, 3e54099, 66ca447).
- libsvgtiny: DOM string leaks and error-path fixes (d3ad22d, 1785d0d, caae4d6), safer float→int in gradients (aea9336).
- netsurf: `https://host:443/` normalised to the default port (597329f), bounded `realpath` fallback (703224c), corestrings init state (35e53fe), scripts inserted by JS (6ef837d).
- NetSurfX: `getcwd()` wrote one byte past a 3-byte buffer.

## v0.8.0 (test build) — 23 Nov
Stability
- Root cause of the Google freeze addressed: nxdk's `LWIP_PLATFORM_ASSERT` asserts its message string (always true), so when the kernel pool allocation in the NIC receive DPC failed, `rx_callback` wrote through a null pointer at DISPATCH_LEVEL. The frame is now dropped and returned to the NIC (patch in `tools/patch_nxdk.py`).
- Receive path sized for a browser: 128 NIC receive buffers and a 24-segment TCP window (was 64 buffers shared by every socket with a 45-segment window each). `LWIP_DEBUG` compiled out.
- Unhandled exceptions: nxdk's `WinapiThreadStartup` (every thread, `main()` included) now runs under an SEH frame calling the filter set with a new `SetUnhandledExceptionFilter`. NetSurfX's filter writes `NSX-CRASH.LOG` (exception, registers, likely return addresses), shows a crash screen and reboots to the dashboard; at DISPATCH_LEVEL it never touches the file system. `tools/symbolize.py` maps the addresses with `nsx.map`.
- Logs are durable: `NtFlushBuffersFile` after `fflush` (every 2 s and on every page load/event), so `NETSURF.OLD` survives a freeze or power cycle.
- Watchdog: on-screen notice after 8 s, `NSX-HANG.LOG`, automatic return to the dashboard after 3 minutes. Heartbeat/phase are atomics (TSan-clean).
- `_xbox_assert` is IRQL-aware: no file I/O at DISPATCH_LEVEL (deferred to the main loop).
- NetSurf fixes: find-in-page leaked its match-list head; contents destroyed without being closed leaked their search context; empty resources passed `NULL` to `memcpy`.

Google
- Google Search (and the Google home page) is answered locally with a redirect to DuckDuckGo HTML, keeping the query (`src/xbox_rewrite.c`, unit-tested). Setting: *Google searches*.

Performance
- TLS: P-256 offered first (fastest key exchange in mbedTLS on a 32-bit P3); TLS 1.3 session tickets captured after the handshake for resumption.
- Memory cache sized from free RAM at start-up (an eighth, 3–8 MB); `memory_cache_size:0` = automatic.

English
- The whole UI, help, on-screen keyboard (now with Western European accents), home page, README, settings and logs are in English. `Accept-Language: en-US, en`, US keyboard layout by default. Log tags are now `[NET]`, `[PERF]`, `[ERROR]`; files `NSX-HANG.LOG`, `NSX-ERROR.LOG`, `NSX-CRASH.LOG`, `data\CLEAR.TXT`.
- Search engines: DuckDuckGo (HTML, default), DuckDuckGo Lite, Wikipedia (en), Mojeek, FrogFind.

## v0.7.2 (test build) — 13 Nov
- Fixed a hard freeze ("Assertion failed … strtof") on pages with modern CSS: nxdk's `strtod`/`strtof`/`strtold`/`atof` are `assert(0)` stubs. NetSurfX now ships its own (tested against glibc on 200,000 inputs), plus `lroundf`/`llroundf` used by SVG rendering.
- The nxdk/pdclib `printf` family ignores `%f/%e/%g` without consuming the argument, which shifted every following argument. Replaced with stb_sprintf (public domain).
- Link-time audit: no `assert(0)` stub from nxdk is referenced any more.
- `_xbox_assert` overridden: failed assertions are logged to `NSX-ERRO.LOG` instead of halting the CPU.

## v0.7.1 (test build) — 13 Nov
- Diagnostics on by default: `NETSURF.LOG` (flushed every second, capped at 8 MB, previous session kept as `NETSURF.OLD`), `[REDE]` per-request timings, `[PERF]` page times, heap and free-memory stats, slow-redraw reports.
- Watchdog thread writes `NSX-BLOQUEIO.LOG` when the main loop stalls for more than 8 s.
- Optional on-screen stats in the status bar.

## v0.7 — 13 Nov
- D-pad spatial navigation between links and form fields.
- Streaming downloads straight to disk (memory-safe for large files), with progress, cancel, redirect following and FATX-safe file names; E:/F:/G: partitions mounted.
- "Site version" setting: normal, mobile, light (Opera Mini) or text (Links) user-agent.

## v0.6 — 13 Nov
- HTTP keep-alive connection pool with dead-connection retry; in-app DNS cache.
- Disk cache in `D:\cache` (64 MB); a failing cache no longer prevents startup.
- Fast `memcpy`/`memmove`/`memset`/`memcmp`/`strlen` (pdclib's versions are byte-by-byte).
- lwIP socket table raised from 4 to 16 — image-heavy pages were silently failing.
- Cookies, history and the cache index are now saved on every exit path, including in-game reset.
- Start menu, persisted history, find in page, settings screen, clear browsing data.
- USB keyboard (Portuguese/US layouts, dead keys) and mouse support.

## v0.5 — 13 Nov
- Rebased on the netsurf-switch fork: CSS grid, custom properties, `calc()`, gradients, shadows, rounded corners, `<details>`/`<dialog>`/`[hidden]`.
- Two upstream flexbox fixes (inline children are now blockified; `flex: 1` distributes space equally).
- Web fonts (TTF/OTF and WOFF via an in-house converter) with memory caps and eviction.
- SVG (libsvgtiny + vendored expat) and WebP (vendored libwebp decoder).

## v0.4.x — 12 Nov
- First complete browser: framebuffer frontend for the Xbox, on-screen keyboard, help screen, bookmarks, zoom, 720p option, overscan, in-game reset.
- v0.4.1: the on-screen keyboard no longer reopens after typing.
- v0.4.2: hid the duplicate scrollbars and fixed the toolbar icons disappearing.

## Phase 3 — 12 Nov
- Networking through lwIP using the dashboard configuration (including manual DNS).
- HTTPS with mbedTLS 3.6 (custom threading, entropy and time glue), confirmed on real hardware.

## Phase 2 — 12 Nov
- NetSurf 3.11 core and libraries cross-compiled with nxdk; POSIX/Win32 shims (files, directories, time, iconv, gzip).

## Phase 1 — 12 Nov
- nxdk bootstrap: a minimal XBE with video output and controller input.
