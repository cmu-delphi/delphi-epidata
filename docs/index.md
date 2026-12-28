---
title: Introduction
has_children: true
nav_order: 1
---

# The Epidata API

Delphi's Epidata API provides open access to epidemiological surveillance data
for tracking infectious diseases, mostly in the United States. It is built and
maintained by the [Delphi research group](https://delphi.cmu.edu/) at Carnegie
Mellon University.

> **The legacy API has been retired in favor of the [Epidata V5 API](api/v5.md).**
> Use V5 for current data. The legacy endpoints remain available for historical
> queries; the [Migration Guide](api/v5_migration.md) explains how to move existing code.
{: .warning }

## Where to start

* **[Epidata V5 API](api/v5.md):** current surveillance data, such as hospital
  admissions, emergency department visits, laboratory testing, and wastewater.
* **[API clients](api/client_libraries.md):** the R package
  [`epidatr`](https://cmu-delphi.github.io/epidatr/) and the Python package
  [`epidatpy`](https://cmu-delphi.github.io/epidatpy/) both support V5.
* **Legacy endpoints, for historical data:** the
  [COVIDcast endpoint (V4)](api/covidcast.md) and the
  [other endpoints (V3)](api/README.md), such as FluView and dengue.

## Access and API keys

Anyone may use the API anonymously, without providing personal data; anonymous
use is rate-limited. To remove the limits,
[register for a free API key](https://api.delphi.cmu.edu/epidata/admin/registration_form).
If you use the API regularly, please consider a key even if you stay within the
anonymous limits: it helps us understand how the data is used, which informs our
research, data partnerships, and funding.

See [API Keys](api/api_keys.md) for how to use a key (the V5 API takes it as a
`token` parameter or header; see
[Querying the API](api/v5_api_queries.md#api-key--authentication)), and our
[Privacy Statement](api/privacy_statement.md) for how we handle registration and
usage data.

## Stay informed

Delphi runs a [mailing list](https://lists.andrew.cmu.edu/mailman/listinfo/delphi-covidcast-api)
for API users, where we announce changes, data corrections, and new features. We
encourage all users to subscribe.

## Citing and licensing

If you use the API in your work, please cite it as:

> David C. Farrow, Logan C. Brooks, Aaron Rumack, Ryan J. Tibshirani, and
> Roni Rosenfeld (2015). _Delphi Epidata API_.
> <https://github.com/cmu-delphi/delphi-epidata>

Each data source keeps its original license, which is given on that source's
documentation page. Data produced by Delphi is licensed
[CC BY](https://creativecommons.org/licenses/by/4.0/) unless noted otherwise. See
[Data Licensing](api/README.md#data-licensing) and
[COVIDcast licensing](api/covidcast_licensing.md) for details.

## Contributing

This documentation and the legacy API server are
[open source](https://github.com/cmu-delphi/delphi-epidata). To report a problem
or suggest an improvement,
[open an issue](https://github.com/cmu-delphi/delphi-epidata/issues/new).
Developers who want to modify or extend the legacy API should see the
[development guide](epidata_development.md).
