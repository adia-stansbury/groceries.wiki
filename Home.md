Welcome to the groceries wiki!

Documentation for libraries included:
http://bootstrap-datepicker.readthedocs.io/en/latest/methods.html#

Branches to not merge into master:
* nested_attributes_checkboxes: see commit message

### Google Calendar API notes
* `.start.date` & `.start.date_time` are methods on a calendar item, i.e. response_for_calendar_events.items.first

### Notes on DB
* unit column on IngredientNutrient isn't using Units table b/c different sorts of units used. Want dropdowns created by Unit table to contain units used for measuring amounts of food when purchased, and not have values like kcal. Another option: use unit table for IngredientNutrient and add column on Unit to indicate if this unit is to be displayed on ingredient form.

### ENV variables stored in .zshrc