# LederProtections 1.5.1 — Directory permissions and storage reliability

- With unauthorized completions hidden, players only see LP's standalone directory commands when they can use them. The server refreshes their command list when directory access changes.

- Open the public protection directory with `/pwarps`, `/lpwarps`, or `/p warps`. Update shortcuts using `/warps` or `/protectionwarps`. Other plugins can now register `/warps` without a conflict with LederProtections.
- Directory commands, menus and public visits now check the same permissions, including after teleport warmup. Addons cannot claim the built-in warps, inspect or home subcommands.
- Failed protection loads block writes and keep the previous state on a live sync. If startup recovery fails, LP disables itself and logs the recovery needed. Restore a valid file before allowing players back.
- Failed public-directory loads preserve profiles, favorites and the backup. Shutdown only flushes pending visits. Favorite changes now report failed saves correctly.
- Location checks use the chunk index on ordinary terrain and an exact-position index for protection stones. Large imported regions use bounded indexing.
- Editing one protection reuses the serialized YAML of unchanged protections. Safe saves still verify the temporary snapshot and replace the file before acknowledging the edit.
- If removing a protection stone fails during persistence, LP cancels the break and attempts to restore the original WorldGuard regions. Read-only storage also stops creation and upgrades before charging a player or changing a region.
- The global protection count placeholder and menu context lookup no longer copy the entire repository.


Verified on Paper 1.21.8, Spigot 26.2 and Paper 26.3 during development. The final 1.5.1 build passed 71 automated tests and an upgrade check on Spigot 26.2.
