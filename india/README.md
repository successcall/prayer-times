# India prayer times

data.json contains calculated daily times for 2026 and 2027 in India Standard Time. The cities map lists preset coordinates. Times use the adhan package's Karachi method (18 degrees for Fajr and Isha), standard Asr and Hanafi Asr. These are calculated values, not published masjid schedules.

The India display uses the same file offline and calculates missing dates and coordinates locally. Regenerate from the India app directory with dart tool/generate_india.dart 2026. Review changes before publishing. version.json is reserved for India releases.
