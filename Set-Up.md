# Definitions

**Main Project**: Unity project that contains the main application

**Content Builder Project**: Unity project that organises cast information and export it as a transferable Unity package

**ADF**: Area description file that stores real world space information

**Cast Position File**: A XML file that stores the position of the cast in real world

# Required Software
## Develop Machine
- Unity 5.5.2f1 (with android building environment)
- Android Stuido

## Google Tango
- Tango Explorer
- ADF Manager


# Instructions

## Create new map

### 1. Space scanning

Open Tango Explorer on Google Tango.

Tap on `LEARN`

Walk around the space until `Area Recognized' is visible for most of the places

Save the ADF

### 2. Add casts' virtual markers

Open Plastar with `Developer Mode' ticked

Select the ADF you just saved and Tap on `START`

Tap to place a virtual marker, you will see a red spinning marker appear on the screen

Once finish placing all the markers, Tap on `SAVE`

## Export an existing map

### 1. Export ADF

Open ADF Manager

Select the ADF

Tap On `Export`

The ADF file will be exported to the root sdcard diectory `/sdcard0`

### 2. (Optional) Export Cast position file
Cast positon file is at following directory `/android/plastar.projecttango.com/files/{adf-name}.xml`


## Import an existing map

### 1. Import ADF

Copy the ADF file into Tango directory `/sdcard0`

Open ADF Manager

Tap On `IMPORT`

In the pop-up textbox, append the name of the ADF file

Tap On 'OK' and restart the application, you will see the imported ADF in the list.


### 2. (Optional) Transfer cast position from one Tango to the other
Copy the Cast position file to following address: `/android/plastar.projecttango.com/files/{adf-name}.xml`

## Add new cast

### 1. Prepare cast content

Organize the cast information into the suggest format

Copy the folder to `Resource` folder in Content Builder Project

Open Content Builder Project and Run the project

### 2. Export content as Unity Package

In Project Tab, find `Marker\marker.prefab`

Right click and select `Export to UnityPackage`

### 3. Import Package to the main project

`Asset` -> `Import Pakcage` -> `Custom Package`

### 4. Adjustments and Review

Adjust size of the cast model in Scene Window

### 4. Build new APK

`File` -> `Build Settings`

`Build`

### 5. Add to new cast to map

Open Plastar with `Developer Mode' ticked

Select the target ADF and Tap on `START`

Tap to place additional virtual marker, you will see a red spinning marker appear on the screen

Once finish placing all the markers, Tap on `SAVE`

## Remove cast

### 1. Remove cast from main project

Open Main Project, Delete `Marker{id}` GameObject from Hierarchy

### 2. Build new APK

`File` -> `Build Settings`

`Build`

### 3. Delete cast from map

Open Cast Position File, remote the cast entry

## Edit cast

### 1. Edit cast in main project

Open Main Project, Edit `Marker{id}` GameObject in Hierarchy

### 2. Build new APK

`File` -> `Build Settings`

`Build`


