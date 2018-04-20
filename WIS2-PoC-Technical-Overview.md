# Introduction

This document provides a high-level technical overview of the WIS2 Proof of Concept project.

# System Overview

In its current form, the system is composed of the following components:

Application    | Description
---------------|------------------------------------------------------
LDSH Britannia | A Local Data Sharing Hub instance for "Britannia"
LDSH Gaul      | A Local Data Sharing Hub instance for "Gaul"
RDSH           | The Regional Data Sharing Hub application
AWISC          | The Authoritative WIS Catalogue application

The important things to note on the diagram below are the following:
- The LDSH instances have been registered with the RDSH and AWISC applications, in order to be fully functional. 
- When new data is available, the LDSH instances push them to the RDSH, which in turn disseminates them to subscribers.
- AWISC periodically indexes the registered LDSHs for its search results.
- The LDSH instances have been registered with Google, and have their pages crawled and indexed by it peroidically.

<img src="img/architecture-system-overview.png" width="1024" />

Regardless of the number of interconnected components, there only exist three distinct flows between them, which will are described in the following sections.

# Weather Data Discovery using AWISC

This section describes the process and technical details of the AWISC-based weather data discovery.

<img src="img/architecture-ldsh-awisc.png" width="1024" />

## 1. Pre-requisites

 \# | Action              | Components Used
