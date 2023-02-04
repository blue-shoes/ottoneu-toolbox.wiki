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