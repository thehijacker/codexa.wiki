# Updating

Codexa uses Docker image versioning. To update to the latest release:

```bash
docker compose pull
docker compose up -d
```

The database schema is migrated automatically on startup. No manual intervention is needed between versions.

## Tips

- Always back up your `data/` directory before updating.
- Check the [Releases page](https://github.com/thehijacker/codexa/releases) for changelogs and breaking changes before upgrading.