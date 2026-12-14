# POS Awesome for ERPNext / Frappe v16

This package is prepared for Frappe 16.x and ERPNext 16.x.

## Install

```bash
cd ~/frappe-bench
bench get-app /path/to/POS-Awesome-V16
bench --site your-site install-app posawesome
bench build --app posawesome
bench --site your-site migrate
bench clear-cache
bench restart
```

For an existing POS Awesome installation, take a full backup before replacing the app and run `bench --site your-site migrate`.

## Compatibility changes in this build

- Frappe and ERPNext dependency range changed to `>=16,<17`.
- Package version moved to `16.0.0`.
- ERPNext mapper resolution now checks the v16/develop mapper location first and falls back to the legacy DocType location.
- Existing v16-specific fixes already present in the uploaded source are retained, including v16 grid guards, query-builder stock aggregation, bank-account compatibility, Docker v16 configuration, and sidebar compatibility fixes.

## Validation note

Static Python compilation can be performed outside a bench, but final functional validation must be done on an actual Frappe/ERPNext 16 site because DocType schema, migrations, hooks, assets, and ERPNext runtime APIs are only available there.
