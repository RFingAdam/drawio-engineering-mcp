# Known issues

## `export_drawio` produces no rendered image without puppeteer

- SVG export embeds the diagram XML and shows a placeholder; it does not render shapes.
- PNG export needs `puppeteer-core` and a Chromium browser. When either is missing, the call fails and asks for both to be installed.

## MCP bypass log

Log MCP tool failures and any temporary bash bypasses here so they get fixed in this server instead of remaining one-off workarounds.

Rules for new entries:

- Include the date (America/Chicago), the job attempted, the MCP tool or call that failed (or why the MCP was not used), and a follow-up PR or issue if one exists.
- Temporary bypasses must also be stated in the agent report.
- Record the command family only (for example `ssh`, `pyvisa`, `blender --background`). Do not include secrets, hostnames, LAN IPs, credentials, or private file paths.

### Entries

- **2026-12-08 (America/Chicago):** Exporting a document figure as an image. `export_drawio` SVG output is a placeholder that embeds the XML; PNG export fails without `puppeteer-core` and a Chromium browser, so the tool cannot produce a rendered image. Temporary bypass: circuit drawn with Python schemdraw and saved as PNG (command family: `uv run --with schemdraw python`). Follow-up: PR #7. Fix options: render SVG locally from the stencil definitions, or list `puppeteer-core` as an optional dependency with a setup step that finds an installed Chromium-based browser.
