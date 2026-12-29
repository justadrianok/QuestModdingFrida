# Quest Modding — rebrand notes

This source snapshot has been rebranded to **Quest Modding**.

- Android application ID: `dev.questmodding.frida`
- Android launcher label: `Quest Modding`
- Project source directory: `src/dev/questmodding/frida/`
- App icon and README banner replaced with Quest Modding artwork.
- `update_repo.txt` is a placeholder; set it to your own public GitHub repository before using the updater/release script.

## Build limitation found in the supplied archive

This archive is not a complete build checkout. `build.sh` references `UniversalMenu.ts`, `builtin/gen.py`, `builtin/`, `store/`, `patterns/`, `imgui_plugins/`, and `dl/frida-inject`, which are not included in the uploaded ZIP. Therefore this archive is source-only and an APK cannot be built from this ZIP alone. Those missing project components must be supplied before a real build can be verified.
