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

--NOTE: The Toolbox requires that user have one of the following browsers installed to download projections: Chrome, Firefox, Microsoft Edge. The Toolbox will attempt to use the system default browser to download projections. If this fails, or if for some reason the user wishes for a different browser to be used for the download attempt, the browser type may be changed in the Menu -> Preferences dialog.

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

## Outputs

# Uploading Values
