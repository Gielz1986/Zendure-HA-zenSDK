# Observed Zendure MQTT schema

This maps the SolarFlow 1600 AC+ MQTT topics from [mqtt_dump.txt](mqtt_dump.txt) and the follow-up captures to the JSON returned by [`GET /properties/report`](zendure-solarflow-1600-ac.http). It covers all 37 observed state topics on one head unit and one pack. It is not a complete Zendure specification or a ready-to-use Home Assistant configuration. See [REST fields without an MQTT state topic](#rest-fields-without-an-mqtt-state-topic) for the gaps that affect replacing polling.

## Capture summary

- 2,774 messages, 37 distinct topics, one apparent head unit and one apparent battery pack.
- 28 sensor topics, 5 number topics, 2 select topics and 2 switch topics. Each appeared 75 times except the pack's `maxVol`, which appeared 74 times.
- The capture starts and ends partway through the repeated sequence; the lower count alone is not evidence of a missing update.
- The pack and head both reported `charging`; head and pack SOC increased from 74 to 77. This is one operating scenario, not evidence of behavior while discharging, idle or offline.
- The file records `topic,payload` per line. It has no timestamps, QoS, retain flags or connection events, so it cannot establish update intervals, message freshness, retention or availability behavior. Its numeric payloads are text, not JSON numbers.
- Topic names and payloads are case-sensitive. Identifiers are deliberately replaced with placeholders below; the original dump contains device identifiers and should be reviewed before sharing.

## Topic and payload format

```text
Zendure/sensor/<HEAD_ID>/<property>,<payload>
Zendure/number/<HEAD_ID>/<property>,<payload>
Zendure/select/<HEAD_ID>/<property>,<payload>
Zendure/switch/<HEAD_ID>/<property>,<payload>
Zendure/sensor/<PACK_ID>/<PACK_ID>_<property>,<payload>
```

`<HEAD_ID>` and `<PACK_ID>` each represent one identifier observed in the dump. The repeated pack identifier is part of the observed final topic segment. These patterns are observations for this installation, not guarantees for other models or multiple packs. The segments `number`, `select` and `switch` are topic categories; the captured messages do not establish command topics or permission to write.

## MQTT-to-REST mapping

Append each suffix to the MQTT prefix shown above its table. REST paths refer to the raw JSON report, not Home Assistant's converted sensor values. MQTT numeric payloads are text. The tables distinguish observations on this device from REST units and codes defined in [Zendure's OpenAPI specification](https://github.com/Zendure/zenSDK/blob/main/docs/openapi.yaml). A documented REST code does not confirm the MQTT label for an unobserved state.

### Head sensor topics

Prefix: `Zendure/sensor/<HEAD_ID>/`

| MQTT suffix | REST JSON path | Observed mapping |
|---|---|---|
| `heatState` | `properties.heatState` | `not_heating` ↔ `0`; Zendure documents REST `1` as heating, but its MQTT label was not observed. |
| `packInputPower` | `properties.packInputPower` | Same watts at 100 W discharge and at 0 W. |
| `outputPackPower` | `properties.outputPackPower` | Consistent with watts; `682` MQTT was near `684` REST while charging. |
| `outputHomePower` | `properties.outputHomePower` | Same watts at 100 W discharge and at 0 W. |
| `remainOutTime` | `properties.remainOutTime` | Zendure documents remaining discharge time in minutes. MQTT and REST matched at `1043` during discharge and `59940` in standby. The meaning of the standby value is unverified. |
| `packState` | `properties.packState` | `standby` ↔ `0`, `charging` ↔ `1`, `discharging` ↔ `2`. |
| `packNum` | `properties.packNum` | `1` matched; multiple packs untested. |
| `electricLevel` | `properties.electricLevel` | Same head-unit SOC in percent; `81` matched in the charging snapshot. |
| `gridInputPower` | `properties.gridInputPower` | Same watts; `684` matched while charging, `0` during discharge. |
| `solarInputPower` | `properties.solarInputPower` | REST documents total PV input in watts. Both `0`; direct PV production untested. |
| `solarPower1` | `properties.solarPower1` | REST documents channel 1 power in watts. Both `0`; nonzero input untested. |
| `solarPower2` | `properties.solarPower2` | REST documents channel 2 power in watts. Both `0`; nonzero input untested. |
| `solarPower3` | `properties.solarPower3` | REST documents channel 3 power in watts. Both `0`; nonzero input untested. |
| `solarPower4` | `properties.solarPower4` | REST documents channel 4 power in watts. Both `0`; nonzero input untested. |
| `pass` | `properties.pass` | `no` ↔ `0`; other states untested. |
| `reverseState` | `properties.reverseState` | `no` ↔ `0`; not a verified substitute for `properties.gridReverse`. |
| `socStatus` | `properties.socStatus` | `idle` ↔ `0`, `calibrating` ↔ `1`; not the operating mode or `properties.socLimit`. |
| `hyperTmp` | `properties.hyperTmp` | MQTT = REST ÷ 10 in the charging snapshot (`294.1` ↔ `2941`). |
| `gridOffPower` | `properties.gridOffPower` | REST documents off-grid output in watts. Both `0`; nonzero values and sign untested. |

### Head setting-state topics

Topic: `Zendure/<category>/<HEAD_ID>/<suffix>`

| MQTT category | MQTT suffix | REST JSON path | Observed mapping |
|---|---|---|---|
| `switch` | `lampSwitch` | `properties.lampSwitch` | `ON` ↔ `1`; Zendure documents REST `0` as off, but its MQTT label was not observed. |
| `switch` | `smartMode` | `properties.smartMode` | `OFF` ↔ `0`, which Zendure documents as writing to flash. REST `1` avoids flash writes; its MQTT label was not observed. |
| `select` | `acMode` | `properties.acMode` | `Input mode` ↔ `1`, `Output mode` ↔ `2`. |
| `select` | `gridOffMode` | `properties.gridOffMode` | `OFF` ↔ `2`. Zendure documents REST `0` as Standard Mode and `1` as Economic Mode; their MQTT labels were not observed. |
| `number` | `socSet` | `properties.socSet` | MQTT already reports percent (`70` ↔ `700`); no setting change tested. |
| `number` | `minSoc` | `properties.minSoc` | MQTT already reports percent; `10` → `15` → `10` matched `100` → `150` → `100` after REST changes. |
| `number` | `inverseMaxPower` | `properties.inverseMaxPower` | Same watts at the observed setting of `700`; no setting change tested. |
| `number` | `outputLimit` | `properties.outputLimit` | Same watts; `100` and `0` matched after REST changes. |
| `number` | `inputLimit` | `properties.inputLimit` | Same watts at `1600`; did not follow changes to `properties.chargeMaxLimit`. |

### Battery pack sensor topics

Prefix: `Zendure/sensor/<PACK_ID>/<PACK_ID>_`

`packData[]` means the matching pack entry, not a fixed array index. The test matched `<PACK_ID>` to that entry's `sn` on a one-pack installation.

| MQTT suffix | REST JSON path | Observed mapping |
|---|---|---|
| `socLevel` | `packData[].socLevel` | Same pack SOC in percent; `81` matched in the charging snapshot. |
| `state` | `packData[].state` | `standby` ↔ `0`, `charging` ↔ `1`, `discharging` ↔ `2`. |
| `power` | `packData[].power` | Consistent with watts. Both reported `116` during discharge and `0` in standby. Both were positive while charging too; do not use this reading alone to determine direction. |
| `maxTemp` | `packData[].maxTemp` | MQTT = REST ÷ 10 in the charging snapshot (`293.1` ↔ `2931`). |
| `totalVol` | `packData[].totalVol` | MQTT volts = REST ÷ 100 in the charging snapshot (`51.70` ↔ `5170`); not the head-unit `properties.BatVolt`. |
| `batcur` | `packData[].batcur` | Zendure documents REST as signed 16-bit tenths of an amp. REST `65513` decodes to `-2.3 A`, matching MQTT during discharge; REST `0` matched MQTT `0.0` in standby. MQTT was positive while charging. |
| `maxVol` | `packData[].maxVol` | MQTT volts = REST ÷ 100 in the charging snapshot (`3.47` ↔ `347`). |
| `minVol` | `packData[].minVol` | MQTT volts = REST ÷ 100 in the charging snapshot (`3.43` ↔ `343`). |
| `softVersion` | `packData[].softVersion` | `1.1.2` ↔ `4354`; general version conversion unverified. |

## REST-to-MQTT cautions

See the [package templates](../Global%20(EN)%20Integration/packages/zendure_gielz1986_global.yaml) for the current Home Assistant calculations.

- **Temperature:** The REST templates calculate `(raw - 2731) / 10`. On the observed MQTT scale the equivalent is subtracting `273.1`, not applying the full REST formula.
- **SOC settings:** Do not divide MQTT `minSoc` and `socSet` by 10 again. The mapping above is for report values, not the format of a REST or MQTT write.
- **Cell balance:** The REST template applies thresholds of 2, 5 and 8 to the raw difference. With the observed voltage scale those correspond to 0.02, 0.05 and 0.08 V; do not compare MQTT volts directly to thresholds expressed in raw counts.
- **Power:** MQTT topics update separately. They do not form one atomic REST-style snapshot, and matching power readings in one mode do not establish a general power-flow equation.

## REST fields without an MQTT state topic

| REST JSON path | What the captures show |
|---|---|
| `properties.socLimit` | Live SOC-limit status. MQTT `socStatus` is a different field; in standby it was `idle` while REST `socLimit` was `1`. |
| `properties.pvStatus` | Used in the existing power calculation. No matching topic was seen; direct PV production was not tested. |
| `properties.chargeMaxLimit` | Inverter maximum charge power. MQTT `inputLimit` stayed at `1600` while REST confirmed `chargeMaxLimit` at `1500` for at least 60 seconds. |
| `properties.gridReverse` | PV export setting. No matching state topic was seen; `reverseState` is a separate REST field and is not a verified substitute. |
| `properties.BatVolt` | Head-unit battery voltage. The observed pack `totalVol` maps to the pack's own REST voltage, not this field. |
| `properties.rssi`, `properties.is_error` | No matching Wi-Fi signal or error state topic was seen. |
| `product`, `packData[].packType` | Device model and pack type were not published as state topics in the captures. |
| `sn`, `packData[].sn` | No standalone serial state topic, but the MQTT head and pack IDs matched their respective REST serials on this installation. Multiple-pack ordering was not tested. |

These omissions describe the tested subscription, not proof that the data is unavailable elsewhere. The original dump did not include discovery metadata or availability messages. An availability topic does not supply a setting value.

## Live MQTT and REST comparison: charging

A continuous subscription captured 8,324 messages on 37 topics. None was delivered as retained. One `GET /properties/report` succeeded while the listener was active. The head and pack reported charging throughout; idle, discharge, direct PV production and setting changes were not observed. These results describe one SolarFlow 1600 AC+ and one pack, not a general mapping for all models or states.

| Properties | MQTT | REST | What this sample shows |
|---|---|---|---|
| Head `electricLevel`, pack `socLevel` | `81`, `81` | `81`, `81` | Both match their own REST property without scaling. |
| `socSet`, `minSoc` | `70`, `10` | `700`, `100` | MQTT already reports percent; the REST package divides by 10. |
| Head `hyperTmp`, pack `maxTemp` | `294.1`, `293.1` | `2941`, `2931` | MQTT values are REST raw values divided by 10 in this snapshot. The existing Celsius calculation corresponds to subtracting `273.1` from these MQTT values. |
| Pack `totalVol`, `maxVol`, `minVol` | `51.70`, `3.47`, `3.43` | `5170`, `347`, `343` | MQTT values match REST pack values divided by 100. Head `BatVolt` is a different field (`5187` in the same report). |
| Pack `batcur`, `power` | `12.3`, `635` near GET | `124`, `641` | Current is consistent with REST divided by 10 in this charging sample. Power is consistent with watts. Both readings were changing. |
| `gridInputPower`, `outputPackPower` | `684`, `682` near GET | `684`, `684` | Consistent with watts; MQTT messages and the REST report are not one atomic sample. |
| `inputLimit`, `outputLimit`, `inverseMaxPower` | `1600`, `0`, `700` | `1600`, `0`, `700` | The three setpoints match their respective REST properties. |
| Head `packState`, pack `state`; `acMode` | `charging`, `charging`; `Input mode` | `1`, `1`; `1` | Observed enum pairs only. |
| `smartMode`, `lampSwitch`, `gridOffMode` | `OFF`, `ON`, `OFF` | `0`, `1`, `2` | Observed enum pairs only. |
| `heatState`, `pass`, `reverseState`, `socStatus` | `not_heating`, `no`, `no`, `calibrating` | `0`, `0`, `0`, `1` | Observed enum pairs only. `socStatus` is distinct from `socLimit`, which was `0` in the same REST report. |
| Pack `softVersion` | `1.1.2` | `4354` | MQTT reports a version string; REST reports a number. This comparison does not establish a general conversion. |

The head topic ID matched the REST report serial, and the pack topic ID matched its REST `packData` serial. This does not establish multi-pack ordering.

The REST report contained `socLimit`, `pvStatus`, `chargeMaxLimit` and `gridReverse`, but no MQTT state topic with any of those names appeared in this live capture. Specifically, `inputLimit` and `chargeMaxLimit` both happened to be `1600`; that does not make them interchangeable. Likewise, a single `reverseState` observation does not establish a substitute for `gridReverse`. The capture confirms several read mappings, but it does not demonstrate control parity.

## Live MQTT and REST comparison: discharge, standby and setting changes

The follow-up capture collected 4,997 messages on the same 37 topics, none delivered as retained. It included four REST snapshots during the capture and five snapshots for the settings comparison. The battery stayed in standby at 0 W during the settings tests.

| Test | MQTT | REST |
|---|---|---|
| Discharge at 100 W | `packState: discharging`, `acMode: Output mode`, `outputLimit: 100`; `outputHomePower` and `packInputPower` reached `100`. | `packState: 2`, `acMode: 2`, `outputLimit: 100`, and both power readings were `100`. |
| Stop discharge | `packState: standby`; `outputLimit`, `outputHomePower`, and `packInputPower` all reached `0`. | `packState: 0`; the same three readings were `0`. |
| Minimum SOC change | `minSoc` followed `10` → `15` → `10` percent. | `minSoc` followed `100` → `150` → `100` on the tested firmware. |
| Maximum charge power change | No `chargeMaxLimit` state topic appeared; `inputLimit` stayed at `1600`. | `chargeMaxLimit` changed `1600` → `1500` → `1600` W, while `inputLimit` stayed at `1600` W. They are separate settings. |

A separate max-charge-power test allowed more time for MQTT to react. REST confirmed `chargeMaxLimit: 1500` before and after a 60-second observation window. MQTT delivered 555 live messages in that window. `inputLimit` continued to report `1600`, and no `chargeMaxLimit` topic appeared. The original 1600 W maximum was restored and verified; the battery remained in standby at 0 W.

MQTT `socStatus` was `idle` during both discharge and standby. In the corresponding REST snapshots, `socStatus` was `0` and `socLimit` was `1`. MQTT `socStatus` therefore cannot be treated as the operating mode or as a direct replacement for `socLimit`. Neither capture showed an MQTT state topic for `socLimit`, `pvStatus`, `chargeMaxLimit`, or `gridReverse`. Direct Zendure PV production was not tested.

## Next evidence to collect

1. If direct PV is connected to the Zendure, compare MQTT with a targeted REST report during production to check the PV-dependent power calculation.
2. Check any separately available MQTT discovery metadata for the missing state topics. A topic that only reports availability does not supply the setting value.
3. If multiple packs are used, compare their topic identifiers and ordering with REST `packData` and the existing battery-order helper.

Until these gaps are resolved, this schema is evidence for a migration, not proof that the existing REST sensors or control safeguards can be replaced.
