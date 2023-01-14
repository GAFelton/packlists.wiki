# Pie in the Sky
PackLists is a webapp which allows a user to define groups of items commonly packed for certain types of trips. Trip duration will scale the number of items suggested, and trip destination & expected climate/season will influence what is included on the list. Users save lists to their profile, and can use/re-use them as "checklists" during packing, to ensure they have everything. Users can make lists public, searching for other users lists for a similar duration/destination to inspire them. "AI" trained on packing list data will be able to make suggestions for new lists based on criteria.

# MVP
Above is what it could be. Let's start out with what needs to be done first.

## MVP v1
User is able to save a list of items with tags.
* Python dict to store data.
* backend functions to GET, POST, PUT, DELETE items to the dict.
* Frontend basic HTML form to interact with backend functions.

## MVP v2
* New functionality: Filter list by tags
* New functionality: Distinct users
* MVC for interacting with data.
* Material UI/Styling library for frontend.
* Unit Tests/Automated Testing

## MVP v3
Data architecture very important at this stage. Try to future-proof where possible.
* User authentication
* SQL Database to store data.
* API for interacting with database.
* React-based form to interact with backend functions.

## MVP v4
* New functionality: Trip duration scaling
* New functionality: Ability to create multiple lists
* New functionality: "List suggestions" based on other user entries.
* Deploy to Cloud. AWS, Google, Cloud, Azure, etc.

## MVP v5
* New functionality: Checklist mode
* New functionality: Import/Export from Excel/CSV(?)
* External API (api keys)
* Containerization?
* etc.