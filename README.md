# SimpleHost

**A Windows 11 app to manage your `hosts` file, organized by category.**

SimpleHost is a native Windows 11 desktop application for editing the Windows `hosts`
file (`C:\Windows\System32\drivers\etc\hosts`) with full create / read / update / delete
support. Instead of a flat, comment-cluttered text file, your entries are grouped under
**categories you define** — with an always-on-top **"No category"** group for anything
uncategorized.

Because the system `hosts` file is protected, SimpleHost must be **run as administrator** to
save changes to it. Any other `hosts` file can be edited without elevation.

![The main window of SimpleHost: the entries of a hosts file, each with its switch, and the form to add one](docs/screenshot.png)

---

## Features

### Core

- **CRUD entries** in the Windows `hosts` file.
- **Optional per-entry Description** — attach a free-text note to any entry. It is stored
  as the trailing `#` comment on the entry's line, so the file stays a completely valid,
  portable `hosts` file.
- **User-defined categories** — group entries however you like. Uncategorized entries
  appear in a **"No category"** group pinned to the top of the list.
- **Drag-and-drop** to reorder entries and move an entry from one category to another.
- **Enable / disable** an entry without deleting it (toggles the leading `#`).
- **Automatic backup** of the `hosts` file before every write.
- **Optional DNS cache flush** (`ipconfig /flushdns`) after saving, so changes take
  effect immediately.
