At present, we're using seed data in a fashion atypical of most Rails applications. Content on staging and development environments is populated using the seed data files located in [the `lib/data` folder](https://github.com/deptofdefense/move.mil/tree/master/lib/data). Seed data is _supposed_ to be throwaway data used to bootstrap an application in development. Lacking a proper content management system (CMS), we opted to use seed data files to populate the database-managed portions of the application.

Seed data files may be in CSV, JSON, or YML formats.

## Loading Seed Data

In a development environment, seed data may be loaded by running `bin/rails db:seed`.

In staging and production environments, seed data is loaded automatically during the deploy process. This process has the down side of reloading seed data whenever new AWS EC2 instances spin up. **This behavior is undesirable** and work should be done to improve content population and management in the database.

## Creating New Seed Data

Should new seed data files be necessary before implementation of a proper content management system, add new data files to `lib/data`. Next, create a new Ruby file in `db/seeds` that implements a class namespaced under the `Seeds` module. This new Ruby file should be named using a `*.seeds.rb` suffix. Lastly, update [`db/seeds.rb`](https://github.com/deptofdefense/move.mil/blob/master/db/seeds.rb) with the necessary Ruby code to import content into the database.

An example seeds class (in this case, [`db/seeds/entitlements.seeds.rb`](https://github.com/deptofdefense/move.mil/blob/master/db/seeds/entitlements.seeds.rb)) might look like:

```rb
require 'yaml'

module Seeds
  class Entitlements
    def seed!
      Entitlement.create!(entitlements)
    end

    private

    def entitlements
      YAML.load_file(Rails.root.join('lib', 'data', 'entitlements.yml'))
    end
  end
end
```