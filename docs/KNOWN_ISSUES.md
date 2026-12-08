# Known issues

## `export_drawio` produces no rendered image without puppeteer

- SVG export embeds the diagram XML and shows a placeholder; it does not render shapes.
- PNG export needs `puppeteer-core` and a Chromium browser. When either is missing, the call fails and asks for both to be installed.

On a machine without them, the tool can't produce an image for a document. Temporary bypass used: the circuit was drawn with the Python `schemdraw` library and saved as PNG (command family: `uv run --with schemdraw python`).

Fix options: render SVG locally from the stencil definitions, or list `puppeteer-core` as an optional dependency with a setup step that finds an installed Chromium-based browser.
