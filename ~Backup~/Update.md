# Update — 2026-09-10

Jump List parsing overhaul. The reader now handles **both** jump list file
formats, no longer silently drops entries, survives malformed data, and resolves
URLs / UWP targets / non‑ASCII paths correctly.

Files changed:

| File | Change |
|------|--------|
| `Jump List Reader/Classes/parseJumpList.vb` | Format detection + dedicated `*.customDestinations-ms` reader; hex stream names; per‑entry error isolation; DestList fixes |
| `Jump List Reader/Classes/parseShellLink.vb` | PIDL (LinkTargetIDList) parsing; Unicode `LinkInfo` paths; lossless ANSI fallback; hardened time parsing |
| `Jump List Reader/Classes/AppID.vb` | Fixed a duplicate‑key crash in the AppID table; made the lookup case‑insensitive and null‑safe |

No changes to forms, project files, or dependencies. Project builds clean
(0 warnings, 0 errors). Verified against 47 live jump list files
(`files=47 ok=47 fail=0 entries=511 blankTargets=0`).

---

## 1. Symptom

> "Some jump lists I can read, others not (`*.automaticDestinations-ms` and
> `*.customDestinations-ms`)."

Three independent defects were responsible.

---

## 2. `*.customDestinations-ms` was never supported

### Cause

`parseJumpList.ReadJumpList` opened *every* file with
`RootStorage.OpenRead(path)` (OpenMcdf), which only understands the OLE
**Compound File Binary** format used by `*.automaticDestinations-ms`.

A `*.customDestinations-ms` file is a completely different container:

```
[ 4-byte header version = 2 ][ category count ][ unknown ]
   ├─ category (type 0/1/2, optional name, entry count)
   │     ├─ shell-object entry: [16-byte class GUID][ embedded .lnk ]
   │     ├─ shell-object entry: ...
   │     └─ footer signature 0xBABFFBAB
   └─ category ...
```

OpenMcdf throws immediately on such a file. `frmJLReader` catches the exception
into the log, so the details pane just showed nothing for every custom
destination.

### Fix

`ReadJumpList` now **sniffs the file** and dispatches:

```
ReadJumpList(path)
 ├─ IsCompoundFile(path)  → ReadAutomaticDestinations(path)   (OLE / OpenMcdf)
 └─ otherwise             → ReadCustomDestinations(path)       (new)
```

`IsCompoundFile` checks the 8‑byte OLE magic `D0 CF 11 E0 A1 B1 1A E1`.

`ReadCustomDestinations` skips the fragile category structure entirely and scans
the raw bytes for every embedded Shell Link. Each `.lnk` begins with a fixed
20‑byte signature — header size `0x0000004C` followed by `CLSID_ShellLink`:

```
4C 00 00 00 01 14 02 00 00 00 00 00 C0 00 00 00 00 00 00 46
```

For each match, the bytes from that offset to the next match (or EOF) are parsed
as one shortcut. This is robust regardless of category layout or the unreliable
embedded LNK size field.

Empty shell links (task‑list **separators** — an empty target carrying only a
`PropertyStoreDataBlock`) are skipped rather than shown as blank rows.

---

## 3. `*.automaticDestinations-ms` was silently dropping entries

### Cause

Inside the compound file, each shortcut is stored in a numbered stream. Windows
names those streams with the DestList entry ID formatted as **hexadecimal**:
`1`, `2` … `9`, `a`, `b` … `f`, `10`, `1a`, …

The gate‑keeper function used **decimal** parsing:

```vb
Private Shared Function IsNumericStreamName(name As String) As Boolean
   Dim n As Integer
   Return Integer.TryParse(name, n)     ' rejects "a", "1b", "ff", ...
End Function
```

So any stream whose name contained a hex letter was skipped. A jump list with
≤ 9 entries read perfectly; a larger one lost entries 10–15, 26–31, 42–47, …
If the surviving entries also failed to parse, the whole file looked unreadable.

### Fix

```vb
Private Shared Function TryParseStreamName(name As String, ByRef value As Long) As Boolean
   Return Long.TryParse(name, NumberStyles.HexNumber, CultureInfo.InvariantCulture, value)
End Function
```

