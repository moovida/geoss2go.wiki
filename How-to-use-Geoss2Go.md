<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Installation](#installation)
- [Create a new profile](#create-a-new-profile)
	- [Delete a Profile](#delete-a-profile)
	- [Styling the Profile](#styling-the-profile)
	- [Adding data to the profile](#adding-data-to-the-profile)
		- [Profile info](#profile-info)
		- [Basemaps](#basemaps)
			- [Importing Basemaps from WMS](#importing-basemaps-from-wms)
		- [Spatialite Databases](#spatialite-databases)
		- [Forms](#forms)
		- [Project](#project)
- [Import and Export profiles](#import-and-export-profiles)
	- [Export](#export)
	- [Import](#import)
- [Try it out with a demo project](#try-it-out-with-a-demo-project)
	- [Demo Bolzano](#demo-bolzano)
		- [Demo Bolzano in Geopaparazzi](#demo-bolzano-in-geopaparazzi)
	- [Demo Vienna](#demo-vienna)
		- [Demo Vienna in Geopaparazzi](#demo-vienna-in-geopaparazzi)
- [Conclusions](#conclusions)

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

#### Importing Basemaps from WMS

It is possible to import mapurl definitions directly from WMS
GetCapabilities url.

To do so:

* first copy the WMS url to the device clipboard  
* push the **ADD WMS** button on the right side of the action
* a dialog will open. Paste the url into the text field

  ![Add WMS](images/13_wms1.png)
* push the refresh button at the left of the text field to
  retrieve the available layers

  ![Select WMS Layer](images/14_wms2.png)
* select the desired layer and push ok. The mapurl file
  will be created and added directly to the list of basemaps

  ![Added WMS Layer](images/15_wms3.png)

For the above example the [WMS of the Province of Bolzano](http://sdi.provincia.bz.it/geoserver/inspire/wms?service=wms&version=1.1.1&request=GetCapabilities) has been used as example.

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

# Import and Export profiles

It is possible to import and export profile definitions. In the main view
from the context menu in the actionbar, the two entries related to import
and export have to be used.

## Export

When pushing the **Export Profiles** menu entry, the profiles definitions
are exported into a fixed file in the path:

```
/SDCARD_PATH/geoss2go/profiles_config.json
```

## Import

When pushing the **Import Profiles** menu entry, the profiles definitions
are imported from the fixed file in the path:

```
/SDCARD_PATH/geoss2go/profiles_config.json
```

The imported profiles are added to the profiles already present in the app.

In order to support sharing of data and profile configurations, the path
of the data contained in the imported files are adapted to the sdcard path
of the current device. This way relative paths in the sdcard are maintained
and datasets can be loaded.

We will see this in the demo set showcase. In that case you download and
import data that someone else prepared, but they will work in your
device, even if the paths of the data refer to a different sdcard path.

# Try it out with a demo project

To give you a better understanding about the possibilities of geoss2go,
we prepared a demo profiles set for you.

Before starting with this make sure you have both [geopaparazzi](https://play.google.com/store/apps/details?id=eu.hydrologis.geopaparazzi) and [geoss2go](https://play.google.com/store/apps/details?id=com.hydrologis.geoss2go).

To go on it is mandatory that you run each app at least once.

Then download the [profiles_config.json](demo_dataset/profiles_config.json) file and save it inside the
```/SDCARD_PATH/geoss2go``` folder.

Download the [demo dataset zip](demo_dataset/geoss2go_demo.zip) and extract it on your device's sdcard.

Once these steps were completed, inside the sdcard you should find, beyond
others, the following structure:

```
sdcard
   |
   |-- geoss2go
   |        `-- profiles_config.json
   |-- geoss2go_demo
   |        |-- vienna
   |        `-- bolzano
```

If the above structure has been successfully created on your device, you are
ready to import the demo profiles configuration.

Launch geoss2go and from the main view context menu select the **Import
Profiles** entry.

![Import Menu](images/16_demo_1.png)

Once run, the demo projects should have been instantly added to your
main view:

![Demo Imported](images/17_demo_imported.png)

## Demo Bolzano

Let's have a look at the **demo bolzano** profile. It is actived already.

In the basemaps tab we find several layers coming from online mapping
services:

![Demo Basemaps](images/18_demo_basemaps.png)

In the spatialite databases tab one database is present:

![Demo Spatialite](images/19_demo_spatialite.png)

The profile has also been personalized with a specific set of forms for
the survey:

![Demo Forms](images/20_demo_forms.png)

From the info available we know that there will be 3 different forms
available in this profile:

* Generalita' evento
* Scheda danni
* Colata detritica

No project file has been defined in the **PROJECT** tab, which means that
with this profile, we can use any project we want and also create new projects.

### Demo Bolzano in Geopaparazzi

So what happens once we launch geopaparazzi? Well, apparently nothing:

![Demo BZ geopaparazzi](images/21_demo_gp1.png)

But the devil is in the details and as we recall, the profile defined
3 things:

* basemaps
* spatialite database
* forms

So let's have a look at the available tile sources. They are available
through the first icon in the actionbar:

![Tiles Button](images/22_tiles_button.png)

As one can see in the image below, the only available data sources
are the ones defined in the profile.

![Tiles](images/23_tiles.png)

Usually Geopaparazzi has an **add datasource button** in this view. But when a profile is active, only those datasets can be used. No other dataset can be added or removed.

Well, once I select for example the source **OI.ORTHOIMAGECOVERAGE.2011**
and go to the mapview, I will be presented with the following nice map:

![Ortophoto](images/24_orthobz.jpg)

In background the aerial imagery is visible, which was expected. But what
are those overlays?

Obviously the spatialite database! To have a look at it, we can access the
context menu button and then select **Spatialite data list** from the
menu.

Again we will be presented with a blue view, where the blue reminds the user
about the fact that a certain profile is being applied.

The spatialite view shows one database with 4 tables, which are the ones
visible in the map.

![Spatialite](images/25_spatialites.png)

As for the basemaps, also here it is not possible to add or remove tables and
databases.

Last but not least, also the forms have been personalized by the active
profile.

If we try to add a new form based note from the mapview using the
add note button:

![Add Note](images/26_addnote.png)

The add note view will also appear personalized with blue background. And the
available froms will be the ones defined in the profile:

![Notes](images/27_notes.png)

If we open a form, the usual form layout will be presented:

![Form](images/28_form.png)

## Demo Vienna

Let's have a look at the demo of Vienna dataset. To do so you need to open
geoss2go again and activate the right profile.

By now you should be able to do that and the result should look like:

![Vienna Active](images/29_vienna_active.png)

Have a look at what is inside this profile. You might note, beyond other
things that **no form** has been defined, but a **project has been** added.

Let's have a look what that means inside Geopaparazzi.

### Demo Vienna in Geopaparazzi

Since the demo vienna profile had defined a fix project, Geopaparazzi
needs to tell that the user once it opens. It does so by placing
in background the color of the profile:

![Vienna Geopaparazzi](images/30_demo_gp2.png)

Exactly the same as for the Bolzano demo, the basemaps view only
presents the sources defined in the profile:

![Vienna Tiles](images/31_tiles.png)

And if we select the ortophoto, we will see the following in the map view:

![Vienna Orto](images/32_vienna_orto.jpg)

Again, as for the Bolzano demo, a whole pile of vectorlayers are available
from the profile definition. Since the Vienna demo has been though of as
a sightseeing profile, data as museums, bikeways, campings and even the
famous Xmas markets are available.

![Vienna Spatialite](images/33_spatialites.png)

# Conclusions

Geoss2Go can be an extremely powerful tool for professionals to **better
organize** their work. But it can also be used to plan vacations (I do it),
to keep data organized in categories, by nation, by project, by whatever
necessary.

Together with Geopaparazzi it gives the possibility to **standardize
the layout of surveys for teams** in a simple and effective way. **Installing
datasets and survey forms** has never been that simple (remember the
demo profiles import?).

We hope you will enjoy this app as much as we are already...
