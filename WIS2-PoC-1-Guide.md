# WIS2-PoC-1 Guide

## Introduction

The WIS2-PoC-1 system was designed in order to provide a flexible and modular architecture that will allow:
- Discovery of weather data from commercial search engines
- Advanced search capabilities from a centralized hub
- Instanteneous dissemination of weather data update notifications, or even the data itself
- Ease of use and ease of integration between system components
- Utilization of up-to-date, proven technology to replace costly existing infrastructure

## System Components

In its current form, the system is composed of the following modules/sub-systems:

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
System Title           | Name of the AWISC that will index this LDSH for search
System ID              | Unique ID of the LDSH
Contact Email          | The LDSH operator's email
Copyright              | Copyright information, if any
Footer Text            | The text which will be displayed at the page footer
Home page welcome text | The text which will be displayed at the welcome page

<img src="img/ldsh-settings.png" width="800" />