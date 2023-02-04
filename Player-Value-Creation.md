One of the most fundamental aspects of Ottoneu, or fantasy baseball in general, is properly valuing players. The most common analytical method for doing this is by taking player projections from some source, determining proper replacement levels for each position (that is, the talent level at which a replacement player should be readily available at a given position), and determining how much value each player is projected to produce above that replacement level. The Value Calculator interface of the Ottoneu Toolbox provides a simplified, intuitive method to generate custom values from a variety of publicly available projection systems or from custom projections uploaded by the user.

# Creating Values

Upon entering the Value Calculator interface, the user is greeted with the below view.

![image](https://user-images.githubusercontent.com/61890211/212493175-4731be81-29ce-4bbc-a4a6-50d9a7e82f21.png)

The view is split into three distinct sections from left to right: Inputs, Player Table, and Outputs

## Inputs

### Projections
The most fundamental input for calculating values are the player projections themselves. [FanGraphs](https://www.fangraphs.com/) hosts several notable publicly available projection systems on their site, including Steamer, ZiPs, ATC, and THE BAT(X). For convenience, these projections can be automatically downloaded using the Toolbox, where they will be stored locally for fast retrieval. 

Select a Projection by clicking the "Select..." button on the Selected Projections line. A dialog for selecting projections is presented as shown below

<img src="https://user-images.githubusercontent.com/61890211/212493748-db5bfef4-ad07-4f4b-ac3e-0c537935b034.png" width="450">

If projections have been saved previously to the Toolbox, they are available for selection in the table. If no projections have been uploaded, or if new projections are desired, users may click the "Import New..." button, opening the Projection Import wizard.

<img src="https://user-images.githubusercontent.com/61890211/212493873-90ba6787-1d13-426f-aa67-c8044cf21cdb.png" width="300">

The drop-down menu provides a list of possible projection types and options to download a rest-of-season (RoS) projection and/or to scale the projection to the FanGraphs Depth Charts playing time projection (Note, ZiPs is automatically scaled to Depth Charts playing time as its playing time projections are not expected to match team decisions by design). If the user has a separate projection that they wish to upload, they may instead select the "Custom" projection type, which then allows them to specify a csv file for both the hitter and pitcher projections. These projections must have an id column that links each player to either his FanGraphs or Ottoneu player id, and the type of id is indicated by the user in the drop-down menu. When the "Next" button is clicked, either the requested projection will be downloaded from FanGraphs, or the user-provided projections will be uploaded to the Toolbox. 

--NOTE: The Toolbox requires that user have one of the following browsers installed to download projections: Chrome, Firefox, Microsoft Edge. The Toolbox will attempt to use the system default browser to download projections. If this fails, or if for some reason the user wishes for a different browser to be used for the download attempt, the browser type may be changed in the Menu -> Preferences dialog. Because of known issues with the Toolbox, only Firefox performs this download headlessly (i.e. without opening an observable browser window). Chrome and Edge will both open automatically driven browser windows to perform the download.

Uploaded projections are sanitized and checked that they have the required stat columns for the various Ottoneu formats. (For more details on upload requirements, see [[Upload Requirements]]. Once projections are successfully retrieved, the wizard displays a page for naming the projection set and giving a brief description, both of which are provided in the Projection Selection dialog.

<img src="https://user-images.githubusercontent.com/61890211/212494596-d03c5aa1-0dfa-4d00-a285-69c24b35196c.png" width="300">

Clicking "Finish" will save the projection set to the Toolbox database and load it into the Value Calculator.

### General Inputs
The following general inputs are then requested of the user:
- **Game Type**: Currently only the FanGraph Points and SABR Points formats are supported by the Value calculator. Future development work may be done to support 4x4 and 5x5 formats.
- **Number of teams**: The number of teams in the league for which values are being created. While most leagues are 12 teams (the default), several custom leagues have been created in the past with more teams, necessitating this support.
- **Hitter/Pitcher Split**: The user has the option to manually assign what percentage of league salary should be assigned to hitters and pitchers. If the checkbox is marked, the user then enters the percent to allocate to hitters (with the balance to pitchers). If the checkbox is not marked, hitter and pitcher points above replacement are pooled and values are determined based only on points above replacement.
- **Non-productive Salaries**: This amount of league salary will be taken out of the value calculation prior to assigning values. This money represents the amount of salary allocated to players below replacement level (such as prospects) or unused at the yearly auction and carried in-season.
- **Hitter Value Basis**: The rate stat for which values are calculated. This can be either points per game (P/G) or points per plate appearance (P/PA)
- **Min PA to Rank**: The minimum plate appearances required from a player to calculate a value. In addition, only players at or above this threshold will be used to determine replacement levels.
- **Pitcher Value Basis**: The rate stat for which values are calculated. This can be either points per game (P/G) or points per plate appearance (P/IP).
- **Min SP IP to Rank**: The minimum innings pitched required from a starting pitcher to calculate a value. In addition, only players at or above this threshold will be used to determine replacement levels.
- **Min RP IP to Rank**: The minimum innings pitched required from a reliving pitcher to calculate a value. In addition, only players at or above this threshold will be used to determine replacement levels.

### Replacement Level
The Toolbox provides three potential methods for determining replacement level.
- **Number Rostered**: For each position, the entered number of players will be placed above replacement level. Note that the Toolbox does not assume any hierarchy of positions; the number entered here will include all players with that positional designation (e.g. a 1B/OF eligible player will count for both the 1B and OF replacement level counts).
- **Replacement Level**: For each position, the entered number is the static replacement level in the value basis assigned in the General Inputs section.
- **Fill Games**: Based on the number of teams in the league, the Toolbox determines how many games and/or innings are required to have all teams fill their allotment. The Toolbox then iteratively moves replacement level for all positions until all games and/or innings are filled, with players being assigned to the position they are eligible at with the lowest replacement level. In addition to this, the user may enter any additional number of players to be rostered at a given position beyond the threshold at which all league games are filled.

Below the Replacement Level section, the user is given a button to calculate player values with the given inputs.

## Player Table

Once projections are loaded, the middle section containing the player table is populated with the projection data. Tabs are presented for overall projections, all hitters, all pitchers, and then individual positions. Currently, these are populated according to Ottoneu assigned positions. The Overall table presents a condensed view, with only player information, rate stats, and total points displayed. All other tabs display additional statistics retrieved from the Toolbox database.

Once a value calculation is performed, the values for each player are populated in the table. Values are calculated for each position a player is eligible at, with two-way players having separate values calculated for hitting and pitching. The Overall tab contains the highest value for each player, with two-way players displaying the sum of their hitting and pitching values. The Hitters and Pitchers tabs show the same highest value, with the exception of not summing two-way players' contributions. Individual position tabs show values for eligible players at that position, which may be lower than those from the Overall tab. For example, a player eligible at 1B and 2B will likely have a lower value displayed for 1B.

## Outputs

Once a calculation has been performed, the Outputs section is populated with overall results from the calculation. The following information is given to the user:
- **Calculated $/PAR**: The dollar value per point above replacement (PAR) is a key determination by the Toolbox during value calculation. This will be presented as either two values, if the user chose to manually assign a percentage of league salary to hitters and pitchers, or one value, if they did not.
- **Total PAR**: The total number of points above replacement calculated.
- **Hitter Data**: A table of each discrete hitting position, the number of players eligible at the position at or above replacement level, and what replacement level was for that position.
- **Total Batters Rostered**: This is the total number of batters who were determined to be at or above replacement level
- **Total Games Rostered**: This is the sum of the games played by the batters at or above replacement level
- **Pitcher Data**: A table of each discrete pitching position, the number of players eligible at the position at or above replacement level, and what replacement level was for that position.
- **Total Pitchers Rostered**: This is the total number of pitchers who were determined to be at or above replacement level
- **Total IP Rostered**: This is the sum of the innings pitched by the batters at or above replacement level

Once a calculation has completed, the Output section enables two buttons: Save Values and Export Values
- **Save Values**: This will save the last run Value Calculation to the Toolbox database for later retrieval by the program. NOTE: Changes made in the input section after the "Calculate" button was last pressed will not be saved to the database.
- **Export Values**: This will give the user to ability to export the calculated values to a file for use outside the program. If the user indicates that values should be written to an .xlsx (Excel) file, the file will contain a sheet for each position calculated. Otherwise, the program will write a csv file of the Overall values. The format of these files should allow for easy import into other tools, such as the [Surplus Calculator](https://www.patreon.com/vibbot).

# Uploading Values
Users may also upload values created outside of the Toolbox for use in other modules. The Toolbox supports value uploads for all Ottoneu formats. The Toolbox supports uploads from the [FanGraphs Auction Calculator](https://www.fangraphs.com/fantasy-tools/auction-calculator) and the Ottovalues site (for [FanGraphs Points](https://ottovalues.shinyapps.io/FGPts/), [SABR Points](https://ottovalues.shinyapps.io/SABR_Points/), [5x5](https://ottovalues.shinyapps.io/5x5_roto/), and [4x4](https://ottovalues.shinyapps.io/4x4_roto/)) with specialized handling. Other value sets may also be uploaded if the meet the [[Upload Requirements]].

Users may upload values by selecting the Menu -> Load Player Values option, which opens the Player Values selector. By clicking the "Import from File..." option, a value import wizard is opened. The first wizard page allows the user to select the type of value set to upload, either FanGraph Auction Calculator, Ottovalues File, or a Custom Value set.

## FanGraph Auction Calculator
FanGraph Auction Calculator values are exported from FanGraphs as two csv files, one for hitting and one for pitching. After selecting the FanGraphs Auction Calculator option in the wizard, the user is presented with a page that accepts the following inputs:
- **Name**: a name for the value set
- **Description**: an optional description for the value set
- **Hitter Value File**: the csv file for hitters exported from the FanGraphs Auction Calculator 
- **Pitcher Value File**: the csv file for pitchers exported from the FanGraphs Auction Calculator
- **Game Type**: the Ottoneu game type for the value set
- **Number of Teams**: The number of teams for the value set
- **Replacement Level Value**: The dollar value assigned to replacement level when creating the value set
- **Projections**: An optional input to assign a projection set to the uploaded values for use in other modules

Clicking the "Finish" button will begin the value upload. Using the known player positions, the PTS, and the aPOS columns from the upload, the Toolbox will calculate and store player values for each position the player is eligible at, as well as overall and hitter/pitcher values.

## Ottovalues ##
The Ottovalues site exports values as a single csv file with additional information that makes it possible to calculate position-specific values as well. After selecting the Ottovalues option in the wizard the user is presented with a page that accepts the following inputs:
- **Name**: a name for the value set
- **Description**: an optional description for the value set
- **Player Values File**: the csv file of values exported from the Ottovalues site
- **Player Id Type**: This should remain as the Ottoneu default
- **Selected Projections**: An optional input to assign a projection set to the uploaded values for use in other modules
- **Game Type**: the Ottoneu game type for the value set
- **Number of Teams**: The number of teams for the value set
- **Replacement Level Value**: The dollar value assigned to replacement level when creating the value set

Clicking the "Next" button will begin the data upload initialization. Depending on the Game Type the Toolbox will use the columns of the exported csv files to determine the dollars per figure of merit (points above replacement for points leagues and zScores for roto leagues) and the replacement level for each position. These values are then presented to the user on the final wizard page for confirmation. The user may alter these values if desired. When the user clicks "Finish", the Toolbox will calculate and store player values for each position the player is eligible at, as well as overall and hitter/pitcher values.

## Custom Values ##
After selecting the Custom values option in the wizard, the user is presented with a page that accepts the following inputs:
- **Name**: a name for the value set
- **Description**: an optional description for the value set
- **Player Values File**: the csv file of values to import.
- **Player Id Type**: The type of player id index used in the values file
- **Selected Projections**: An optional input to assign a projection set to the uploaded values for use in other modules
- **Game Type**: the Ottoneu game type for the value set
- **Number of Teams**: The number of teams for the value set
- **Hitter Value Basis**: The basis used for creating hitter values
- **Pitcher Value Basis**: The basis used for creating pitcher values 
- **Replacement Level Value**: The dollar value assigned to replacement level when creating the value set

Clicking the "Next" button will begin the data upload initialization. If the imported value set contains the required columns to perform replacement level calculations, they will be used to determine dollar values per figure of merit and replacement levels. If the columns are not present, but a projection is attached for points value sets, the Toolbox will use the projection set in conjunction with the imported value set to determine these values. Otherwise the Toolbox will upload the values without determining replacements levels.

If calculated, these values are then presented to the user on the final wizard page for confirmation. The user may alter these values if desired. When the user clicks "Finish", the Toolbox will calculate and store player values for each position the player is eligible at, as well as overall and hitter/pitcher values. If replacement levels were not calculated, individual position values are not calculated and the overall values are applied for each position.