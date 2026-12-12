# Compact Sidebar by Site

Switches Zen's compact mode (hidden sidebar) on or off depending on the site in the current tab.

- On a listed site (default: `admin.shopify.com`) the sidebar goes into compact mode.
- On any other website the sidebar comes back.
- Internal pages (`about:`, new tab, etc.) are ignored and keep the current state.
- A manual toggle sticks until you move to a different kind of site (listed vs. not listed).

## Settings (Sine mod settings)

- **Sites/pages**: comma-separated entries. Use a hostname for a whole site (`github.com`, subdomains match) or `host/path` for part of a site. `*` matches one path segment, e.g. `admin.shopify.com/store/*/apps/cowlendar`.
- **Invert**: compact everywhere except the listed sites.

## Requirements

Sine with JavaScript enabled for the mod (or fx-autoconfig with the script in `chrome/JS/`).
