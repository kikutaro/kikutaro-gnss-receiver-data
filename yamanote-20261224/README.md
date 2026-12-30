# GNSS logs from a full loop of the Yamanote Line, Tokyo (24 December 2026)

Logs from two u-blox receivers carried on board a JR Yamanote Line train. The F9P file and the X20P file from Yurakucho overlap in time.

| File | Receiver | Start - end (UTC) | Route | Contents |
|---|---|---|---|---|
| yamanote_20261224_f9p.nmea | ZED-F9P | 03:02:05 - 04:07:19 | Yurakucho to Yurakucho via Ueno, Ikebukuro, Shinjuku, Shinagawa (full loop) | NMEA |
| yamanote_20261224_x20p_from-shinagawa.ubx | X20P | 02:46:07 - 02:54:23 | Shinagawa to near Shimbashi | UBX + NMEA |
| yamanote_20261224_x20p_from-yurakucho.ubx | X20P | 03:02:09 - 03:47:26 | Yurakucho to near Ebisu via Ueno, Shinjuku | UBX + NMEA |
| yamanote_20261224_x20p_from-ebisu.ubx | X20P | 03:50:36 - 04:07:01 | near Ebisu/Meguro to Yurakucho via Shinagawa | UBX + NMEA |

- Rate: 1 Hz. JST = UTC + 9 h.
- NMEA: RMC, VTG, GGA, GSA, GSV, GLL.
- UBX: NAV-PVT, NAV-SAT, NAV-SIG, NAV-ORB, NAV-CLOCK, NAV-SVIN, NAV-RELPOSNED, MON-RF, MON-COMMS, MON-SPAN (2 messages).
- No raw observations (RXM-RAWX), so RINEX conversion and post-processed positioning are not possible.
- No independent reference trajectory. The positions are receiver output, not ground truth.
- The X20P files are filtered copies: configuration, undocumented and encrypted messages, text messages and 3,748 stray bytes were removed. Remaining messages are unchanged.
- The X20P receiver is a MEB-ZEDX20P. Its antenna is labelled only "Multi-band Active GNSS Antenna" and "Made in China".
- The ZED-F9P antenna is labelled only "GPS/BD ANTENNA".
- Antenna makers and model numbers are unknown. The antenna positions in the car are not documented yet.

License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
