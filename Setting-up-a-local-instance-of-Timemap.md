This document walks through the steps to set a local instance of Timemap up in development in tandem with a local instance of [datasheet server](https://github.com/forensic-architecture/datasheet-server). The two together constitute and end-to-end infrastructure for serving the data from [this publicly available Google Sheet](https://docs.google.com/spreadsheets/d/1UC7DkCFeUXHfpUxUGruExwFbP4pqVBdJLOKfo6wDDGk). This sheet is designed as a barebones demo that can easily be adapted for more complex visualisations.

This setup reflects the way that we have been using timemap, datasheet server, and Google Sheets internally at [Forensic Architecture](https://www.forensic-architecture.org/). In many investigations, it is useful to be able to visualise information in timemap at every stage of our research, as the density or scarcity of events in the axes of time and space informs how we work. For this reason, the easiest way to set up a server for timemap is by way of a datasheet server that presents data from a Google Sheet.

### Structuring Sheet Data

Take a moment to look over the structure of the data in [the example sheet](https://docs.google.com/spreadsheets/d/1UC7DkCFeUXHfpUxUGruExwFbP4pqVBdJLOKfo6wDDGk). For more information about the structure of individual tabs and cells, hover over the cells with yellow tags in the top right corner and read the comments. note that datasheet server can be used more generally to present data from _any sheet_ as an API. This sheet demonstrates only how to structure a sheet specifically to serve data to a timemap instance.

The way that we set up tabs in a sheet for timemap is by splitting it into two kinds of tabs: **source tabs** and **export tabs**.

* **Source tabs** - Source tabs do not need to be structured in any particular way. They should be designed first and foremost for human/researcher readability and workability.
* **Export tabs** - As their name suggests, export tabs reference the data in source tabs and arrange it accordingly to export to a timemap instance. As a matter of good practice, _we only place referential data in export tabs_. This is done using the Excel-like expressions that Google Sheets offers. See the comments in the [EXPORT_EVENTS](https://docs.google.com/spreadsheets/d/1UC7DkCFeUXHfpUxUGruExwFbP4pqVBdJLOKfo6wDDGk/edit#gid=974355827) tabs for more information.

### Datasheet Server Configuration

To get the data from this sheet to a local timemap instance, we first need to set up a local datasheet server instance. Clone [the code](https://github.com/forensic-architecture/datasheet-server) and install dependencies with the following commands:

```bash
git clone https://github.com/forensic-architecture/datasheet-server
cd datasheet-server
npm install
```

To set up a server to use Google APIs, you'll need an account on the [Google Cloud Platform](https://console.cloud.google.com/home/dashboard). Once you have an account, [create a new project](https://console.cloud.google.com/projectcreate), and [enable the Sheets API](https://console.cloud.google.com/apis/library/sheets.googleapis.com) within it. In the same project, [create a new service account key](https://console.cloud.google.com/apis/credentials).

The downloaded 'credentials.json' will contain information pertaining to your service account key, including the service account email and its private key. Once you have this file, copy [example.config.js](src/example.config.js) to a file named 'config.js' in the same directory, and replace the `email` and `privateKey` fields respectively with the values of the 'client_email' and the 'private_key' fields from the downloaded 'credentials.json` of your service account.

[example.config.js](src/example.config.js) is prepopulated with a set of blueprinters to serve the data from the Example sheet appropriately. You should now be able to run a development instance of datasheet server with the following command:
```bash
npm run dev
```

If all is running appropriately, you should see some messages from nodemon followed by the following messages in terminal:
```
Enabling CORS in development...
Connected to 1UC7DkCFeUXHfpUxUGruExwFbP4pqVBdJLOKfo6wDDGk.
===================
grant access to: {{your service account email}}
===================
Started on port 4040
```

Note that datasheet server doesn't have any UI at its root path (http://localhost:4040), so don't panic when this returns an error. You can confirm that the server is running by visiting [http://localhost:4040/api](https://localhost:4040/api), which should return a basic JSON.

To pull the information from the example sheet to your local instance of datasheet server, visit the following URL in a browser: [http://localhost:4040/api/update](http://localhost:4040/api/update)

### Timemap Configuration
Clone the repo and install dependencies:

```bash
git clone https://github.com/forensic-architecture/timemap
cd timemap
npm install
```

In order to get a local instance of timemap running, you currently need to sign up for a [Mapbox](https://www.mapbox.com/) account. Once you have this, copy [example.config.js](/example.config.js) to a file named 'config.js' in the same directory, and then copy the Mapbox token listed on your [account page](https://www.mapbox.com/account/) into the `MAPBOX_TOKEN` field.

If you have a running instance of datasheet server at [http://localhost:4040](http://localhost:4040/api), then you should now be able to run a development instance of timemap that pulls the events that you loaded into the datasheet server.

```bash
npm run dev
```

Visit [http://localhost:8080](http://localhost:8080) to see the Timemap. (Note that the default display time is currently not configurable, so you will have to zoom out on the timeline to a breadth of 3 years to see any events on the map.
