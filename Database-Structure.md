#### Common

* "type" field is singular lowercase name of entity (eg: "passion", "category", etc)
* views are grouped by what doc type they act on. eg, all filters for passions docs are under "_design/passions"

#### passions_db

Stores categories, passions and cities. This database is fully replicated to each device.

Entities
* city { id, name }
* category { id, name, slug }
* passion { id, name, category_id }

#### users_db

Remote only database to store full user information. This is not replicated to any device. It is accessed via server API only.

Entities
* user { id, name, display_name, email, password, picture }

#### profiles_db

Public information of user. Relevant profiles are replicated to user devices.

Entities
* profile { id, display_name, picture, passions[] }

#### messages_db

TBD

