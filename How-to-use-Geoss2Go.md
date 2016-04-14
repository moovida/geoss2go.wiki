<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Installation](#installation)
- [Create a new profile](#create-a-new-profile)
	- [Delete a Profile](#delete-a-profile)
	- [Styling the Profile](#styling-the-profile)
	- [Adding data to the profile](#adding-data-to-the-profile)
		- [Profile info](#profile-info)
		- [Basemaps](#basemaps)
		- [Spatialite Databases](#spatialite-databases)
		- [Forms](#forms)
		- [Project](#project)

<!-- /TOC -->

# Installation

**Geoss2Go** can be simply installed [from google play](https://play.google.com/store/apps/details?id=com.hydrologis.geoss2go).

If one doesn't have access to google play, an APK binary ready for installation can be downloaded from [the github releases page](https://github.com/moovida/geoss2go/releases/tag/version_1.0.0).


# Create a new profile

Once launched, **Geoss2Go** will present the following view:

![Main View](images/01_main_view.png)

To create a new profile we can simply push the red button on the upper
right part of the view.

Once pushed, the main profile info dialog will pop-up. There the user can
insert a profile name and some description about the profile:

![Name dialog](images/02_name_dialog.png)

Once ok is pushed, the empty profile is created:

![New Profile](images/03_new_profile.png)

The profile's cardview gives information about its content, listing the
number of basemaps, spatialite databases and forms.


## Delete a Profile

Through the trashcan option it is possible to delete any loaded profile.

The user will be prompted to make sure profiles are not removed out of error:

![Delete Profile](images/04_delete_profile.png)


## Styling the Profile

Geoss2Go allows for a very simple styling. It is possible to apply a color
to the profile cardview, in order to have a better visual feedback (colors
are often useful to define categories).

Also the color plays and important role during the interaction with
geopaparazzi.

By selecting the color palette button, the color selection dialog will pop-up:

![Color Dialog](images/05_color_dialog.png)

Once pushed the ok button, the profile cardview will appear colored:

![Colored Profile](images/06_colored_profile.png)

## Adding data to the profile

To add data to a profile, the user needs to push the settings icon (the
upper right icon of the cardview).

The view the opens is divided in different tabs, namely:

* PROFILE INFO
* BASEMAPS
* SPATIALITE DATABASES
* FORMS
* PROJECT

Let's have a look at each of these.

### Profile info

In this tab the main information about the profile are visualized:

* name
* description
* creation date

Name and description can also be modified from this view, while the creation
date is readonly.

From this tab it is also possible to activate the profile through the switch
at the bottom of the view.

![Profile Info Tab](images/07_profile_info_tab.png)

Since only one profile can be active at a time, the activation of a profile
automatically disables the previous active profile, if there had been one.

Once a profile is active, in the main view it is marked with two red lines
in the top and bottom part:

![Activated Profile](images/08_active_profile.png)

### Basemaps

The **Basemaps** tab gives the possibility to add raster background maps to
the configuration. Currently supported extensions are:

* **map**: mapsforge maps
* **mbtiles**
* **sqlite**: sqlite databases containing rasterlite2 data
* **mapurl**: mapurl files that can contain configurations for local or
  online service (tms or wms)

Through the plus button on the top right part of the view it is possible to
browse the device's filesystem and select the resources to add.

![Basemaps](images/09_basemaps.png)

### Spatialite Databases

The **Spatialite Databases** tab gives the possibility to add vector
databases to the configuration.

The database has to be a valid spatialite database with the extension sqlite.

Through the plus button on the top right part of the view it is possible to
browse the device's filesystem and select the resources to add.

![Spatialite Databases](images/10_spatialitedbs.png)

### Forms

The forms tab gives the possibility to add a json file of forms definitions to
use in the profile.

Once the file is added (through the upper right plus button), basic
information and the names of the forms contained in the file are shown:

![Forms](images/11_forms.png)

### Project

It is also possible to bind a profile to a single project database. This
happens only in the case in which the user selects a geopaparazzi database
in this tab. In that case, as we will see later, from within geopaparazzi
it will no longer be possible to open an existing project or create a new one.

![Project](images/12_project.png)
