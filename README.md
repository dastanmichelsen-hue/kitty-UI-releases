# Kitty signed UI/app releases

This private repository stores signed Windows UI/app releases for Kitty.

- Tags: app-vX.Y.Z
- Assets: Kitty.exe and kitty-app-update.json
- DLL releases remain in dastanmichelsen-hue/kitty-dll-releases.

Publish stable releases using the Kitty publisher tools and the existing signing key. The licensed update service verifies access, and installed clients verify release signatures and hashes. Keep signing keys and service tokens outside GitHub.
