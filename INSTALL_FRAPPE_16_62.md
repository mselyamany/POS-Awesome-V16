# POS Awesome 16 — installation / replacement

Internal app name and directory: posawesome. Frappe and ERPNext must both be v16. This archive preserves application functions and UI. It does not resolve an existing directory collision automatically in bench get-app.

For an existing installation, use a maintenance window, verify Supervisor/Redis health, back up all affected sites and stop web/workers before replacing code. Extract the ZIP outside the bench. Move the existing apps/posawesome directory to a dated backup outside apps, then move the extracted posawesome directory into apps/posawesome. Never merge the directories. Do not uninstall the app. If using Git, preserve the old repository and use the already cloned apps/POS-Awesome-V16 directory instead of the ZIP if it contains the desired revision.

From the bench root:

    uv pip install --python ./env/bin/python -e ./apps/posawesome
    ./env/bin/python -c 'import posawesome; print(posawesome.__version__, posawesome.__file__)'
    grep -x posawesome sites/apps.txt
    bench build --app posawesome

Stop on errors. For a fresh installation use bench get-app with a Git repository on a bench without a conflicting apps/posawesome directory, then bench --site SITE install-app posawesome. For existing sites, do not install again. Test on staging before migration. With Redis running, migrate each affected site, clear cache and restart production services. Do not run bench start alongside Supervisor.

Static validation is not a guarantee of runtime compatibility. Test sales, payment, returns, stock, printing and offline sync on Frappe 16.62.0 and matching ERPNext v16 before production.
