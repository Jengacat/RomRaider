Unofficial test build of RomRaider, not a RomRaider release. It's RomRaider 1.1.1 plus RAM logging over UDS on CAN
(**SUBUDS**) for Subaru DIT ECUs. It defines the selected parameters' RAM addresses with service 0x2C and reads them
all back with one 0x22 request per poll, in the extended diagnostic session, with no security access. Nothing is
written to the ECU.

**Not yet tested on a car.** It has been checked against the ECU's own code in emulation: for every supported 2015-2021
ROM, the parameters read through SUBUDS return the same bytes as SSM, and the 2022+ addresses come from each ROM's own
data identifier table.

### New in this build

* **One logger protocol per ECU family**, all running the same SUBUDS code, so each family has its own parameters and
  CAN IDs in the logger definition:
  * **SH725XX**: the 2015-2021 WRX, Forester XT and Levorg (2.0 and 1.6), and the 2019-2021 Ascent;
  * **RH850**: the 2022+ WRX and the 2023+ Ascent and Legacy / Outback XT.

  The single SUBUDS choice of the earlier builds is gone from the logger definition: pick SH725XX or RH850 instead.
* **Read Codes** (Tools menu) over SUBUDS: one standard UDS request (19 02 FF) returns every code the ECU has set.
* **Learning Table Values** (Tools menu) over SUBUDS: fine learning knock correction and A/F learning tables, DAM and
  the learned cam positions, read from RAM. Open your ROM in the editor first to see its own rpm and load ranges.
* 2022+ ECUs: 97 parameters, up from 39.

### What to download

* `RomRaider-SUBUDS-@TAG@-windows.zip` (or `-linux.zip`)
* `DIT_Logger_SUBUDS.xml`: the logger definition for both families. The latest copy is always in the
  [subaru-dit-defs logger folder](https://github.com/Jengacat/subaru-dit-defs/tree/main/logger).

### How to test

1. Unzip anywhere (it runs alongside an installed RomRaider). On Windows the OpenPort 2.0 needs **32-bit Java 8**,
   the same one an installed RomRaider uses; if `javaw.exe` isn't the 32-bit one, set `java_path` in `run.bat`.
2. Run `run.bat`, open the Logger, and load `DIT_Logger_SUBUDS.xml` as the logger definition.
3. Settings → Logger Protocol → **SH725XX** (2015-2021) or **RH850** (2022+), port = your OpenPort (J2534).
4. Ignition on (engine running is fine), select a few parameters, and start logging.
5. Please open an issue with your ROM's calibration ID and the result, good or bad. If it fails,
   `%HOMEPATH%\.RomRaider\romraider_sout.log` says why.

The 2022+ ECU takes these requests only on CAN ID 0x7A2, not the usual 0x7E0, and it isn't known yet whether the car
passes 0x7A2 through the OBD port. If it doesn't, nothing will log on those cars.

### Source

Built from commit @SHA@ on branch `subuds-test-build` (the `subuds-pr` branch of RomRaider pull request #251, plus
this build workflow). RomRaider is GPL-2.0; the license and source are in each zip.
