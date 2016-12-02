This is a guide to easy up the process of introducing new node types to the wheelmap project.

## 0. Get infos from Sozialhelden

- Product manager (Sozialhelden) will provide a list of:
  - openstreetmap categories 
  - openstreetmap tags
  - mapicons

  that need to be introduced into the wheelmap project.


#### Useful resources

- Search and find tags that are used by openstreetmap: http://tagfinder.herokuapp.com/
- Search for appropriate marker icons & generate custom colors here: https://mapicons.mapsmarker.com/category/markers/

## I. Add icons

- Add the new icons to the folder `app/assets/images/icons` # a sprite will be generated automatically by compass

## 2. Generate icons zip

- Generate icons zip with the rake task: `bundle exec rake assets:create_zip` # this is for the mobile users that rely on the icons in `public/assets`

Find more infos [here](https://github.com/sozialhelden/wheelmap/wiki/Add-new-Node-Type-Icons)

## 3. Add keys & values

- Add the new keys & values to the resource file `categories.yml`(EN) # this file is needed to start the transifex translation process
- Add the new keys and values to `fixtures/node_types.yml` for tests

## 4. Pull & export translations

- After `OK` from product manager fetch the new translations from transifex with: `tx pull`
- Generate i18n js files with `bundle exec rake i18n:js:export` after importing the new translations

## 5. Update seed file

- Add new node types categories to the seed.rb file.

**Attention: Make sure to empty your database to prevent duplicates before seeding data from `db/seed.rb` file into the database.**

## 6. Get new node types into the database

**If your database is not empty, don't seed from the `seed.rb` file, add the new categories manually to the database instead by running following example in the rails console:**

```
public_transfer = Category.find_by_identifier('public_transfer')
NodeType.create([
  {category: public_transfer, identifier: :bicycle_rental,  osm_key: 'amenity',   osm_value: 'bicycle_rental', icon: 'cycling.png'},
  {category: public_transfer, identifier: :parking,         osm_key: 'amenity',   osm_value: 'parking',        icon: 'parking.png'}
])
```
####  Example to check if new node types have been created and order:
`SELECT osm_id, created_at FROM pois WHERE node_type_id IN (SELECT id FROM node_types WHERE DATE(created_at) = '2016-11-29') ORDER BY created_at DESC LIMIT 100;`

### TO BE CONTINUED