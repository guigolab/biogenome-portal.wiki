# Developers documentation
***

index
* Requirements
* Configuration
  * .env file
  * config.json file
  * crontab file
* Running the application

## Requirements

To launch this application locally you must have docker-compose installed!

Follow this instructions to install it: <a href="https://docs.docker.com/compose/install/">install docker-compose</a>

## Configuration

The BGP can be configured via some configuration files to adapt to the specific use cases.
1. The **.env file** contains the environment variables that are injected in each docker container.
2. The **config.json file** is used to customize the UI layout, like charts, languages, application title, logo and description and more.
3. The **crontab file** is used to schedule specific jobs.

### .env file 

#### Database environment variables

- DB_NAME=db  --> this is the name of the database
- DB_USER=user --> this is the name of the database admin user*
- DB_PASS=password --> this is the password of the database admin user*
- DB_DEV_HOST or DB_PROD_HOST=biogenome-devdb --> this is the name of the database container (host)
- DB_PORT=27017
- MONGO_INITDB_ROOT_USERNAME=root
- MONGO_INITDB_ROOT_PASSWORD=root
- MONGO_INITDB_DATABASE=admin
- MONGODB_DATA_DIR=/var/lib/mongodb-data
- MONDODB_LOG_DIR=/dev/null

**When first launched the app will create a User with the same credentials as the user of the database (**DB_USER** and **DB_PASS**), this user will be able to log in into the Content Management System (UI) or via API to manage all the data as creating/deleting/updating users, organisms etc.**

#### Back-end environment variables

- APP_NAME=BioGenomePortal
- API_PORT=80
- API_HOST=biogenome_server
- PROCESSES=4
- THREADS=2
- JWT_SECRET_KEY=secret_restKey --> key used to encrypt the JWT token of the admin area

#### Front-end environment variables
- PROXY_HOST=biogenome_nginx
- CESIUM_TOKEN=***** --> the token needed to use the Cesium 3D world map, to generate a token go to: https://cesium.com/ion/tokens
- ROOT_NODE=2759 --> the NCBI taxonomic identifier of the root node

#### Cronjob environment variables
- PROJECT_ACCESSION=PRJNA533106 --> the INSDC bioproject accession of the root bioproject that will be used to start tracking the submission progress of it via cronjobs.
- PROJECTS= --> the list of project which name is present in the project name field of the published biosample metadata (EBI BioSamples), it must be composed by comma separated list of project names: ex: ERGA,VGP,DTOL,CBP


### config.json file
This file is used to configure the UI layout and it comes with some default configurations.

#### navBar

This object is used to customize the app logo and any URL that can redirect to other web page.
The logo image must be saved in **/src/assets** folder.
For example if your image is called my-image.jpg and your external website is my-website.com it:

`  "navBar": {`
    `"logoName": "my-image.png",`
    `"url": "https://my-website.com"`
  `}`

#### appInfo
This object is used to configure the title and description of the BGP's instance with the languages available. To add a new language you must use the language code (SEE languages below) as the key value

`  "appInfo": {
    "title": "BioGenome Portal Community Edition",
    "gb": {
      "description": "This portal tracks the progress of the Earth Biogenome Project (EBP) and its affiliated projects, giving the biodiversity community the opportunity to share photos, vernacular names, and gene annotations of sequenced species"
    },
    "es-ct": {
      "description": "Aquest portal segueix el progrés del projecte del biogenoma de la Terra (EBP) i els seus projectes afiliats, donant a la comunitat de biodiversitat l'oportunitat de compartir fotos, noms vernacles i anotacions genètiques d'espècies seqüenciades"
    }
  },`

#### languages
The languages currently supported are catalan and english. If you want to add another language you must first create a JSON file with the translations of your language in biogenome-client/src/i18n/locales. The created json file name must be the same of the flag-icons/css/flag-icons.css to have it displayed in the language dropdown of the navbar.

`  "languages": [
    {
      "code": "gb",
      "name": "english"
    },
    {
      "code": "es-ct",
      "name": "catalan"
    }
  ],
`
#### wiki
Links to the wikipedia used in some components:

