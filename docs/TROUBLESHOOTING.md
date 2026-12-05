# Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Something does not work and you are not sure what | Run *Settings → Self-test*, or `vether selftest`. Each step says what failed and why; attach `selftest-*.md` to a report. |
| "Research core not connected" | The desktop app failed to start the core. See `%LOCALAPPDATA%\io.vastether.desktop\logs\desktop.log`. In the browser development mode, start `vether serve` and open the URL with `?bridge=…&token=…`. |
| A binary imports but shows no functions | It is not x86-64 PE/ELF, or it is packed. Check *Problems* and the PE/Sections panels (high entropy). The Entropy reference plugin flags packed regions. |
| Analysis stops at its deadline | Raise *Settings → Analysis timeout*. |
| Pseudocode is missing names for API calls | Relink the input if it is not embedded; add PDB folders in Settings → Runtime. |
| Symbolic exploration reports `unknown` for every query | No SMT solver: install the bundled Z3 component or configure a solver path. |
| Dynamic analysis providers are unavailable | Docker/Podman not running, WSL2 or Hyper-V not enabled, or the agent path not set. The Launcher shows each provider's status and the reason. |
| Experiments say "resource metrics not measured" | They ran in-process: install the *command-line tool and experiment worker* component or set `VE_WORKER_BIN`. |
| A remote worker is "unavailable" | Wrong URL or token, server busy (HTTP 503 is retried), or blocked by policy (`require_https`, `allowed_hosts`). Use *Remotes → Test*. |
| Plugin install says "confirm to install it anyway" | The package is unsigned or signed by a key you do not trust. Trust the publisher's key, or confirm for this install. Policy may forbid it. |
| Plugin is "incompatible" | It targets another plugin API version or needs a newer VAST ETHER. The message names the requirement. |
| Plugin was "disabled automatically" | It crashed, timed out or replied invalidly three times in a row. See *last error*; re-enable after an update. |
| Plugin memory limit not applied | `vether` was not found next to the application, so plugins run without the launcher. Reinstall the CLI component or set `VE_WORKER_BIN`. |
| Bundle import: "wrong passphrase, or the file was modified" | Exactly that: the authentication tag did not match. |
| Project "newer than supported" | Written by a newer VAST ETHER; update. *Inspect a project file* shows the schema. |
| Project fails verification | The file was modified or damaged: restore the latest backup (*Bundles & Reports → Backups*). |
| Detached window does not reopen after restart | It was returned to the main window, or the browser blocked pop-ups (development mode). Presets reopen windows on demand. |
| Window opens on a monitor that is gone | Move it with the keyboard (Win+Shift+←/→), or apply another preset. |
| "Policy file is invalid; restrictive defaults apply" | Fix the JSON at the path shown in *Data & Privacy* (unknown fields are errors). |
| Crash reports toggle is disabled | `crash_reports: "off"` in policy. |
