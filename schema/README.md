<!--
Copyright 2026 The Bitol Contributors
SPDX-License-Identifier: Apache-2.0
-->

# ODPS JSON Schema

You will find all the versions of the Open Data Product Standard (ODPS) JSON Schema files here. Each version will be 
stored here for reference and to allow [SchemaStore](https://github.com/SchemaStore/schemastore) to keep track of each
version.

If you want your files to be automatically detected as ODPS files, use the file extension `.odps.yaml`. For example,
`my-big-data.odps.yaml`.

## SchemaStore

SchemaStore is a widely adopted repository of JSON schema files for integration with tools such as Intellij and VS Code.
ODPS was onboarded to SchemaStore as part of [this pull request](https://github.com/SchemaStore/schemastore/pull/3868).

## Versioning

When a new version of ODPS JSON Schema is available, a pull request to SchemaStore should be created to update the 
following section:

```json
    {
      "name": "Open Data Product Standard (ODPS)",
      ...,
      "versions": {
        "<new_version>": "https://github.com/bitol-io/open-data-product-standard/blob/main/schema/odps-json-schema-<new_version>.json",
        ...
        "v0.9.0": "https://github.com/bitol-io/open-data-product-standard/blob/main/schema/odps-json-schema-v0.9.0.json"
      }
    },
```

And the `odcs-json-schema-latest.json` should be updated with the latest version changes.

## Next release: `-dev` file

ODPS releases twice a year, in March and September, with minor versions only. The schema of the **next planned release** lives in `odps-json-schema-vX.Y.Z-dev.json` while it is being built.

- It starts as a copy of the current production schema. Approved RFCs are merged into `dev` as they are validated, and their schema changes land in this file. Until then, it equals the current release.
- `odps-json-schema-latest.json` is kept byte-identical to it.
- It may change at any time. Do not pin it in production.
- At release, the file is renamed to `odps-json-schema-vX.Y.Z.json`, dropping the `-dev` suffix.
- If a release has no approved change, the version number does not change and no `-dev` file exists.
- The schema of a published version may still receive silent fixes (bug fixes, regex and typo corrections, clarified defaults), so the versioned file is not byte-stable.

Currently: `odps-json-schema-v1.2.0-dev.json` (target: March 2027).