`  "wiki": {
    "gb": "https://en.m.wikipedia.org/wiki",
    "es-ct": "https://ca.m.wikipedia.org/wiki"
  },`

again to add another language you must use the correct code contained in flag-icons/css/flag-icons.css, this code must also be the same as the json file.

#### showCountries

Whether to show the country flag where the species has been collected in the species list of the UI.

`  "showCountries":true
`

#### navigationRoutes

Which routes to display in the navigation sidebar.

`  "navigationRoutes": [
    {
      "name": "dashboard",
      "displayName": "menu.dashboard",
      "meta": {
        "icon": "vuestic-iconset-dashboard"
      }
    },
    {
      "name": "taxons",
      "displayName": "menu.taxons",
      "meta": {
        "icon": "fa-circle-nodes"
      }
    },
    {
      "name": "organisms",
      "displayName": "menu.organisms",
      "meta": {
        "icon": "fa-paw",
        "name": "organisms"
      }
    },
    {
      "name": "assemblies",
      "displayName": "menu.assemblies",
      "meta": {
        "icon": "fa-dna",
        "name": "assemblies"
      }
    },
    {
      "name": "annotations",
      "displayName": "menu.annotations",
      "meta": {
        "icon": "fa-bars-progress",
        "name": "annotations"
      }
    },
    {
      "name": "experiments",
      "displayName": "menu.experiments",
      "meta": {
        "icon": "fa-file-lines",
        "name": "experiments"
      }
    },
    {
      "name": "samples",
      "displayName": "menu.samples",
      "meta": {
        "icon": "fa-vial"
      },
      "children": [
        {
          "name": "biosamples",
          "displayName": "menu.biosamples",
          "meta": {
            "name": "biosamples"
          }
        },
        {
          "name": "local_samples",
          "displayName": "menu.localSamples",
          "meta": {
            "name": "local_samples"
          }
        }
      ]
    },
    {
      "name": "taxonomy-explorer",
      "displayName": "menu.taxonExplorer",
      "meta": {
        "icon": "travel_explore",
        "name": "taxonomy-explorer"
      }
    },
    {
      "name": "status",
      "displayName": "menu.sequencingStatus",
      "meta": {
        "icon": "fa-list-check",
        "name": "status"
      }
    },
    {
      "name": "2d-map",
      "displayName": "menu.organismsMap",
      "meta": {
        "icon": "fa-map"
      }
    },
    {
      "name": "3d-map",
      "displayName": "menu.3Dmaps",
      "meta": {
        "icon": "public"
      },
      "disabled": true,
      "children": [
        {
          "name": "countries-map",
          "displayName": "menu.countriesMap"
        },
        {
          "name": "organisms-map",
          "displayName": "menu.organismsMap"
        }
      ]
    },
    {
      "name": "forms",
      "displayName": "menu.forms",
      "meta": {
        "icon": "vuestic-iconset-forms"
      },
      "disabled": true,
      "children": [
        {
          "name": "crud-table",
          "displayName": "menu.adminArea"
        },
        {
          "name": "insdc-forms",
          "displayName": "menu.insdcForms"
        },
        {
          "name": "organism-form",
          "displayName": "menu.organismForm"
        },
        {
          "name": "spreadsheet-upload",
          "displayName": "menu.importLocalSamples"
        }
      ]
    }
  ]`
The display name value is took from the json locale languages.

#### modelInfoBlock
The modelInfoBlock is used to configure the charts of each model, such as assemblies, biosamples, local samples, etc.
The InfoBlock interface is the following:
`{
  field: string,
  model: string,
  title: string,
  label: string,
  type: 'pie' | 'dateline' | 'contribution' | 'list' | 'habitat'
  color: string
  class: string
}`
* field: which field to query, can also be nested (for example metadata.my_nested_field)
* model: which model to query, available models are: 
`   'assemblies':Assembly,
    'annotations':GenomeAnnotation,
    'biosamples':BioSample,
    'local_samples':LocalSample,
    'experiments':Experiment,
    'organisms':Organism,
    'taxons':TaxonNode`
