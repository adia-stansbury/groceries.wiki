Welcome to the groceries wiki!

Branches to not merge into master:
* nested_attributes_checkboxes: see commit message

### Gems to install not on Gemfile: 
* gem install google-api-client

### Google Calendar API notes
* `.start.date` & `.start.date_time` are methods on a calendar item, i.e. response_for_calendar_events.items.first

### Notes on DB
* unit column on IngredientNutrient isn't using Units table b/c different sorts of units used. Want dropdowns created by Unit table to contain just units used to measuring amounts of food when purchased, and not have values like kcal.