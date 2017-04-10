## General work flow

### Streetspotr

0. Discuss and organize with Streetspotr the requirements (e.g. columns, formats). (Sozialhelden)
1. Create a Github ticket for the csv export according to the requirements. (Sozialhelden)
2. Export wheelmap data to a csv file via [rake task](https://github.com/sozialhelden/wheelmap/blob/master/lib/tasks/export.rake) and send file to Sozialhelden. (Developers)
3. Seed wheelmap data into the Streetspotr app. (Streetspotr)
4. After Streetspotr-campaign has ended send back final csv file to Sozialhelden. (Streetspotr)
5. Send final csv file to developers. (Sozialhelden)
6. Check validity of final csv file. (Developers)
7. Import csv data into the wheelmap database via [rake task](https://github.com/sozialhelden/wheelmap/blob/master/lib/tasks/streetspotr.rake). (Developers)
8. Import Streetspotr photos (provided through image-url) into the wheelmap database & localize them via [rake task](https://github.com/sozialhelden/wheelmap/blob/master/lib/tasks/premium.rake). (Developers)


### Useful Links:

- [OSM Import guidelines](https://wiki.openstreetmap.org/wiki/Import/Guidelines)
- [OSM Forum to discuss imports](https://lists.openstreetmap.org/listinfo/imports)
