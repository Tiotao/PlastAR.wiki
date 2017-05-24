# Definitions

**Main Project**: Unity project that contains the main application

**Content Builder Project**: Unity project that organises cast information and export it as a transferable Unity package

**ADF**: Area description file that stores real world space information

**Cast Position File**: A XML file that stores the position of the cast in real world

# Required Software
## Develop Machine
- Unity 5.5.2f1 (with android building environment)
- Android Stuido
- Android SDK (APK 17)

## Google Tango
- Tango Explorer
- ADF Manager


# Instructions

## Create new map

### 1. Space scanning

Open Tango Explorer on Google Tango.

[[/images/setup/tango-explorer-icon.png]]

Tap on `LEARN`

[[/images/setup/tango-explorer-view.png]]

Walk around the space until `Area Recognized' is visible for most of the places

Save the ADF

### 2. Add casts' virtual markers

Open Plastar with `Developer Mode' ticked

[[/images/setup/developer-mode.png]]

Select the ADF you just saved and Tap on `START`

[[/images/setup/start-plastar.png]]

Tap to place a virtual marker, you will see a red spinning marker appear on the screen

Once finish placing all the markers, Tap on `SAVE`

## Export an existing map

### 1. Export ADF

Open ADF Manager

Select the ADF

Tap On `Export`

The ADF file will be exported to the root sdcard diectory `/sdcard/`

### 2. (Optional) Export Cast position file
Cast Position file is saved at `/sdcard/Android/data/com.projecttango.plastar/files/{adf-name}.xml`

## Import an existing map

### 1. Import ADF

Copy the ADF file into Tango directory `/sdcard/`

Open ADF Manager

Tap On `IMPORT AREA DESCRIPTION`

In the pop-up textbox, append the name of the ADF file

Tap On 'OK' and restart the application, you will see the imported ADF in the list.

### 2. (Optional) Transfer cast position from one Tango to the other
Copy the Cast position file to following address: `/sdcard/Android/data/com.projecttango.plastar/files/{adf-name}.xml`

## Add new cast

### 1. Prepare cast content

Organize the cast information into the suggest format

A sample can be found here: `https://github.com/Tiotao/Plastar-assetbundler/tree/master/Assets/Resources/cast000`
where `000` is the id of the cast.

Copy the folder to `Resource` folder in Content Builder Project

Open Content Builder Project, Find Bundler Object in Hierarchy

[[/images/setup/bundler-object.png]]

Enter cast id in `Bundler` Script

[[/images/setup/bundler-script.png]]

Run the Project and Marker{id} gameobject will be generated

[[/images/setup/asset-play-mode.png]]

### 2. Export content as Unity Package

In Project Tab, find `Prefabs\Marker{id}.prefab`

Right click and select `Export Package`

[[/images/setup/export-package.png]]

Click `Export`

[[/images/setup/export-package-window.png]]

### 3. Import Package to the main project

`Asset` -> `Import Pakcage` -> `Custom Package`

[[/images/setup/import-custom-package.png]]

Note: Do not import Scripts and Shaders

[[/images/setup/no-override.png]]

### 4. Adjustments and Review

Enable Slider to simulate finger sliding on Tango screen, make sure hotspots are in the right place

[[/images/setup/slider-position.png]]

Tick the box to enable slider

[[/images/setup/slider-inspector.png]]

Adjust size of the cast model or hotspot position in 3D space if hotspot are slightly off

[[/images/setup/cast-model-position.png]]

[[/images/setup/hotspot-position.png]]

Preview the changes in Play Mode

### 4. Build new APK

Open Menu, `File` -> `Build Settings`

[[/images/setup/build-settings-menu.png]]

Click `Build`

[[/images/setup/build-settings.png]]

### 5. Add to new cast to map

Open Plastar with `Developer Mode' ticked

[[/images/setup/developer-mode.png]]

Select the target ADF and Tap on `START`

[[/images/setup/start-plastar.png]]

Tap to place additional virtual marker, you will see a red spinning marker appear on the screen

Once finish placing all the markers, Tap on `SAVE`

## Remove cast

### 1. Remove cast from main project

Open Main Project, Delete `Marker{id}` GameObject from 

[[/images/setup/delete-marker.png]]

### 2. Build new APK

Open Menu, `File` -> `Build Settings`

[[/images/setup/build-settings-menu.png]]

Click `Build`

[[/images/setup/build-settings.png]]


### 3. Delete cast from map

Open Cast Position File, remote the cast entry

## Edit cast

### 1. Edit cast in main project

Open Main Project, Edit `Marker{id}` GameObject in Hierarchy

[[/images/setup/marker-content.png]]

### 2. Build new APK

Open Menu, `File` -> `Build Settings`

[[/images/setup/build-settings-menu.png]]

Click `Build`

[[/images/setup/build-settings.png]]


