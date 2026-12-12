---
title: Epidata API Intro
has_children: true
nav_order: 1
---

# The Epidata API

> **The legacy V3 and V4 APIs are being phased out.** We recommend using the [Delphi V5 API](api/v5.md) for active and new projects. See the [Migration to V5 Guide](api/v5_migration.md) for guidance on migrating existing queries.
{: .warning }

Delphi's Epidata API provides real-time access to epidemiological surveillance data
for tracking infectious diseases across the United States.
It is built and maintained by the Carnegie Mellon University [Delphi research
group](https://delphi.cmu.edu/). The Epidata API includes:

* The [Delphi V5 API](api/v5.md), serving real-time, high-resolution signals for public health surveillance.
* The legacy [COVIDcast V4 Main endpoint](api/covidcast.md) and [V3 Other Endpoints](api/README.md) (such as FluView and Dengue).

## API Versions (V3, V4, and V5)

The Epidata API spans three versions with different endpoint structures and response schemas:

| Version | Structure | Schema |
| :--- | :--- | :--- |
| V3 | [Source-specific endpoints](api/README.md), such as `fluview` and `flusurv` | Each endpoint uses its own URL path, parameters, and response columns |
| V4 | Single [`covidcast` endpoint](api/covidcast.md) (`/epidata/covidcast/`) | Unified `epidata` schema with `source`, `signal`, `time_value`, `value`, `stderr`, and `sample_size` |
| V5 | Operation-based [`/epidata/v5/`](api/v5.md) endpoints (`/snapshot/`, `/archive/`, `/aux_data/`, `/metadata/`) | Streamlined schema with `reference_time`, `report_time`, and `ci_lower`/`ci_upper` where provided |

A [full-featured R client](api/client_libraries.md) is available for quick access to all data. While we continue developing a full-featured Python client, the [legacy Python client](api/client_libraries.md#python) remains available. The COVIDcast V4 Main endpoint can also be accessed with a [dedicated COVIDcast client](api/covidcast_clients.md).

Anyone may access the Epidata API anonymously without providing any personal
data. Anonymous API access is currently rate-limited and restricted to public
datasets with a maximum of two of the requested parameters having multiple
selections (signals, dates, versions, regions, etc).

To request access with no rate limit and unlimited multiple
selections, you can [request a registered API key](https://api.delphi.cmu.edu/epidata/admin/registration_form).
For policy and usage details, consult the [Epidata API keys documentation](api/api_keys.md).

If you regularly or frequently use our system, please consider using an API key
even if your usage falls within the anonymous usage limits. API key usage helps
us understand who and how others are using our Delphi Epidata API, which may in
turn inform our future research, data partnerships, and funding.

For more information about how we use the data you provide us through your
registration and API request activity, see our
[Privacy Statement](api/privacy_statement.md). At any time, you may submit a
[Deletion Request](https://api.delphi.cmu.edu/epidata/admin/removal_request) to
have us deactivate your key and destroy all information associating that key
with your identity.

The Delphi group is extremely grateful to Pedrito Maynard-Zhang for all his
help with the Epidata API [documentation](api/README.md).

Developers interested in modifying or extending this project are directed to
the [Epidata API Development Guide](epidata_development.md).