----|---------------------|----------------
1   | The `LDSH Operator` has created a number of datasets on his system. | [LDSH UI](##LDSH-UI), [LDSH Server](##LDSH-Server), [MySQL Database](##MySQL-Database)

## 2. LDSH Registration

In order for an LDSH to become searchable by the AWISC, it must first be registered.

 \# | Action              | Components Used
----|---------------------|----------------
1   | The `LDSH Operator` contacts the `AWISC Operator` by email and requests registration of his LDSH on the AWISC. |
2   | The `AWISC Operator` adds the LDSH on his system, and replies to the `LDSH Operator` with the necessary information. | [AWISC UI](##AWISC-UI), [AWISC Server](##AWISC-Server), [MySQL Database](##MySQL-Database)
3   | The `LDSH Operator` enters the information provided by the `AWISC Operator` in his system, and successfully registers his LDSH with the AWISC. | [LDSH UI](##LDSH-UI), [LDSH Server](##LDSH-Server), [MySQL Database](##MySQL-Database)

## 3. LDSH Indexing

A daemon thread executed every 15 minutes on the `AWISC Server`, and is responsible for re-indexing all registered LDSHs. Nevertheless, the `AWISC Operator` may manually re-index any registered LDSH, by using the `AWISC UI`.

Indexing is perfromed by the `AWISC Server` calling a `REST service endpoint` on the `LDSH Server`, and then processing the response and storing it into the `Elasticsearch Engine`.

 \# | Action              | Components Used
----|---------------------|----------------
.   | Automated indexing of the LDSH. | [AWISC Server](##AWISC-Server), [LDSH Server](##LDSH-Server), [Elasticsearch Engine](##Elasticsearch-Engine), [MySQL Database](##MySQL-Database)
.   | Manual indexing of the LDSH. | [AWISC UI](##AWISC-UI), [AWISC Server](##AWISC-Server), [LDSH Server](##LDSH-Server), [Elasticsearch Engine](##Elasticsearch-Engine), [MySQL Database](##MySQL-Database)

## 4. Searching Using AWISC

Once the LDSH has been indexed, an `AWISC User` may use the `Simple` or `Advanced` search features of the `AWISC UI` front-end, to find weather datasets.

 \# | Action              | Components Used
----|---------------------|----------------
1   | Search using the `AWISC-UI`. | [AWISC UI](##AWISC-UI), [AWISC Server](##AWISC-Server), [Elasticsearch Engine](##Elasticsearch-Engine)

# Weather Data Discovery using Google

This section describes the process and technical details of the Google-based weather data discovery.

<img src="img/architecture-ldsh-google.png" width="1024" />

## 1. Pre-requisites

 \# | Action              | Components Used
----|---------------------|----------------
1   | The `LDSH Operator` has created a number of datasets on his system. | [LDSH UI](##LDSH-UI), [LDSH Server](##LDSH-Server), [MySQL Database](##MySQL-Database)

## 2. LDSH Registration and Indexing

In order for an LDSH to become searchable by Google, it must first be registered.

 \# | Action              | Components Used
----|---------------------|----------------
1   | The `LDSH Operator` must register with Google as a `Webmaster` and add the LDSH installation as a "property" in his "Google Search Console" account. Using its own algorithms, Google will eventually begin crawling and indexing the LDSH pages. | [LDSH Server](##LDSH-Server), Google

## 3. Searching Using Google

Once the LDSH has been indexed by Google, a `User` may use the `Google UI`, in order to find weather datasets.

 \# | Action              | Components Used
----|---------------------|----------------
1   | Search using Google. | 


# Weather Data Dissemination

This section describes the process and technical details of the weather data dissemination.

<img src="img/architecture-ldsh-rdsh.png" width="1024" />

## 1. Pre-requisites

 \# | Action              | Components Used
----|---------------------|----------------
1   | The `LDSH Operator` has created a number of datasets on his system. | [LDSH UI](##LDSH-UI), [LDSH Server](##LDSH-Server), [MySQL Database](##MySQL-Database)
2   | The `LDSH Operator` has selected some form of `RDSH Dissemination` for a dataset. | [LDSH UI](##LDSH-UI), [LDSH Server](##LDSH-Server), [MySQL Database](##MySQL-Database)

## 2. LDSH Registration

In order for an LDSH to diseseminate weather data (or notifications) using the RDSH, it must first be registered.

 \# | Action              | Components Used
----|---------------------|----------------
1   | The `LDSH Operator` contacts the `RDSH Operator` by email and requests registration of his LDSH on the RDSH. |
2   | The `RDSH Operator` adds the LDSH on his system, and replies to the `LDSH Operator` with the necessary information. | [RDSH UI](##RDSH-UI), [RDSH Server](##RDSH-Server), [MySQL Database](##MySQL-Database)
3   | The `LDSH Operator` enters the information provided by the `RDSH Operator` in his system, and successfully registers his LDSH with the RDSH. | [LDSH UI](##LDSH-UI), [LDSH Server](##LDSH-Server), [MySQL Database](##MySQL-Database)

## 3. Data Dissemination

Once the LDSH has been registered, the `LDSH Operator` may provide weather data for dissemination. The provided data filename must have the same "prefix" as the one declared when the dataset was created/edited.


 \# | Action              | Components Used
----|---------------------|----------------
1   | The `LDSH Operator` uploads a dataset file to the `FTP Server` declared in the `LDSH Server` deployment script. | [FTP Server](##FTP-Server)
2   | The `LDSH Server` (which polls the `FTP Server` at regular interals) detects the new dataset. It then calls a `REST service endpoint` on the `RDSH Server` and transfers the file there for dissemination. | [FTP Server](##FTP-Server), [LDSH Server](##LDSH-Server), [RDSH Server](##RDSH-Server), [MySQL Database](##MySQL-Database)
3   | The `RDSH Server` receives the request for dissemination, and forwards it to the `Mosquitto MQTT Broker`, creating an MQTT topic on-the-fly. | [RDSH Server](##RDSH-Server), [Mosquitto MQTT Broker](##Mosquitto-MQTT-Broker), [MySQL Database](##MySQL-Database)
4   | The registered `MQTT Clients` receive the weather data (or notification). | [Mosquitto MQTT Broker](##Mosquitto-MQTT-Broker), MQTT Client



# Technology Reference



## MySQL Database

## Elasticsearch Engine

## FTP Server

## Mosquitto MQTT Broker

## LDSH UI

## LDSH Server

## RDSH UI

## RDSH Server

## AWISC UI

## AWISC Server