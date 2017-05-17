## General work flow

### Streetspotr

0. Discuss and organize with Streetspotr the requirements (e.g. columns, formats). (Sozialhelden)
   
   For the CSV import via `streetspotr.rake` the CSV should contain:
 
```bash
     - row[:refid] # DUPLICATE: :refid vs. :attr.Id
     - row[:title] # DUPLICATE: :title vs. :attr.Name
     - row[:street] # DUPLICATE: :SpotStreet vs. :attrStreet
     - row[:housenumber] 
     - row[:zipcode] # DUPLICATE: SpotZipCode vs. :attr.Postcode
     - row[:city] # DUPLICATE: :Spotcity vs. :attr.City
     - row[:country] # :SpotCountry
     - row[:longitude] # DUPLICATE: :longitude vs. attr.Lon
     - row[:latitude] # DUPLICATE: :latitude vs. attr.Lat
     - row[:type] # :attr.Type
     - row[:category] # :attr.Category
     - row[:step]
     - row[:toilet]
     - row[:indoor]
     - row[:photo_url]
       - should be protocol `https`
     - row[:photo_caption] 
       - should be no longer than 255 varchar
       - emojis will be converted to ascii and not imported into the mysql2 database (to prevent mysql2 insert value encoding error)
     - row[:comment] # description vs. comment/feedback
```

1. Create a Github ticket for the csv export according to the requirements. (Sozialhelden)
2. Export wheelmap data to a csv file via [rake task](https://github.com/sozialhelden/wheelmap/blob/master/lib/tasks/export.rake) and send file to Sozialhelden. (Developers)
3. Seed wheelmap data into the Streetspotr app. (Streetspotr)
4. After Streetspotr-campaign has ended send back final csv file to Sozialhelden. (Streetspotr)
5. Send final csv file to developers. (Sozialhelden)
6. Check validity of final csv file. (Developers)
7. Import csv data into the wheelmap database via [rake task](https://github.com/sozialhelden/wheelmap/blob/master/lib/tasks/streetspotr.rake). (Developers)
8. Import Streetspotr photos (provided through image-url) into the wheelmap database & localize them via [rake task](https://github.com/sozialhelden/wheelmap/blob/master/lib/tasks/poilocator.rake). (Developers)


### Heidelberg Huerdenlos

The CSV from Heidelberg Huerdenlos should contain following columns in order to fetch data via `huerdenlos.rake`:

- `row[:osm_id]` => each record of the CSV must have an osm_id as a unique identifier, otherwise it will skip to the next record until it finds an `osm_id` to compare it with the `poi_id` in the database
- `row[:aa_ampel]` => this column is necessary to assign its value to `provided_poi.wheelchair`
- `row[:aa_direktlink]` => this column is necessary to assign its value (deeplink) to `provided_poi.url`


### Useful Links:

- [OSM Import guidelines](https://wiki.openstreetmap.org/wiki/Import/Guidelines)
- [OSM Forum to discuss imports](https://lists.openstreetmap.org/listinfo/imports)
