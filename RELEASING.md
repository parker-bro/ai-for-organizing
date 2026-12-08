# Releasing

Cut a release only for a change in behavior, and batch changes into one release.

1. In each kit that changed: bump the version in its footer and add a line to its `CHANGELOG.md`.
2. In [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json): bump that kit's
   `version` to match. **Plugin users only get an update when this number changes.**
3. Merge to `main`, then publish a GitHub release. The `Release zips` workflow attaches one zip
   per kit, so the "latest" download links in each kit keep working.
4. Run `claude plugin validate .` before merging if you touched the marketplace file.
