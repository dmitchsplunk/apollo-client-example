# apollo-client-example

This example is based off of https://www.apollographql.com/docs/react/get-started. 

## Prerequisites

A recent version of Node.js and NPM are required. These specific versions were used for testing: 

* node.js v24.11.0
* npm v11.6.1

## Install Dependencies

``` bash
npm install @apollo/client graphql rxjs
npm install -D vite @vitejs/plugin-react
npm install react react-dom 
npm install @opentelemetry/api
```

## Add RUM MetricSets

In Splunk Observability Cloud, add new RUM MetricSets for the following tags: 

* `graphql.operation.name`
* `graphql.operation.type`
* `graphql.endpoint`

## Configure RUM Settings

Edit the [index.html](./index.html) page and add your realm, RUM access token, 
application name, and environment name: 

````
        SplunkRum.init({
            realm: "your_realm",
            rumAccessToken: "your_access_token",
            applicationName: "your_app_name",
            deploymentEnvironment: "your_environment_name",
        });
````

## Run the Application 

``` bash
npm run dev
```

Access the application by pointing your browser to `http://localhost:5173/`. 
