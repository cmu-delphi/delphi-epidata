---
title: Data Sources and Signals
parent: Other Endpoints (V3)
nav_order: 2
has_children: true

---

# Delphi's Epidata Data Sources and Signals

Delphi's V3 Epidata endpoints include the following API sources. In the Epidata API, a source (or endpoint) is Delphi's dataset identifier, which is distinct from the original data provider that supplies the underlying data. To find the corresponding V5 source for any migrated endpoint, see the [V5 Sources](v5_signals.md#v5-sources) table.
Most of these sources are updated weekly.
Unlike the [COVIDcast V4 endpoint](covidcast.md), the format of different Epidata endpoints varies.
The API for retrieving data from these sources is described in the
[API clients documentation](client_libraries.md).

To obtain many of these signals and update them daily, Delphi has written
extensive software to obtain data from various sources, aggregate the data,
calculate statistical estimates, and format the data to be shared through the Delphi Epidata API.
This code is
[open source and available on GitHub](https://github.com/cmu-delphi/delphi-epidata),
and contributions are welcome.

