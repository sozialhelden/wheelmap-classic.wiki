# Translation Guide Wheelmap

## Purpose of this document
Wheelmap has many apps and many languages. This document shall help any developer to inform us whenever translations are needed and get them in a timely manner.

It is also a guide for all Sozialhelden on how to get translations done.

## Nearby places
Wheelmap use data from the API of [Accessibility Cloud](https://github.com/sozialhelden/accessibility-cloud).
Theses data are translated from Transifex:
   - http://www.transifex.com/sozialhelden/accessibility-cloud/


## Step by Step Guide Webapp
1. Product manager describes a new feature or change as github issue. 
  - S/he amends all required text to this issue.
  - All text needs to be reviewed by a native speaker beforehand.
  - The texts are attached as yml files (EN)
    - The latest resource files (EN) that are merged and used in the wheelmap project are located here:
      - https://github.com/sozialhelden/wheelmap/blob/master/config/locales/en/authentication.yml
      - https://github.com/sozialhelden/wheelmap/blob/master/config/locales/en/categories.yml
      - https://github.com/sozialhelden/wheelmap/blob/master/config/locales/en/ember.yml
      - https://github.com/sozialhelden/wheelmap/blob/master/config/locales/en/relaunch.yml
      - https://github.com/sozialhelden/wheelmap/blob/master/config/locales/en/wheelmap.yml
  - Product manager edits the resource files (EN) directly in the editor (e.g. via www.atom.io or www.sublimetext.com) and either sends them to the developers or uploads them to a Github issue
  - The developers review the updated keys and translations of the resource files (EN) and confirm they are technically okay
2. The updated resource files are to be uploaded to Transifex by the product manager
2. Volunteers translate files on transifex:
   - http://www.transifex.com/sozialhelden/wheelmap-website/
   - http://www.transifex.com/sozialhelden/wheelmap-react-frontend/
3. The product manager ensures the translations are done and comments on the issue as soon as this happened
4. After the notification that the translations are done the developer creates the new feature with the given new strings (pulled from transifex).
   - In case new strings come up, this is discussed in the comments section of the issue directly. 
5. The developer deploys the version on staging for final review
6. PM gives ok
7. developer deploys live.

## Step by Step Guide Wordpress site
At least [news.wheelmap.org](http://news.wheelmap.org) is a WP site. Wheelmap is a Ruby Webapp "merged" in the WP site.

**TODO**: Explain how to translate this part of Wheelmap.

## Step by Step Guide mobile Apps
1. Product Manager describes new feature for developer
   - with new text in English (verified by native speaker)
   - with app update description in English (and German) (for Android: https://support.google.com/googleplay/android-developer/answer/189724 )
1. Mobile Developer creates a new feature which requires new strings
2. Developer (Raphael) emails new strings in source language (English) to silke and CC Jonas + Svenja
3. Silke reviews source language strings and emails reviewed/corrected file to Svenja and Jonas
4. Svenja and Jonas update the source language file in Transifex & inform translators about changes
4. Volunteers translate files on transifex:
   - http://www.transifex.com/sozialhelden/wheelmap-android/
   - http://www.transifex.com/sozialhelden/wheelmap-iphone/
   - http://www.transifex.com/sozialhelden/wheelmap-windows-phone/
5. Volunteers have some time (24h? 2 weeks?) to work
6. Missing translations of the most important languages (?) are ordered for pay via Transifex and completed within 1-2 days. When ordering translations, a certain briefing is included: https://docs.google.com/document/d/1nwz6ImUH31CKaaTR7ITyiwf85v-o_womDMwepQTES-4/edit?usp=sharing 
7. Svenja or Jonas review the ordered translations.
8. Svenja emails developer (Raphael) that translations are complete and ready to use in transifex
9. developer implements strings into app and deploys new beta version
10. Sozialhelden test the new beta and give green light to developers
11. developers deploys app live