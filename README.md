# Whirlpool Appliances (croll83)

Custom version of the Home Assistant `whirlpool` integration.

- Based on the official integration of Home Assistant 2026.10.4.
- Bundles the `whirlpool-sixth-sense` library (`wp/`) with HTTP API support for
  built-in microwaves such as the W9 MWO (`ddm_cooking_bi_mwo_*`), merged
  upstream in abmantis/whirlpool-sixth-sense#227 (commit e6638ad, not yet in a
  release). `wp/httpapi/microwave.py` is identical to upstream e6638ad.
- Local change in `wp/appliancesmanager.py`: the AWS IoT backend is used only
  with US accounts. The library knows only its US endpoints, which reject EU
  accounts with a 401 at every startup. Keep it when updating `wp/`.
- Adds microwave entities: state, door, light, time remaining, power,
  temperature, total cycles and a stop button.

Install by copying this folder to `config/custom_components/whirlpool` and
restarting Home Assistant. Once the library upstream ships HTTP microwaves and
Home Assistant exposes microwave entities, remove this custom component.
