# Features

To focus development work, I'm listing all the target functionality here. This also will facilitate planning the internal structure of the code.

* Recipes
     * Enter a URL to auto-fill a recipe block
     * Manually enter or edit recipe fields
     * Delete recipes
* Calendar
     * Search for recipe tiles (text or drop-down menu)
     * Drag and drop recipes
     * Print calendar
* Evaluate
     * Generate grocery lists at arbitrary intervals
     * Estimate meal cost and serving costs

# Data structures

To successfully offer these features, this code will take the following approach with the data.

* Scraper Class
     * This class gets recipes from the web and formats them for inclusion in the library
     * Handles the customized nature of each web source and extracts the data
     * Get function returns a recipe class
* Evaluation class
     * This class returns information needed by the user
     * One function takes a list of recipes and creates a grocery list
     * Another function examines a list of recipes and determines their cost
* Calendar class
     * Dictionary of day objects
     * The keys are date objects
     * The values are day objects
     * Also has a dictionary of date objects (keys) and Boolean (values) specifying shopping trips
* Day class
     * Contains a dictionary of meal names (keys) and a list of recipe objects
     * We store recipe object instances to allow the user to customize recipes on a given day (from the base recipe)
* Library class
     * Contains a dictionary of recipes where the key is the recipe name, and the value is a Recipe class
     * Has customizable properties like name
     * Multiple libraries are possible for organization
* Recipe class
     * Each recipe will be contained in a recipe class
     * Instances of the recipe are added to the calendar to allow for customizing of each meal
     * Each recipe instance has a multiplier property setting a multiple of the ingredients
     * The recipe contains a dictionary of ingredients and instructions
* Ingredient object
     * Contains a value for the amount and a unit object and a name for the ingredient
     * Contains a conversion class that holds methods for unit conversions
          * Takes the value and unit of the current class as an argument
          * Returns an Ingredient object with a different value and unit
          * If the ingredients are dissimilar, then combine the names with a '+' to indicate a mixture
     * If the units are technically incompatible (g + tablespoons for example), then use material properties to convert and combine
* Types
     * Units are all a set of types (tbsp, cup, gram, oz, etc.)
     * String instructions that can be stored in series with ingredients

# Unit conversions

* We need classes of every common measurement unit
     * length
     * volume
     * mass
     * temperature
     * integer name for things like eggs
* It must initialize with any unit and convert to any other