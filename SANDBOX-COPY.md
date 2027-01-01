# Sandbox copy

This is a copy of the public repository at commit 720e220, prepared for an offline cloud machine. Differences:

- The live game server address is replaced by `server.example`, so this copy does not contact the real server by address.
- `assets/pack.json` names `play.holylois.com` and is signed with a throwaway key made for this copy. Official releases and
  updates use a different key, so this copy rejects them on purpose.
- Two radio streams use the station's own host name instead of its IP address.
- Tests check the same rules, with home-network example addresses or addresses written as byte values. One test message is reworded.
- The Holy Lois logo, icons, screenshots and title background, and a launcher banner, are removed or replaced by placeholders.
  `BRAND.md` only covered that artwork, so it is not included. Third-party work is credited in `THIRD-PARTY.md`.