* type: the type of chart to be used
* class: the flex class to be used

Usage example:
`
  "assemblyInfoBlock": [
    {
      "type": "pie",
      "model": "assemblies",
      "field": "metadata.assembly_level",
      "title": "assemblyList.charts.pieChart.title",
      "label": "assemblyList.charts.pieChart.title",
      "color": "#2c82e0",
      "class": "flex lg3 md3 sm12 xs12"
    },
    {
      "type": "dateline",
      "model": "assemblies",
      "field": "metadata.submission_date",
      "title": "assemblyList.charts.dateLineChart.title",
      "label": "assemblyList.charts.dateLineChart.label",
      "color": "#2c82e0",
      "class": "flex lg6 md6 sm12 xs12"
    },
    {
      "type": "contribution",
      "model": "assemblies",
      "field": "metadata.submitter",
      "title": "assemblyList.charts.contributorList.title",
      "label": "assemblyList.charts.contributorList.title",
      "color": "#2c82e0",
      "class": "flex lg3 md3 sm12 xs12"
    }
  ],
`
here you can see how the title and label point again to values contained in the JSON locale.


#### modelSelectedMetadata
Select which metadata you want to highlight.
Usage example:
`  "assemblySelectedMetadata": [
    {
      "key": "contig_n50",
      "label": "assemblyDetails.contigN50",
      "color": "danger"
    },
    {
      "key": "estimated_size",
      "label": "assemblyDetails.genomeSize",
      "color": "info"
    },
    {
      "key": "assembly_level",
      "label": "assemblyDetails.assemblyLevel",
      "color": "secondary"
    },
    {
      "key": "submitter",
      "label": "assemblyDetails.submitter",
      "color": "warning"
    },
    {
      "key": "submission_date",
      "label": "assemblyDetails.submissionDate",
      "color": "success"
    }
  ]`

### crontab file
This file is used to trigger jobs into the API at specific timepoints.
The currently available jobs **models** are (**server/rest/cronjob/cronjobs_controller.py**):

* get_biosamples_derived_from
* get_biosamples_parents
* get_experiments
* import_assemblies
* update_countries
* import_biosamples
* update_sample_locations
* get_samples_collection_date
* add_blob_link
* remove_orphan_local_samples
* create_biosample_coordinates
* create_local_sample_coordinates

crontab usage example:

`* * * * * python /trigger_cronjob.py get_biosamples_derived_from`

`* * * * * python /trigger_cronjob.py get_biosamples_parents`

`* * * * * python /trigger_cronjob.py get_experiments`

`* * * * * python /trigger_cronjob.py import_assemblies`

`* * * * * python /trigger_cronjob.py update_countries`

`* * * * * python /trigger_cronjob.py update_sample_locations`

`* * * * * python /trigger_cronjob.py get_samples_collection_date`

`* * * * * python /trigger_cronjob.py import_biosamples`


### GoaT template

The application contains a GoaT template in the root directory, for more information about the template format read [these instructions](https://docs.google.com/document/d/1v07sLdzDiWF5Pge4hYUd67wQ-dXTWK7EMRTp0i0vlD8/edit#heading=h.r98o47b47e3u)


### API CRUD operations

How to create a cookie session via python requests:
`
import requests
bgp_url = 'https://bgp.instance.com/api'



def login():
    session = requests.Session()
    login_data = {"name": <user-name>,"password":<password> }
    response = session.post(f"{bgp_url}/login", data=login_data)
    if response.status_code != 200:
        print('LOGIN ERROR')
        return
    return session.cookies.get_dict()


cookies = login()
crsf = cookies['csrf_access_token']
headers = {"X-CSRF-TOKEN":crsf}

resp = requests.post(f"{bgp_url}/<model>,headers=headers,cookies=cookies)
`

Take a look at the /server/rest and search for all the endpoints with @jwt_required() in your favorite IDE