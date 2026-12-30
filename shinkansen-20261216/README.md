# GNSS logs from the Tokaido and Sanyo Shinkansen, Tokyo to Hiroshima (16 December 2026)

NMEA logs from a u-blox ZED-F9P receiver recorded on board, including many tunnel outages.

| File | Start - end (UTC) | Route |
|---|---|---|
| shinkansen_20261216_tokyo-nagoya.nmea | 04:31:18 - 06:08:55 | Tokyo area to Nagoya |
| shinkansen_20261216_nagoya-hiroshima.nmea | 06:10:34 - 08:25:44 | Nagoya to just before Hiroshima |

- Rate: 1 Hz. JST = UTC + 9 h.
- Sentences: RMC, VTG, GGA, GSA, GSV, GLL.
- No valid fix in 934 of 5,548 epochs (Tokyo-Nagoya) and 1,605 of 6,647 epochs (Nagoya-Hiroshima).
- Recording gaps: 311 s from 06:03:42 in the first file; 362 s from 07:20:31, 390 s from 07:58:39 and 715 s from 08:11:57 in the second.
- The highest reported speed in the second file is 360 km/h. This is probably a receiver error, not the train speed.
- No raw observations and no independent reference trajectory. The positions are receiver output, not ground truth.
- The receiver model was stated by the data owner; the log itself does not record it. The antenna is labelled only "GPS/BD ANTENNA"; its maker and model number are unknown. Its position in the car is not documented yet.

License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
