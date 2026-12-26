# OpenMetadata integration for the Open Data Products SDK

Use the open-source adapter to discover and compare OpenMetadata data products,
export catalog metadata, review product changes and work with ODCS contracts.
The integration includes four agent skills and uses the SDK’s
`open-data-products` command. It is licensed under Apache 2.0.

## Install from source

Use Python 3.12 or later. From the root of this checkout, install the
matching SDK revision and the local integration in the same environment.

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install "open-data-products @ git+https://github.com/Open-Data-Product-Initiative/odp-agent-sdk.git@f9b921adb5fe1c4293b01dd2503ce3a05c1a4a33" .
open-data-products openmetadata --help
```

The [integration guide](docs/openmetadata.md) covers connection configuration,
product discovery, reviewed changes and contracts.

## Agent skills

| Skill | Workflow |
| --- | --- |
| [odp-openmetadata](skills/odp-openmetadata/SKILL.md) | Set up the integration and check the local environment. |
| [odp-openmetadata-discover](skills/odp-openmetadata-discover/SKILL.md) | Find and compare catalog products. |
| [odp-openmetadata-write](skills/odp-openmetadata-write/SKILL.md) | Review product creation, updates and deletion. |
| [odp-openmetadata-contract](skills/odp-openmetadata-contract/SKILL.md) | Review contract imports and retrieve contract sources. |

## Development

After installing from source, run the offline tests with
`python -m pip install pytest` and `python -m pytest -q`.

The initial source was extracted from the Initiative’s
[SDK package](https://github.com/Open-Data-Product-Initiative/odp-agent-sdk/blob/f9b921adb5fe1c4293b01dd2503ce3a05c1a4a33/packages/openmetadata).