- **Deep links** — the app handles `simplehost://` links (see
  [below](#url-protocol-deep-links) for what is still missing).

### Managing entries at scale

- **Search** by hostname, IP address, or description, in a single box.
- **Bulk category toggle** — enable or disable an entire category in a single click.
- **Profiles** — save the current setup under a name, e.g. "Work" or "Home", then preview it
  or switch back to it later. A "Default" profile keeps the file as it was the first time the
  app ran.
- **Import / export** — import the entries of another `hosts` file (they land in "No
  category"), or export the whole configuration.
- **Subscriptions** — subscribe to a `hosts` list (e.g. an ad-block list), by URL or by local
  file path, and refresh it on demand into its own category. The list of subscriptions is
  kept in memory: it is lost when the app exits.
- **Bulk multi-select operations** — move, toggle, delete, or re-categorize many entries
  at once.

### Safety

- **Pending-changes diff + explicit Apply** — preview exactly what will be written to the
  system file before it is modified.
- **Conflict / duplicate detection** — warns when the same hostname maps to multiple IPs,
  or when a line is duplicated.
- **Inline IP / hostname validation** as you type, backed by the domain value objects.

### Polish

- **Follows the system light/dark theme** (Fluent, Windows 11).
- **System tray** quick toggles for profiles and categories, without opening the main
  window.

---

## Requirements

- **Windows 11**
- **.NET 10 Desktop Runtime** (for framework-dependent builds)
- **Administrator rights** — required to save changes to the system `hosts` file

---

## How categories are stored

Categories are stored **inside the `hosts` file itself**, as structured `#` comment
markers. This keeps the file a completely valid, portable, standalone `hosts` file — there
is no separate database or config that can drift out of sync, and the file still works if
you copy it to another machine or edit it by hand.

A category is introduced by a marker comment; every entry line below it (until the next
marker) belongs to that category:

```text
# Managed by SimpleHost — https://github.com/…/simplehost
# Editing the category markers by hand is fine; keep them on their own line.

127.0.0.1        localhost                 # (no category — always listed first)
::1              localhost

# [SimpleHost:Category] Development
127.0.0.1        api.myapp.test
127.0.0.1        web.myapp.test            # local frontend
# 127.0.0.1      staging.myapp.test        # disabled entry (kept, not active)

# [SimpleHost:Category] Ad blocking
0.0.0.0          ads.example.com
0.0.0.0          tracker.example.net
```

- Entries **not** under any `# [SimpleHost:Category]` marker are shown under **"No
  category"**, at the top of the list.
- An entry's optional **Description** is the free text after a trailing `#` on its line
  (e.g. `# local frontend` above). It is shown next to the entry throughout the app and
  preserved verbatim in the file.
- A **disabled** entry is just a commented-out (`#`) `hosts` line — it stays in place but
  does not resolve.
- **Entry order and category membership map directly to line order** within each marked
  block. Drag-and-drop reordering or moving an entry between categories is persisted
  simply by rewriting the file in the new order — no separate ordering metadata is needed.

---

## Administrator rights / elevation

The `hosts` file lives under `C:\Windows\System32\drivers\etc\`, which only administrators
can modify. SimpleHost therefore:

- Checks for administrator rights when you apply changes to the system file, and refuses to
  write without them. The app does **not** ask for elevation by itself: right-click
  `SimpleHost.exe` and choose **Run as administrator**.
- Writes an **automatic backup** of the current `hosts` file before applying any change,
  so you can always roll back.

---

## Running against a custom `hosts` file (no elevation)

By default SimpleHost targets the protected Windows system `hosts` file, which requires
elevation to write. For local testing — or just to explore the app without touching your
system configuration — point it at **any custom file** instead. A custom file is read and
written **without administrator elevation**, so your real
`hosts` file is left completely untouched.

The repository ships a ready-made sample at
[`samples/hosts.sample`](samples/hosts.sample) that already contains a realistic mix:
a couple of uncategorized entries, three `# [SimpleHost:Category]` groups, several inline
`#` comments, and a disabled (commented-out) entry.

Select the file in either of two ways — checked in this order of precedence:

1. **`--hosts-file <path>` command-line argument** (highest precedence):

   ```bash
   ./src/SimpleHost.Presentation/bin/Debug/net10.0-windows/SimpleHost.exe --hosts-file samples/hosts.sample
   ```

2. **`SIMPLEHOST_HOSTS_FILE` environment variable** (used when the argument is absent):

   ```bash
   SIMPLEHOST_HOSTS_FILE=samples/hosts.sample ./src/SimpleHost.Presentation/bin/Debug/net10.0-windows/SimpleHost.exe
   ```

When neither is set, SimpleHost falls back to the system file
`C:\Windows\System32\drivers\etc\hosts` (which *does* require elevation). Either a relative
or an absolute path works; copy the sample somewhere writable and edit it freely — because
it is a completely valid, standalone `hosts` file, you can re-run against it as often as you
like without ever affecting your real system configuration.

---

## URL protocol (deep links)

SimpleHost handles links of a custom `simplehost://` URL scheme. It receives the link as its
command-line argument; if the app is already running, the link is handed to that instance.

> **Not wired yet:** the app does not register the scheme with Windows. The code exists
> (`WindowsUrlSchemeRegistrar`), but nothing calls it, so a link only works from a browser
> once the scheme is registered by hand.

| Action  | Example |
|---------|---------|
| Add     | `simplehost://add?ip=127.0.0.1&hostname=example.test&category=Development&comment=demo` |
| Update  | `simplehost://update?hostname=example.test&ip=127.0.0.2&category=Staging` |
| Delete  | `simplehost://delete?hostname=example.test` |
| Enable  | `simplehost://enable?hostname=example.test` |
| Disable | `simplehost://disable?hostname=example.test` |

- **`update`, `delete`, and `disable` always prompt for confirmation** before touching the
  `hosts` file. Any web page can trigger a link, so destructive actions are never silent.
- A link stages a **pending change**: nothing is written until you apply it.
- On `add`, the optional `comment` parameter sets the new entry's **Description** (the
  trailing `#` note on its line).

---

## Architecture

SimpleHost follows **Clean Architecture** — one project per layer, with all dependencies
pointing **inward**. The domain knows nothing about WPF, the file system, or the registry,
which keeps the core fully unit-testable without Windows.

```text
┌─────────────────────────────────────────────┐
│ Presentation   WPF (MVVM) · system tray ·    │  →  depends on Application
│                simplehost:// links           │
├─────────────────────────────────────────────┤
│ Infrastructure  hosts reader/writer · backup │  →  implements Application ports
│                 · DNS flush · URL registration│
├─────────────────────────────────────────────┤
│ Application     use cases (add/update/delete/ │  →  depends on Domain
│                 reorder/move) · ports         │
├─────────────────────────────────────────────┤
│ Domain          HostEntry · Category ·        │  →  no dependencies
│                 IP / Hostname value objects   │
└─────────────────────────────────────────────┘
```

- **Domain** — entities (`HostEntry`, `Category`), value objects (IP address, hostname),
  and domain rules. No external dependencies.
- **Application** — use cases for the CRUD / reorder / move operations, defined against
  interfaces (ports) such as `IHostsFileRepository`.
- **Infrastructure** — adapters: the `hosts`-file reader/writer that parses and serializes
  the `#`-marker format, backup, DNS flush, and Windows registry registration of the
  `simplehost://` scheme.
- **Presentation** — the WPF UI (MVVM), the system tray, and the `simplehost://` deep-link
  entry point. The view models live in their own project, free of WPF, so that they are
  tested without Windows.

---

## Testing & quality

- **Detroit-style (classicist) TDD** — tests assert on observable **state / output** using
  **real** domain and application objects. Test doubles are used only at the true external
  boundaries (file system, registry, DNS). The `#`-marker **parse ⇄ serialize round-trip**
  is a prime state-based test target.
- **Coverage**, measured with **coverlet**: 1,287 tests cover 98.9% of the lines and 96.4% of
  the branches (everything but the WPF project, which has no tests).
- **Mutation testing** with **Stryker.NET**: the domain scores 97.5%.

The target is 100% for both. There is no CI yet, so nothing enforces it.

```bash
# Run the test suite with coverage
dotnet test --collect:"XPlat Code Coverage"

# Run mutation testing on a layer (dotnet tool install -g dotnet-stryker)
cd tests/SimpleHost.Domain.Tests && dotnet stryker
```

Test stack: **xUnit** + **Shouldly**.

---

## Development (on Debian WSL)

SimpleHost is developed on Debian under WSL2 and built with the cross-platform .NET SDK.
The app itself runs on the **Windows host** (WSL2 interop can launch the built `.exe`
directly).

**Prerequisites:** install the **.NET 10 SDK** on Debian.

```bash
# Restore and build from the repo root
dotnet restore
dotnet build

# Launch the built executable on the Windows host (WSL2 interop)
./src/SimpleHost.Presentation/bin/Debug/net10.0-windows/SimpleHost.exe
```

Notes for WSL development:

- The real Windows `hosts` file is reachable read-only at
  `/mnt/c/Windows/System32/drivers/etc/hosts` for inspection during development.
- **Do not point the app at the real file while developing.** Use the bundled
  [`samples/hosts.sample`](samples/hosts.sample) via `--hosts-file` (or
  `SIMPLEHOST_HOSTS_FILE`) so tests and manual runs never touch your system configuration —
  see [Running against a custom `hosts` file](#running-against-a-custom-hosts-file-no-elevation)
  above. Writing the real file also requires elevation, which only happens when running the
  app on the Windows host.

---

## App icon

Every icon the app shows is driven by **one source image**:

```text
src/SimpleHost.Presentation/Assets/app-icon.png
```

**To change the icon, replace that single PNG** (a square image, ideally 256×256, is best)
and rebuild — no other step. That one file feeds all three places SimpleHost shows an icon:

- **the `SimpleHost.exe` file icon** — a multi-resolution `.ico` (16/24/32/48/64/128/256 px)
  is regenerated from the PNG on every build and embedded into the executable by the compiler;
- **the window** — the title-bar icon and the taskbar / Alt-Tab thumbnail;
- **the system-tray icon.**

The PNG → `.ico` conversion runs as a build step (the `GenerateAppIcon` target in
`SimpleHost.Presentation.csproj`, backed by the small `tools/IconGenerator` helper). It uses
the cross-platform [SixLabors.ImageSharp](https://github.com/SixLabors/ImageSharp) library —
**no `System.Drawing.Common`, no ImageMagick** — so it also works on the Linux/WSL
`dotnet publish` host used by `scripts/package-windows.sh` (`make build`). The generated
`.ico` lives under `obj/` and is never committed; only the source PNG is.

---

## Building a release

From Linux / WSL, `make build` packages a self-contained build into `dist/SimpleHost/`, with
the sample `hosts` file and a launcher that opens it. Or publish it yourself:

```bash
# Framework-dependent (smaller; requires the .NET 10 Desktop Runtime on the target machine)
dotnet publish src/SimpleHost.Presentation -c Release

# Self-contained (larger; bundles the runtime, no install needed on the target)
dotnet publish src/SimpleHost.Presentation -c Release --self-contained -r win-x64
```

Choose **framework-dependent** for the smallest artifact when the runtime is already
present, or **self-contained** to ship a single portable build with no runtime
prerequisite.

---

## Project status

**Usable, not released yet.** What [Features](#features) lists is in the app. There is
no packaged download: [build it yourself](#building-a-release).

Written but not wired into the app:

- the registration of the `simplehost://` scheme with Windows;
- a command-line companion mirroring the `simplehost://` actions.

---

## License

Released under the [MIT License](LICENSE). © 2026 Ingenioz IT.
