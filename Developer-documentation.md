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

The BGP can be configured via some confiuration files to adapt to the specific use cases.
1. The **.env file** contains the environment variables that are injected in each docker container.
2. The **config.json file** is used to customize the UI layout, like charts, languages, application title, logo and description and more.
3. The **crontab file** is used to schedule specific jobs.

### .env file




