# WIS2-PoC-1 User Guide

## Introduction

The WIS2-PoC-1 system was designed in order to provide a flexible and modular architecture that will allow:
- Discovery of weather data from commercial search engines
- Advanced search capabilities from a centralized hub
- Instanteneous dissemination of weather data update notifications, or even the data itself
- Ease of use and ease of integration between system components
- Utilization of up-to-date, proven technology to replace costly existing infrastructure

This document walks the reader through the functionality provided by the user interfaces of the system's components, and provides some basic information concerning the overall functionality.

## System Components

In its current form, the system is composed of the following sub-systems:

Application    | URL                                                                                        | Description
---------------|--------------------------------------------------------------------------------------------|------------------------------------------------------
LDSH Britannia | [https://openwis2.eurodyn.com/ldsh-britannia](https://openwis2.eurodyn.com/ldsh-britannia) | A Local Data Sharing Hub instance for "Britannia"
LDSH Gaul      | [https://openwis2.eurodyn.com/ldsh-gaul](https://openwis2.eurodyn.com/ldsh-gaul)           | A Local Data Sharing Hub instance for "Gaul"
RDSH           | [https://openwis2.eurodyn.com/rdsh](https://openwis2.eurodyn.com/rdsh)                     | The Regional Data Sharing Hub application
AWISC          | [https://openwis2.eurodyn.com/awisc](https://openwis2.eurodyn.com/awisc)                   | The Authoritative WIS Catalogue application


### 1. Local Data Sharing Hub (LDSH)

The `LDSH` is a semi-autonomous unit that allows qualified personnel to create datasets, and configure the dissemination of their update notifications and/or data.

> Dissemination
> 
> In order to provide real-time dissemination of notifications and data, it needs to be registered with a `Regional Data Sharing Hub (RDSH)`.

> Search
> 
> In order to allow its datasets to be searched in near-real time, it needs to be registered with an `Authoritative WIS Catalogue (AWISC)`.

#### Home Page

The `Home Page` displays a table with the available datasets, and links to their public pages:

<img src="img/ldsh-home.png" width="800" />

#### Public Dataset Page

Each `Public Dataset Page` is created automatically when a new dataset is created in the LDSH, and displays relevant information such as:
- Location
- Geo-location
- Dataset description
- Period the dataset covers
- License of the data
- Measurements the dataset includes (WMO Codes)
- Data format
- Download link for the latest data
- A URI that may be used to subscribe to updates concerning this dataset
- Date and time of the last data update

<img src="img/ldsh-dataset-public.png" width="800" />

#### Login Page

Clicking the button on the top-right of the header bar will open the `Login Page`, and allow users to provide their credentials and access the members' area:

<img src="img/ldsh-login.png" width="800" />

#### Datasets Page

The `Datasets Page` in the members' area displays the registered datasets of the LDSH, and allows users to:
- Add a new dataset
- Edit a dataset
- Delete a dataset
- View dataset public page

<img src="img/ldsh-datasets.png" width="800" />

#### Dataset Create/Edit Page

The `Datasets Create/Edit Page` allows the user to provide all necessary dataset information, using the follwing tabs.

##### Tab: Dataset Information

General dataset information, period, license, dataset image, measurements, update frequency.

<img src="img/ldsh-dataset-edit-1.png" width="800" />

##### Tab: Location Information

Location and geo-location.

<img src="img/ldsh-dataset-edit-2.png" width="800" />

##### Tab: Dissemination Information

The `Relative URL` is a path intended to assist with better categorization of datasets within the LDSH. The `Filename Prefix` is the prefix of the files containing weather data, which will be uploaded (by FTP) to the LDSH, and later disseminated to subscribers.

These two properties are used in constructing the `Download URL` and `Subscription URI`.

If `RDSH Dissemination` is not checked, the data will only be available as an ad-hoc download through the public page of the dataset. Otherwise, the user can select to only push notifications for data updates to subscribers, or notifications & the data itself.

<img src="img/ldsh-dataset-edit-3.png" width="800" />

##### Tab: Search Engine Metadata

Here the user can provide structured data (in JSON-LD format) in order to assist search engines to better index his LDSH pages.

<img src="img/ldsh-dataset-edit-4.png" width="800" />

#### RDSH Page

This page allows registration of the LDSH with a `Regional Data Sharing Hub (RDSH)`.

Field | Description
------|----------------
Name  | Name of the RDSH that this LDSH will use for dissemination
URL   | Base URL of the RDSH. Will be used for registration. Provided by the RDSH operator
Token | This information will be provided by the RDSH operator

The flow for the successful registration of an LDSH with an RDSH is the following:
1. The LDSH operator contacts the RDSH operator with a request for registration, providing some initial information (such as the LDSH `System ID`, and his contact details) by email.
2. The RDSH operator enters the LDSH data in his system and generates a Token
3. The RDSH operator emails the token and URL to the LDSH operator
4. The LDSH operator enters the information in this form, saves, and then clicks on `Validate & Register`

Once the LDSH is registered with the RDSH, subscription channels for dissemination will be created on-the-fly when information needs to be forwarded to subscribers.

<img src="img/ldsh-rdsh.png" width="800" />

#### AWISC Page

This page allows registration of the LDSH with the `Authoritative WIS Catalogue (AWISC)`.

Field | Description
------|----------------
Name  | Name of the AWISC that will index this LDSH for search
URL   | Base URL of the AWISC. Will be used for registration. Provided by the AWISC operator
Token | This information will be provided by the AWISC operator

The flow for the successful registration of an LDSH with an AWISC is the following:
1. The LDSH operator contacts the AWISC operator with a request for registration, providing some initial information (such as the LDSH `System ID`, and his contact details) by email.
2. The AWISC operator enters the LDSH data in his system and generates a Token
3. The AWISC operator emails the token and URL to the LDSH operator
4. The LDSH operator enters the information in this form, saves, and then clicks on `Validate & Register`

Once the LDSH is registered with the AWISC, it will be regularly indexed, and future AWISC searches will also query its datasets.

<img src="img/ldsh-awisc.png" width="800" />

#### Settings Page

This page allows the LDSH operator to define specific system settings.

Field | Description
-----------------------|----------------
System Title           | Text that will be displayed at the LDSH's page headers
System ID              | Unique ID of the LDSH
Contact Email          | The LDSH operator's email
Copyright              | Copyright information, if any
Footer Text            | The text which will be displayed at the page footer
Home page welcome text | The text which will be displayed at the welcome page

<img src="img/ldsh-settings.png" width="800" />

### 2. Remote Data Sharing Hub (RDSH)

The `RDSH` is an autonomous unit that provides automated dissemination of weather dataset update notifications, and/or data.

> Disseminated Information
> 
> The RDSH does not have own data to disseminate. It only acts as proxy for disseminating information provided by registered `Local Data Sharing Hubs (LDSHs)`.


#### Home Page

The `Home Page` displays a table with the registered LDSHs:

<img src="img/rdsh-home.png" width="800" />

#### Login Page

Clicking the button on the top-right of the header bar will open the `Login Page`, and allow users to provide their credentials and access the members' area:

<img src="img/rdsh-login.png" width="800" />

#### LDSHs Page

The `LDSHs Page` in the members' area displays the registered Local Data Sharing Hubs, and allows users to:
- Register a new LDSH
- Edit a registered LDSH
- Delete a registered LDSH

<img src="img/rdsh-ldshs.png" width="800" />

#### LDSH Create/Edit Page

The `LDSH Create/Edit Page` allows the user to provide the following LDSH information:

Field            | Description
-----------------|----------------
Title            | Name of the LDSH that will be registered
System Id        | Unique ID of the LDSH, provided by its operator
Contact Email    | The email of the LDSH operator
Security Token   | May be auto-generated by clicking on the button next to the field. Should be sent to the LDSH operator

<img src="img/rdsh-ldsh-edit.png" width="800" />

#### Channels Page

The `Channels Page` displays the existing LDSH dissemination channels for the RDSH. From here, the RDSH operator can:
- View the channel information
- Delete the channel
- Open the channel monitoring page (button on the top-right of the header bar)

> Important
>
> Each channel is created on-the-fly when the first data is disseminated for the respective LDSH dataset.
> This means that if the LDSH operator has not uploaded any data, the channel will not appear here, even if the LDSH is properly registered.

<img src="img/rdsh-channels.png" width="800" />

#### View Channel Page

The `View Channel Page` displays information and graphs regarding the specific channel:
- Name of the LDSH
- Name of the dataset
- Name of MQTT topic
- URL that the latest dataset file can be downloaded from (only appears if data already exist)
- Graphs

<img src="img/rdsh-channel-view.png" width="800" />

#### Channel Monitoring Page

The `Channel Monitoring Page` displays information and graphs for all existing channels. From here, the operator can:
- Open the specific channel information page
- Purge the information gathered for the channel

<img src="img/rdsh-channels-monitor.png" width="800" />

#### Settings Page

This page allows the RDSH operator to define specific system settings.

##### Tab: Identification

The `Identification` tab contains general settings for the RDSH.

Field | Description
-----------------------|----------------
System Title           | Text that will be displayed at the RDSH's page headers
Intro header           | Text to be displayed at the home page
Contact Email          | The RDSH operator's email
Copyright              | Copyright information, if any

<img src="img/rdsh-settings-1.png" width="800" />

##### Tab: Message Broker

The `Message Broker` tab contains settings regarding the MQTT dissemination server.

Field | Description
-----------------------|----------------
MQTT Host              | Hostname/IP (including protocol and port) of the MQTT server
MQTT Username          | Username that will be used to connect to the MQTT server
MQTT Password          | Password that will be used to connect to the MQTT server

<img src="img/rdsh-settings-2.png" width="800" />

##### Tab: Authentication

The `Authentication` tab contains settings related to the RDSH web services' authencation.

Field | Description
-----------------------|----------------
JWT Secret             | `Secret` used to encode JWT tokens

<img src="img/rdsh-settings-3.png" width="800" />

### 2. Authoritative WIS Catalogue (AWISC)

The `AWISC` is an autonomous unit that provides weather dataset indexing/search services.

> Search Results
> 
> The AWISC does not have own data to search. Its function is to regularly index datasets provided by registered `Local Data Sharing Hubs (LDSHs)` and to allow users to search that information.


#### Home Page

This is the AWISC `Home Page`:

<img src="img/awisc-home.png" width="800" />

#### Simple Search

When performing a `Simple Search`, AWISC will try to match the search terms througout all the data provided for each dataset, in fields such as:
- Dataset name and description
- Dataset location information
- LDSH information
- WMO Codes

This means that the search for **Wind** will also fetch results for **Wind chill factor**.

<img src="img/awisc-search-simple.png" width="800" />

The search results provide the following information:
- Link (dataset name) to the public page of the dataset on its LDSH.
- Dataset description, location information, file format, and last update date
- LDSH information

#### Advanced Search

When performing an `Advanced Search`, AWISC attempts to **exactly match** the selected WMO Code(s) to the ones declared in the dataset, and allows use of extra search terms to potentially refine the search with other dataset/LDSH information:

<img src="img/awisc-search-advanced.png" width="800" />

As with the Simple Search, the results provide the following information:
- Link (dataset name) to the public page of the dataset on its LDSH.
- Dataset description, location information, file format, and last update date
- LDSH information

#### Login Page

Clicking the button on the top-right of the header bar will open the `Login Page`, and allow users to provide their credentials and access the members' area:

<img src="img/awisc-login.png" width="800" />

#### LDSHs Page

The `LDSHs Page` in the members' area displays the registered Local Data Sharing Hubs, and allows users to:
- Register a new LDSH
- Edit a registered LDSH
- Manually index information of an LDSH

<img src="img/awisc-ldshs.png" width="800" />

#### LDSH Create/Edit Page

The `LDSH Create/Edit Page` allows the user to provide the following LDSH information:

Field                     | Description
--------------------------|----------------
Title                     | Name of the LDSH that will be registered
System Id                 | Unique ID of the LDSH, provided by its operator
Index Service Base URL    | The URL that AWISC will call on that LDSH, in order to retrieve information for indexing. Provided by the LDSH operator
Contact Email             | The email of the LDSH operator
Security Token            | May be auto-generated by clicking on the button next to the field. Should be sent to the LDSH operator

<img src="img/awisc-ldsh-edit.png" width="800" />

#### Settings Page

This page allows the AWISC operator to define specific system settings.

##### Tab: Identification

The `Identification` tab contains general settings for the AWISC.

Field | Description
-----------------------|----------------
System Title           | Text that will be displayed at the AWISC's page headers
Intro header           | Text to be displayed at the home page
Contact Email          | The AWISC operator's email
Copyright              | Copyright information, if any

<img src="img/awisc-settings-1.png" width="800" />

##### Tab: Authentication

The `Authentication` tab contains settings related to the RDSH web services' authencation.

Field | Description
-----------------------|----------------
JWT Secret             | `Secret` used to encode JWT tokens

<img src="img/awisc-settings-2.png" width="800" />
