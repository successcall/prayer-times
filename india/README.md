# India prayer times

Publish one JSON file per selectable timetable directly in this folder on the main branch. Keep filenames stable for updates. Use a new filename to offer another version alongside an existing one. The India Kotlin display discovers these files when Prayer time sources opens online or the user chooses Refresh timetables. Use `version.json` for timetable labels and India app release metadata. It never appears as a timetable.

In `version.json`, add one `prayerTimes` entry per timetable with its exact `file`, readable `name` and data `version` (YYYYMMDD). Update the top-level `version` and UTC `lastUpdated` when editing the manifest. The picker displays the published name and data version. The app detects file changes by Git revision. Keep APK version information separate under `apps`.

For automatic discovery before the manifest is updated, give each file a distinct, readable top-level `name`, such as `Mumbai Central 2027`. The picker uses the filename when the name is missing and adds filenames to duplicate titles. Check all schedules before publishing.

Use `data.json` as the format reference. Each UTF-8 file must be at most 2 MiB and use `schemaVersion` 1 and timezone `Asia/Kolkata`. Map city names in `cities` to the exact keys in `locations` (`IN:latitude:longitude`). Each location contains dates in yyyy-MM-dd format. Supply 24-hour HH:mm times in order for `fajr`, `sunrise`, `dhuhr`, `asr`, `maghrib` and `isha`. Optional `asrHanafi` must be at or after Asr and before Maghrib.

The current `data.json` covers 18 cities for 2026 and 2027. Its values were calculated using the Adhan Karachi method with 18 degrees for Fajr and Isha and both standard and Hanafi Asr. The display uses only the selected file for base times. Missing dates and locations remain unavailable.
