# Waystone releases

Built installers for the Waystone launcher, and the list of builds Waystone checks for updates. The launcher's source is private. Nothing here is edited by hand.

- **channels.json** lists the newest build of each branch: `main`, `nightly`, and personal `<name>-changes` branches. Each entry is signed. Waystone checks the signature with the key it ships with before it offers or installs anything.
- **Tags named `build-<number>`** hold each build's `Waystone-Setup.exe` (Windows) and `Waystone-Setup-Linux.run` (Linux). A branch keeps its newest two builds.
- **Branches named `latest/<branch>`** point at the newest build of that branch, so the newest Main installers are always at:
  - https://raw.githubusercontent.com/daojohnny39/waystone-releases/refs/heads/latest/main/Waystone-Setup.exe
  - https://raw.githubusercontent.com/daojohnny39/waystone-releases/refs/heads/latest/main/Waystone-Setup-Linux.run

The client repository's build workflow writes everything here with a deploy key.
