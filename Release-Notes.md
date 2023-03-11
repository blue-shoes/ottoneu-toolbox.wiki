# Version 1.2.6
Bug Fix release for better stability.

- Overhaul of inflation calculation to handle unassigned values
- Refresh all pitcher tables in draft to handle that tables are not populated only by position eligibility
- Progress bars no longer appear off-screen because of bad parents
- Handle minor league player population from Ottoneu player pages correctly
- Fix issue loading saved values in ValueCalculation window
- Gracefully handle no internet connection at app startup
- Fix issue creating two-way player from new projection

# Version 1.2.5
Hot fixes for:
- Issues uploading players from Ottoneu pages
- Timing fixes for draft monitoring
- Column sorting methods in draft tool

# Version 1.2.4
Hot fixes for:

- Position tables updating in draft
- Salary information refreshing for players with FG Ids but no Ottoneu Ids
- Issue loading Draft Tool with no preferences file
- Timing issues with start/stop draft monitor

# Version 1.2.3
Hot fix for issue uploading values with no projection and no rate information.
Hot fix for draft table refresh.

# Version 1.2.2
Hot fix for issues importing Value sets

# Version 1.2.1
Hot fix for issues running Fill Games calcs on fresh install.

# Version 1.2.0
Major release
- Support for CouchManagers drafts
- Implementation of advanced input options for value calculations
- Addition of Include SV/HLD option for value calculations
- Tooltip displays where appropriate in various UI components
- Fix for issue importing projections for two-way players not already in database

# Version 1.1.2
- Application now automatically check for new latest release and informs user.
- Minor fix for showing latest Ottoverse salary information in Draft Tool
- Minor fix for loading H2H SABR leagues

# Version 1.1.1-beta2
Hotfix for browser issues automatically downloading projections with Chrome or Edge.

Minor fixes to values calculation refresh

Validation check of projection set ID type selection on custom upload

# Version 1.1.1-beta
Beta-hot fix for issues uploading projection csv files.

# Version 1.1.0
Feature update release.

New Features

- 4x4 and 5x5 Draft Results monitoring
- 4x4 and 5x5 Value Imports and display in Value Calculator
- Ability to upload values without a projection set
- FanGraphs Auction Calculator value upload
- Selected value set name displayed in Draft Results view
- FanGraphs login data stored using keyring instead of in plain text file for security

Bug Fixes

- Fix issue removing or updating draft targets
- Fix issue with Fill Games value calculation when too many relievers required to fill innings
- Pitchers displayed in value sets according to projected role, not just eligible positions
- Fix issue with Fill Games using all pitchers with relief eligibility to determine replacement level

# Version 1.0.2
Hot fix release for issue initializing database under new paradigm.

# Version 1.0.1
Service build release of Ottoneu Toolbox to correct issues in original release. Major fixes include:

- UI component to enter FanGraphs member credentials to allow for downloads of projections per new FG policy
- Fix for download issues resolving temporary file paths
- Suppressing blank command prompts for webdrivers during projection downloads
- Fix for issue where non-OPL leagues could have roster spots occupied by players not in the average salaries table.
- Fix for issue where attempting to open the draft tool with a newly imported league failed
- Cleanup of internal db issues when updating league rosters
- Methods to check db version and perform structutural updated via supplied scripts if necessary
- Addition of Release Notes and Contact menu item to Help menu

# Version 1.0.0

Initial Release