Entries are now also returned in **DestList (MRU) order** — most‑recently‑used
first — instead of raw compound‑file enumeration order.

---

## 4. One malformed entry killed the whole file

### Cause

`ReadJumpList` called `parseShellLink.ParseLnkBytes(lnkBytes)` for each stream
with no error handling. A single stream with an unexpected header threw
`InvalidDataException`, which aborted the entire loop — every entry in that file
was lost, not just the bad one.

### Fix

Each shortcut is parsed in its own `Try/Catch`; a failed stream is skipped and
parsing continues. The same isolation is applied in the custom‑destinations
reader.

---

## 5. DestList parsing corrections (`ParseDestList`)

Minor, but it meant the "Last Access Time" from the DestList was never applied
(the reader always fell back to the shortcut's own timestamp).

| Issue | Before | After |
|-------|--------|-------|
| Stream id emitted as **decimal** — never matched the hex stream names | `streamId.ToString()` | `streamId.ToString("x")`, dictionary is `OrdinalIgnoreCase` |
| Entry id read as 8 bytes for format v1 | `entryIdSize = 8` | always 4 bytes (`ToUInt32`) at `+88` — correct for v1/v3/v4 |
| v1 (Windows 7) fixed‑size / path‑offset off by 2 | `114 / 116` | `112 / 114`, no trailing pad |
| v3 / v4 (Windows 8–11) | `128 / 130` + 4 pad | unchanged (already correct) |
| No bounds checks on the FILETIME / path‑length reads | — | added |

Offsets confirmed against the libyal jump list format documentation:
entry number at entry `+88` (4 bytes), last‑access FILETIME at `+100` (8 bytes),
path length at `+112` (v1) / `+128` (v3+).

---

## 6. Blank target paths — URLs, UWP apps, protocol shortcuts

### Cause

`parseShellLink` only read the target from `LinkInfo` (and the relative‑path
string). Shortcuts whose target lives **only in the `LinkTargetIDList` (PIDL)**
came back with an empty `TargetPath`:

- browser history entries — `https://…`
- `ms-settings:`, `ms-screenclip:`, `msteams:` protocol activations
- Microsoft Store / UWP apps — `Microsoft.WindowsStore_8wekyb3d8bbwe!App`

The PIDL was explicitly skipped:

```vb
' We don't fully parse the PIDL here; we just skip it.
offset += idListSize
```

### Fix

New `ParsePidlPath` walks the shell‑item list and extracts a best‑effort target:

| Shell item class | Handling |
|------------------|----------|
| `0x61` URI item | the URL / protocol string (UTF‑16 or ASCII, at item `+8`) — returned as the whole target |
| `0x2F` volume item | drive letter (`C:`) from the ANSI string at item `+3` |
| `0x30`–`0x3F` file / folder entry | long name from the `BEEF0004` extension block; falls back to the short (ANSI/UTF‑16) primary name at item `+14` |
| `0x1F` root / GUID folders, everything else | contribute no path text |

Segments are joined with `\` under the drive (if any).

**`BEEF0004` long‑name extraction** is deliberately version‑independent (the
block layout differs between versions 0x0003 / 0x0007 / 0x0008 / 0x0009). Rather
than hard‑coding per‑version offsets, it scans the block for null‑terminated
UTF‑16 strings and keeps the **longest plausible** one. `IsPlausibleName`
rejects control characters, the reserved path characters `< > : " / \ | ? *`,
and the private‑use / surrogate code points that a misaligned read produces.

Target‑path resolution priority is now:

```
LinkInfo local path  →  PIDL path / URL  →  relative-path string
```

---

## 7. Non‑ASCII path corruption (mojibake)

### Cause

`D:\Users\Raluca\Desktop\Rolul managementului resurselor umane �n crearea ?i
sus?inerea unei culturi organiza?ionale dinamice.docx`

Two problems:

1. `ParseLinkInfo_LocalPath` only read the **ANSI** `LocalBasePath`, ignoring the
   `LocalBasePathOffsetUnicode` / `CommonPathSuffixOffsetUnicode` fields present
   in every modern `LinkInfo` (header size `>= 0x24`).
2. The ANSI bytes were decoded with `Encoding.Default`, which on .NET 5+ is
   **UTF‑8** — Windows‑125x bytes became replacement characters.

### Fix

1. `ParseLinkInfo_LocalPath` reads the **Unicode** local base path + common path
   suffix when the extended header is present and prefers them over the ANSI
   copy. New helper `ReadNullTerminatedUnicode`.
2. The ANSI fallback (legacy `.lnk` only) now uses `Encoding.Latin1`, which maps
   every byte 1:1 to `U+0000`–`U+00FF` and never loses data.

Result:

```
D:\Users\Raluca\Desktop\Rolul managementului resurselor umane în crearea și
susținerea unei culturi organizaționale dinamice.docx
```

Also: `FileTimeToDate` now returns `Nothing` on an out‑of‑range FILETIME instead
of throwing.

---

## 8. AppID table crash — `TypeInitializationException`

### Symptom

```
AppID.vb line 746:
System.TypeInitializationException: 'The type initializer for
'Jump_List_Reader.AppID' threw an exception.'
```

Thrown the first time any `AppID` member was touched — i.e. the
`JLDB.TryGetValue(...)` call inside `GetAppByID`, which `frmJLReader.btnScan_Click`
runs for every file found. So a scan crashed before showing anything.

### Cause

The `JLDB` dictionary is built with a VB `From { … }` collection initializer,
which calls `.Add(key, value)` once per row. Two rows had the **same key**:

```vb
{"9B9CDC69C1C24E2B", "Microsoft Word"},
{"9B9CDC69C1C24E2B", "Notepad 64-bit"},
```

The second `.Add` throws `ArgumentException: An item with the same key has
already been added.` Because this happens inside the module's compiler‑generated
static constructor, the CLR re‑wraps it as `TypeInitializationException` and
re‑throws it on every subsequent access.

A second, latent bug: several keys in the table are **not upper‑case**
(e.g. `122C907C4dC5911F`, `A61657a5e5dfbdc`, `Bd6f833ece9f9890`), but the lookup
did `JLDB.TryGetValue(appID.ToUpper, ...)` against a case‑sensitive dictionary —
so those apps could never be resolved, and `appID` being `Nothing` would throw
`NullReferenceException`.

### Fix

- Merged the duplicate row into
  `{"9B9CDC69C1C24E2B", "Microsoft Word / Notepad 64-bit"}`.
- Dictionary now uses `StringComparer.OrdinalIgnoreCase`, so mixed‑case keys and
  raw caller IDs both resolve.
- `GetAppByID` drops the now‑redundant `.ToUpper` and returns `"App not found"`
  for a null/empty ID instead of throwing.

Verified: type initializer no longer throws; `9B9CDC69C1C24E2B` /
`9b9cdc69c1c24e2b` / `122C907C4DC5911F` all resolve; empty and unknown IDs
return `"App not found"`.

---

## 9. Verification

Test harness ran `parseJumpList.ReadJumpList` over every file in
`%APPDATA%\Microsoft\Windows\Recent\AutomaticDestinations` and
`...\CustomDestinations`.

| | Before | After |
|--|--------|-------|
| Files parsed without exception | partial | **47 / 47** |
| `*.customDestinations-ms` readable | 0 | **all** |
| Total entries extracted | — | **511** |
| Entries with a blank target | many | **0** |
| Non‑ASCII paths | mojibake | correct |

Files that still return 0 entries (`5a2098e080cf7ac4` and four others) genuinely
contain only an empty `DestList` stub — Windows leaves these behind after a jump
list is cleared. Nothing to read.

---

## 10. Known limitations / possible future work

- PIDL path reconstruction under a **known‑folder GUID** (Desktop, Documents,
  Downloads) yields only the file name, not the full `C:\Users\…` prefix, since
  those items start with a GUID rather than a drive. `LinkInfo` covers the common
  case; this only affects shortcuts that have *no* `LinkInfo`.
- The `BEEF0004` longest‑string heuristic could, in principle, pick a localized
  display name over the real file name if the localized name is longer. Not
  observed in practice.
- Legacy ANSI `.lnk` data outside the Western‑European range (e.g. code page
  1250 for Romanian `ș`/`ț`) still can't be decoded exactly — but modern
  shortcuts always carry the Unicode copy, which is now used.
