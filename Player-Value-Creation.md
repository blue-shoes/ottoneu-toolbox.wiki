One of the most fundamental aspects of Ottoneu, or fantasy baseball in general, is properly valuing players. The most common analytical method for doing this is by taking player projections from some source, determining proper replacement levels for each position (that is, the talent level at which a replacement player should be readily available at a given position), and determining how much value each player is projected to produce above that replacement level. The Value Calculator interface of the Ottoneu Toolbox provides a simplified, intuitive method to generate custom values from a variety of publicly available projection systems or from custom projections uploaded by the user.

# Creating Values

Upon entering the Value Calculator interface, the user is greeted with the below view.

![image](https://user-images.githubusercontent.com/61890211/212493175-4731be81-29ce-4bbc-a4a6-50d9a7e82f21.png)

The view is split into three distinct sections from left to right: Inputs, Player Table, and Outputs

## Inputs

### Projection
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




# Uploading Values
