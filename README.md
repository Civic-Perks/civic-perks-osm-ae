# United Arab Emirates — OpenStreetMap places and cities

The named places and the cities of **United Arab Emirates** (AE), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 47,450 places in 5 part(s) of this repository
- 1,837 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **24 cities**, **148 towns** and 1,665 smaller settlements, 1,837 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Adman | city | 25.4173 | 55.4735 |
| أبو ظبي | city | 24.4538 | 54.3774 |
| أم القيوين | city | 25.5520 | 55.5475 |
| البدية | city | 25.4331 | 56.3380 |
| البريمي | city | 24.2592 | 55.7838 |
| الشارقة | city | 25.3462 | 55.4211 |
| الظنة | city | 24.1698 | 52.6282 |
| العين | city | 24.2249 | 55.7452 |
| الفجيرة | city | 25.1245 | 56.3355 |
| المدام | city | 24.9120 | 55.7763 |
| جبل علي الصناعية | city | 24.9962 | 55.1277 |
| حتا | city | 24.7976 | 56.1206 |
| حتا | city | 24.8024 | 56.1153 |
| خورفكان | city | 25.3492 | 56.3478 |
| دبا الحصن | city | 25.6177 | 56.2689 |
| دبا الفجيرة | city | 25.5993 | 56.2843 |
| دبي | city | 25.2647 | 55.2924 |
| رأس الخيمة | city | 25.7738 | 55.9382 |
| ضدنا | city | 25.5219 | 56.3582 |
| عجمان | city | 25.3937 | 55.4451 |
| غنتوت | city | 24.8867 | 54.8846 |
| كلباء | city | 25.0513 | 56.3542 |
| مدينة الفجيرة | city | 25.1460 | 56.3353 |
| مربح | city | 25.2761 | 56.3606 |
| Al Aqah - العقة | town | 25.4965 | 56.3579 |
| Al Subaygha | town | 24.8774 | 55.9893 |
| Aqqah | town | 25.4994 | 56.3563 |
| Kadrah | town | 25.1900 | 56.0031 |
| Sharm شرم | town | 25.4699 | 56.3459 |
| Zayed City | town | 23.6215 | 53.6991 |
| أبو الأبيض | town | 24.1924 | 53.7732 |
| أبو حريبة | town | 23.7099 | 55.1246 |
| أبو قرين | town | 23.2325 | 54.5979 |
| أم الأشطان | town | 23.8431 | 52.3279 |
| أم الزمول | town | 22.8952 | 54.9412 |
| أم ليله | town | 23.9179 | 54.0472 |
| ابن رشيد | town | 25.2094 | 55.7307 |
| البحائص | town | 25.0174 | 55.8228 |
| البدية | town | 25.4380 | 56.3427 |
| البديعة | town | 23.6643 | 53.8375 |
| البطائح | town | 25.2793 | 55.7380 |
| الثيب | town | 25.2368 | 56.3487 |
| الجدة | town | 25.9962 | 56.0832 |
| الجزيرة | town | 23.4973 | 52.2853 |
| الجير | town | 26.0357 | 56.0979 |
| الحلاة | town | 25.4767 | 56.1793 |
| الحلاة | town | 25.4792 | 56.1830 |
| الحمرية | town | 25.4565 | 55.5134 |
| الحيل | town | 25.0996 | 56.2803 |
| الحييلة | town | 25.7981 | 56.1024 |
| الختم | town | 24.1900 | 54.9937 |
| الخزنة | town | 24.1691 | 55.1340 |
| الخوالد | town | 24.9766 | 55.8378 |
| الدفين | town | 24.9648 | 55.7796 |
| الدقداقة | town | 25.6693 | 55.9654 |
| الذيد | town | 25.2807 | 55.8781 |
| الروضة | town | 24.1046 | 55.5029 |
| الرويس | town | 24.0859 | 52.7208 |
| الزبير | town | 25.3784 | 55.6347 |
| الزراف | town | 23.6779 | 54.0809 |

The other 112 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
