# Category recommendations

[`import.v1.json`](import.v1.json) is the public, version-controlled category
recommendation import. It contains ordered plugin names and display counts only;
no credentials, tenant settings or private plugins. It is maintained independently
of generated catalog metadata and never overwritten by the feed generator.

The initial file preserves the 14 category groups from the existing import and
dev publication v2. It removes three names absent from the updated feed:
`databricks-genie-one`, `framer`, and `airwallex-dev`. There is no automatic
replacement: `databricks-genie` remains held. The file contains 69 names.
Display counts stay at six; the storefront fills remaining slots with admitted
plugins in that category. No production recommendation state was read or changed.

Connector/plugin presentation deduplication is owned by the application mechanism,
not a catalog exclusion or a separate recommendation blacklist. Existing
recommendations such as Asana, GitHub, HubSpot and Wavus remain in this import.

## Every catalog update

1. Save the old feed and this import before regeneration.
2. Run Remy's `scripts/catalog_feed_report.py` against the old/new feed. It
   automatically reads this file beside the new feed. Supply
   `--previous-recommendations <saved-import>` to report import changes too.
3. Treat exit 1 as a required model review: recommended entries changed source,
   pin, components, sign-in, surface, category or availability. Review their
   suitability; update this file when necessary, preserving deliberate order.
   Explain an unchanged recommendation after a version bump rather than replacing
   it merely to make the report quiet. Exit 2 means missing/malformed import:
   fix the file, never skip the check. Exit 0 means no affected recommendation.
4. Include recommendation edits in the same plugins PR as the feed. Validate
   names/categories against the new feed; do not substitute an excluded successor.
5. When handing the update off, explicitly remind the user to update
   recommendations when publishing the catalog. New catalog membership alone
   does not alter the published recommendation document.

## Publish separately

After the catalog is synced and the environment's entries are available, open
**Plugins → Recommendations → Import JSON** and select this file. Run
**Validate & preview → Apply to local draft → Save draft → Publish recommendations**.
The administrator validates live status/category facts; a source feed cannot prove
that an entry is currently published or assigned in dev or production.

Import replaces category groups but deliberately preserves the separate featured
rail. Neither importing a local draft nor merging this repository publishes
recommendations. Compare the current environment's published history with Git
before replacing administrator changes; never overwrite drift silently.
