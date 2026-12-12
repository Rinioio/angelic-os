# Angelic Core System OS: updates

The `updates/` folder holds the newest signed update for Angelic Core System OS:

- `angelic_latest.txt`: the newest build number and version
- `angelic_update.bin`: the signed update itself

The OS checks `https://raw.githubusercontent.com/Rinioio/angelic-os/main/updates/` (Network window in the OS) and installs a
newer signed build. Files not signed by the author are refused.
