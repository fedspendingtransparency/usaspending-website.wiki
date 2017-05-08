A wiki for the beta version of USAspending.gov.

# Vision Board

* An easier-to-use API

# Upcoming Work

* Data downloads
* Begin loading historic award transaction data from the current USAspending.gov
* Integrate glossary into the website
* Additional user testing on website search and filtering

# Release Log

## May 3, 2017

### Website

* Add money in/out sankey diagram to the account page
* Add object class filter to account page visualizations
* Add program activity filter to account page
* Add subawards tab to individual award pages
* Add executive compensation data to award details
* Add recipient category treemap to homepage
* Add tooltips to home page treemaps
* Update About page content
* Update assistance award display to include loans and insurance
* Fixes for visualization formatting on small screens

### API

* Add endpoints for subawards data: `subawards/`,`subawards/autocomplete`, and `subawards/total`
* Add `accounts/awards/total/` endpoint
* Update `recipients/autocomplete/` endpoint to return executive compensation data and better handle missing DUNS information
* Update `tas/categories/` endpoint to return a single set of numbers per fiscal year

### Data Loads

* Update existing transactions when applicable
* Update broker submission loader to accommodate edge case of agencies using multiple object class records to report de-obligated funds
* Fix funding toptier agency lookup when funding subtier agency is not provided on the transaction record

## April 19, 2017

### Website

* Add budget function filter to the search page
* Add federal account filter to the search page
* Add hover to home page treemap
* Add map to home page
* Add About page
* Add quarterly data to account visualizations
* Update contracts award page to include _parent award_, _not competed reason_, and _domestic or foreign entity_
* Fix minor visualization formatting issues

### API

* Add endpoint to display awards within federal accounts: `accounts/awards/`
* Add endpoints to support quarterly financials by treasury account symbol: `tas/balances/quarters/` and `tas/balanaces/quarters/total`
* Add endpoints to support quarterly financials by treasury account symbol, object class, and program activity: `tas/categories/quarters/` and `tas/categories/quaters/total/`
* Add ability to sum by multiple fields to the `total/` series of endpoints
* Add various code descriptions throughout the endpoints
* Update API doc organization and styling
* Update accounting data signs for consistent display
* Update pagination
* Fix bug that prevented display of transaction obligated amount in the `transactions/` endpoint

### Data Loads

* Add 2017 program activity codes
* Update program activity lookup to include budget year and agency
* Fix transaction <--> award mapping that was causing display of duplicate award records

# Website Documentation

### [Search Page Visualizations](Search-Page-Visualizations)
### [Federal Account Page](Federal-Account-Page)