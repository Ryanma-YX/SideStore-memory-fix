# Personal SideStore memory capability build

Base: LiveContainer/SideStore, LiveContainerSupport nightly source at 6c257acf15ef95a47759aaf4ff73819d5305d03a (2026-12-06). Latest upstream login, pairing and 2FA changes are retained.

Dependencies/SideSign points to Ryanma-YX/SideSign-memory-fix with upstream SideStore/SideSign#4 merged. That fork retains upstream authentication fixes.

All upstream workflows are archived in .github/upstream-workflows-disabled. Actions are disabled here. Builds run only from the manually dispatched workflow in Ryanma-YX/LiveContainer-memory-fix.

CI needs no Apple ID, password, certificate or provisioning profile. The output is for local sideloading and still requires on-device validation of Increased Memory Limit after installation AND refresh.