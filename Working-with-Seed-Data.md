At present, we're using seed data in a fashion atypical of most Rails applications. Content on staging and development environments is populated using the seed data files located in [the `db/seeds` folder](https://github.com/deptofdefense/move.mil/tree/master/db/seeds). Seed data is _supposed_ to be throwaway data used to bootstrap an application in development. Lacking a proper content management system (CMS), we opted to use seed data files to populate the database-managed portions of the application.

Seed data files may be in CSV, JSON, or YML formats.

## Loading Seed Data

In a development environment, seed data may be loaded by running `bin/rails db:seed`.

In staging and production environments, seed data is loaded automatically during the deploy process. This process has the down side of reloading seed data whenever new AWS EC2 instances spin up. **This behavior is undesirable** and work should be done to improve content population and management in the database.

## Creating New Seed Data

Should new seed data files be necessary before implementation of a proper content management system, add new files to `db/seeds` and update [`db/seeds.rb`](https://github.com/deptofdefense/move.mil/blob/master/db/seeds.rb) with the necessary Ruby code to import content into the database.