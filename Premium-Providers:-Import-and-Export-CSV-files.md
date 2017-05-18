## General work flow

### Developers

**Prerequisites:**

- Language specific characters (e.g. kanji) will **not** be supported and imported into the DB (agreed with Holger, 2017-05-18)
- Strings with 4byte characters, e.g. Emojis,  will be **truncated** before mysql db insert actions

**Development ENV:**

1. Check the validity of each CSV and modify the columns accordingly
2. Check import rake task `streetspotr:check` (example) before executing the import rake task
3. Execute the rake task, e.g. with `RAILS_ENV=development/staging/production bundle exec rake import:from_heidelberg_huerdenlos FILE="file_name"` via `huerdenlos.rake`

**Staging ENV:**

4. Deploy to staging and log into the staging server
5. Execute the `streetspotr:check` (example) rake task before import
6. Execute the `streetspotr:import` (example) rake task
7. Localize the provided pois via `RAILS_ENV=staging bundle exec rake poi:locate`
8. Execute the rake task `RAILS_ENV=staging bundle exec rake premium:upload PROVIDER=<file_name>` (This task needs to be done manually and is to display the map bubble 'streetspotr says: This place is fully wheelchair accessible.') on each provided poi (node) of a premium provider.


----

### 1. Streetspotr

0. Discuss and organize with Streetspotr the requirements (e.g. columns, formats). (Sozialhelden)
   
   For the CSV import via `streetspotr.rake` the CSV should contain:
 
```ruby

     # Following columns are mandatory for the import rake task:

     - row[:refid] # this column is necessary to compare with the unique identifier `row[:osm_id]`
     - row[:step] # => this column is necessary to evaluate wheelchair_stati
     - row[:toilet] # => this column is necessary to evaluate wheelchair_toilet_stati
     - row[:indoor] # => this column is necessary to evaluate wheelchair_toilet_stati
     - row[:photo_url] # => this column is necessary to fetch from external streetspotr url and assign it to `.photo_url`
       - should be protocol `https`
     - row[:photo_caption] # => this column is necessary for a photo description
       - data-type: string # => text longer than 255 varchar will be truncated
       - emojis (4byte chars) removed before import into the mysql2 database (to prevent mysql2 insert value encoding error)
     
     # Following columns are additional infos:

     - row[:title] # DUPLICATE: :title vs. :attr.Name (from sozialhelden)
     - row[:street] # DUPLICATE: :SpotStreet vs. :attrStreet (from sozialhelden)
     - row[:housenumber] 
     - row[:zipcode] # DUPLICATE: SpotZipCode vs. :attr.Postcode (from sozialhelden)
     - row[:city] # DUPLICATE: :Spotcity vs. :attr.City (from sozialhelden)
     - row[:country] 
     - row[:longitude] # DUPLICATE: :longitude vs. attr.Lon (from sozialhelden)
     - row[:latitude] # DUPLICATE: :latitude vs. attr.Lat (from sozialhelden)
     - row[:type] # :attr.Type (from sozialhelden) => needs further clarifaction
     - row[:category] # :attr.Category (from sozialhelden) => needs further clarifaction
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


### 2. Heidelberg Hürdenlos

**In order to fetch valid data from the CSV headers, make sure to:**

- use all downcase
- use underscore for more than 1 word
- use `ue` instead of `ü` for umlauts beyond strings and text
- use `encoding: 'UTF-8'` (as default) or `str.force_encoding('UTF-8')` if you run into transcoding issues

e.g. `row[:ref_url]` instead of `row[:refURL]` or `row[:ref-url]`.

The CSV from Heidelberg Hürdenlos should contain following columns for the import rake task via `huerdenlos.rake`:

```ruby
- row[:osm_id] # => each record of the CSV must have an osm_id as a unique identifier, otherwise it will skip to the next record until it finds an `osm_id` to compare if the `poi_id` exists in the database
- row[:wheelchair] # :aa_ampel # => this column is necessary to assign its value ('Grün' => 'yes', 'Gelb' => 'limited, 'Rot'=> 'no') to `provided_poi.wheelchair`
- row[:ref_url] # :aa_direktlink # => this column is necessary to assign its value (deeplink) to `provided_poi.url`
- row[:wheelchair_toilet] # :huerdenlos_toilette # =>
  # Conditions:
  - If (Hürdenlos Toilette=VBF) --> toilets:wheelchair=yes
  - If (Hürdenlos Toilette=NBF) --> toilets:wheelchair=no
  - If (Hürdenlos Toilette=TBF && Wheelmap=grün) --> toilets:wheelchair=yes (reason: I checked some and they seem to be much stricter than we are)
  - If (Hürdenlos Toilette=TBF & Wheelmap=Rot) --> toilets:wheelchair=no
  - If (Hürdenlos Toilette=TBF & Wheelmap=Gelb) --> ignore toilets:wheelchair
```

### Useful Links:

- [OSM Import guidelines](https://wiki.openstreetmap.org/wiki/Import/Guidelines)
- [OSM Forum to discuss imports](https://lists.openstreetmap.org/listinfo/imports)
