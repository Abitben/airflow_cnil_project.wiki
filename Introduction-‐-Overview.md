# Data Protection Dashboard

## Intro

While I was a Data Privacy expert, I was lacking of an general overview of the French and European supervisory authorities on Data Protection activities. A few friends, who are still jurists in this scope of activity, asked me to develop a impactful tool that is easy to use to monitor. This dashboard, which is supplied with French supervisory authority (CNIL) Datasets and other scrapping techniques for European Authorities, could led teams to prioritize tasks that are subject either of many sanctions, either fines with a significant amount.

The final dashboard is accessible at this address: [Data Privacy Dashboard](https://lookerstudio.google.com/reporting/4e789a26-5fff-4ce2-8b63-03b8bc5d371f/page/p_k856hmgqgd)

## Stack Overview

This project is running the following stack :
* Container : Docker compose
* Orchestrating : Airflow (Astro)
* Extraction : Python with API calls (requests library) and beautiful soup for scrapping
* Ingestion : Python with Google Cloud Storage and Google Bigquery
* Transformation : dbt Core with BigQuery
* Visualisation : Looker Studio 
 

![Overview](https://github.com/Abitben/airflow_cnil_project/blob/master/documentation/images/Drawing%202024-09-06%2016.20.52.excalidraw%201.png)

## How to run this project

This project runs with Astronomer's version of Airflow, which includes easy libraries and tutorials to integrate dbt inside Airflow.

To run the Docker File, you must:
1. install Astro CLI on your local machine (require also Homebrew and Docker to be installed :[Astro CLI documentation](https://www.astronomer.io/docs/astro/cli/overview) ) 
2. clone this repository on your machine
3. go to the location of your clone
4. run `astro dev start`
5. log into Airflow UI




