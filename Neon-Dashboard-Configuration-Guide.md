# NOTE

**Neon-Dash is still under development. These configuration docs are for the older Neon-GTD,
and are here for reference. All configuration options may change until a release is ready.**

# __Neon Dashboard Configuration Guide (Development Version)__

Version 1.2

Created by the Next Century Neon Development Team

## __Table of Contents__
* [__Configuration Introduction__](#configuration-introduction)
* [__Configuration File Options__](#configuration-file-options)
* [__Dataset Object Options__](#dataset-object-options)
* [__Database Object Options__](#database-object-options)
* [__Table Object Options__](#table-object-options)
* [__Field Object Options__](#field-object-options)
* [__Visualization Object Options__](#visualization-object-options)
* [__Document Viewer Metadata__](#document-viewer-metadata)
* [__Map Layer Object Options__](#map-layer-object-options)
* [__Dashboard Options__](#dashboard-options)

## __Configuration Introduction__

To run the Neon Dashboard, create a configuration file at __app/config/config.yaml__ or __app/config/config.json__.  If __config.yaml__ is present, __config.json__ will be ignored.

Sample configuration files are available in the git repository at __app/config/sample.config.yaml__ and __app/config/sample.config.json__. This file will contain an example configuration of every widget.

Notes on file protections:

 * The configuration values can in theory be set by anyone.  However, the config.json is within the
   war at app/config/config.yaml or app/config.json.  Under tomcat, this file is within the webapps
   directory.  Therefore, the file will need to be modified by someone with write privileges on that
   directory.

 * The user of the GTD has the option to save the work that they do.  This data is saved in a Derby
   database, which is written to the savedStates directory located under the root Tomcat directory in
   Linux and under the bin directory on Windows. This can only be written if the process that runs
   Tomcat (often a tomcat7 user) has write privileges on that directory.  If you want to be able to
   save the state, an administrator will need to make that directory writable by the appropriate user.
   In the future, the location that the Derby database will be written to will be configurable.


## __Configuration File Options__
__datasets__ - An array of dataset objects representing datasets available through the NEON Dashboard. Each dataset objects has the following properties:

* __name__
* __datastore__
* __hostname__
* __layout__
* __connectOnLoad__
* __databases__
* __relations__

Please see [__Dataset Object Options__](#dataset-object-options) for details.

__layouts__ - An object containg names of visualization layouts each mapped to an array of visualization objects. These define the structure, orientation, and default options for visualizations in a dashboard. Layouts here are available for the objects in the __datasets__ property. Each visualization object has the following properties:

* __type__ (Required)
* __name__ (Optional)
* __icon__ (Optional)
* __sizex__ (Optional)
* __sizey__ (Optional)
* __row__ (Optional)
* __col__ (Optional)
* __bindings__ (Optional)
 
Undefined properties are set to their default values.  Please see [__Visualization Object Options__](#visualization-object-options) for details.

__dashboard__ - (Optional) Miscellaneous properties. Please see [__Dashboard Options__](#dashboard-options) for details.

__help__ - (Optional) Location paths to guides and videos to link to in the navigation bar help menu. Please see [__Help Options__](#help-options) for details.

## __Dataset Object Options__
Example:

```JSON
{
    "datasets": [{
        "name": "Documents",
        "datastore": "mongo",
        "hostname": "localhost",
        "layout": "default",
        "databases": [{
            "name": "test",
            "prettyName": "Test Database",
            "tables": [{
                "name": "docs",
                "prettyName": "Document Table",
                "fields": [{
                    "columnName": "_id",
                    "hide": true
                }],
                "mappings": {
                    "date": "time",
                    "id": "uid",
                    "latitude": "lat",
                    "longitude": "lon",
                    "url": "link"
                }
            }]
        }]
    }]
}
```
__name__ - A label for the dataset displayed in the UI.

__datastore__ - The type of database server:

* mongo
* sparksql
* elasticsearch

__hostname__ - The host name/address of the database server.

__layout__ - (Optional) The name of the visualization layout created when the dataset is displayed. The name corresponds to the layout in the __layouts__ property. Default: "default".

__connectOnLoad__ - (Optional) Whether this dataset is automatically displayed when the dashboard is first loaded. If multiple datasets have this value set to true, only the first one with this field will be loaded. Default: false.

__databases__ - An array of database objects each with the following properties:

* __name__
* __prettyName__
* __tables__

Databases will appear in dropdown boxes in the order they are listed. Please see [__Database Object Options__](#database-object-options) for details.

__relations__ - (Optional) An array of relation objects. Each relation obect has one or more properties whose names each correspond to a database in the dataset ("database property"). Each database property is mapped to another object which has one or more properties whose names each correspond to a table in the database ("table property"). Each table property is mapped to the name of a field in that table. The primary use of this feature is to sync filters on like fields in different tables/collections.

Example:
```JSON
{
    "datasets": [{
        "relations": [{
            "database1": {
                "tableA": "fieldX",
                "tableB": "fieldY"
            } ,
            "database2": {
                "tableC": "fieldZ"
            }
        }]
    }]
}
```
For more information about relations, please see the [Neon Dashboard User Guide](https://github.com/NextCenturyCorporation/neon-dash/wiki/Neon-Dashboard-User-Guide).


## __Database Object Options__
__name__ - The name of the database.

__prettyName__ - (Optional) A label for the database displayed in the UI. Default: The database __name__.

__tables__ - An array of table/collection objects each with the following properties:

* __name__
* __prettyName__
* __fields__
* __mappings__

Tables will appear in dropdown boxes in the oreder they are listed. Please see [__Table Object Options__](#table-object-options) for details.

## __Table Object Options__
__name__ - The name of the table.

__prettyName__ - (Optional) A label for the table displayed in the UI. Default: The table __name__.

__fields__ - (Optional) An array of field objects with the following properties:

* __columnName__
* __prettyName__
* __hide__

Fields will appear the the Data Table in the order they are listed. Please see [__Field Object Options__](#field-object-options) for details.

__mappings__ - (Optional) A mapping of specific configuration properties to field names. These fields will be used by any instance of the specified visualization unless that instance has an overriding field data binding. The following properties are available:

* __date__ - The date field used by visualizations like the Timeline.
* __id__ - The ID field.
* __latitude__ - The latitude field used by the Map.
* __longitude__ - The longitude field used by the Map.
* __url__ - The URL field.

**Note:  Mappings are now deprecated in favor of [__Visualization Object Options__](#visualization-object-options).**

## __Field Object Options__
__columnName__ - The name of the field in the table.

__prettyName__ - (Optional) A label for the field displayed in the UI. Default: The field __name__.

__hide__ - (Optional) If true, will hide the field in the Data Table. Default: false.

## __Visualization Object Options__
Example:

```JSON
{
    "name": "Map",
    "icon": "Map64",
    "type": "map",
    "sizex": 4,
    "sizey": 4,
    "row":   0,
    "col":   0,
    "bindings": {
        "title": "myTitle"
    }
}
```

__type__ - The type of visualization:

* Bar Chart:  __barChart__
* Data Table:  __dataTable__
* Document Viewer:  __documentViewer__
* Filter Builder:  __filterBuilder__
* Line Chart:  __lineChart__
* Map:  __map__
* Media Viewer:  __mediaViewer__ (**WIP**)
* Network Graph:  __networkGraph__ (**WIP**)
* Scatter Plot:  __scatterPlot__
* Stacked Timeline:  __stackedTimeline__ (**WIP**)
* Text Cloud:  __textCloud__
* Timeline:  __timeline__
* Wiki Viewer:  __wikiViewer__

__name__ - (Optional) A label for the visualization displayed in the "Add Visualization" popup and filters in the Filter Tray.

__icon__ - (Optional) The name of the icon for the visualization displayed in the "Add Visualization" popup.

__sizex__ - (Optional) The starting width of the visualization. By default, the width is divided into 24 columns. Therefore, a visualization with a __sizeX__ of 6 would have a width of 1/3rd of the screen.

__sizey__ - (Optional) The starting height of the visualization which is directly proportional to the width.

__row__ - (Optional) The starting row position of the visualization. Note that if another visualization is in that spot, the visualization will appear in the next available position.

__col__ - (Optional) The starting column position of the visualization. Note that if another visualization is in that spot, the visualization will appear in the next available position.

__bindings__ - (Optional) The data bindings used by the visualization. Whenever visualizations are created (by loading a dashboard or dataset) they will use the data bindings defined in the __layouts__ property of the configuration file to set their starting database, table, fields, and other options. If no data binding is set for a database, table, or field, a visualization will use the first option in the appropriate dropdown (or no option). We suggest that you configure bindings for visualization objects in the __layouts__ property so the dashboard shows the desired data whenever the corresponding dataset is loaded.

The following bindings are available for all visualizations except the Filter Builder:

* __limit__ - The data record limit
* __title__ - The title displayed in the UI for the visualization
* __unsharedFilterField__ - The unshared filter field
* __unsharedFilterValue__ - The unshared filter value

The following bindings are also available for specific visualizations:

* __aggregationField__ - The aggregation field for for non-count aggregation types
* __aggregation__ - The aggregation type (count, average, sum, max, min)
* __allColumnStatus__ - Whether to show or hide by default (show, hide)
* __arrayFilterOperator__ - The operator to use on multiple filters (and, or)
* __chartType__ - The bar chart type (bar, horizontal)
* __clustering__ - Either "points" or "clusters"
* __clusterPixelRange__
* __colorField__ - The color field
* __configFilter__ - A filter object with __lhs__, __operator__, and __rhs__ string properties
* __customServer__
* __database__ - The database for a single layer visualization
* __dataField__ - The data field
* __dateField__ - The date field
* __disableCtrlZoom__
* __displayGridLines__ - Whether to show gridlines.  Default:  true
* __displayTicks__ - Whether to show ticks.  Default:  true
* __east__ - Number between -180 and 180
* __exceptionToStatus__ - The array of fields names to exempt from __allColumStatus__
* __filterable__ - Whether a visualization is filterable
* __filterFields__ - The array of filter field objects
* __granularity__ - The date granularity (minute, hour, day, month, year)
* __groupField__ - The group field
* __hoverPopupEnabled__
* __hoverSelect__
* __idField__ - The ID field
* __labelField__ - The label field
* __layers__ - An array containing the configuration of the layers for a Map (Please see [__Map Layer Object Options__](#map-layer-object-options) for details)
* __metadataFields__ - The array of fields to show in the Document Viewer in addition to document text (see [__Document Viewer Configuration__](#document-viewer-metadata) for details)
* __minClusterSize__
* __north__ - Number between -90 and 90
* __popoutFields__ - The array of fields to show in the Document Viewer popout (see [__Document Viewer Configuration__](#document-viewer-metadata) for details)
* __showSelect__ - Whether to show the select button.  Default:  false
* __showText__ - Whether to show the text button.  Default:  false
* __singleColor__
* __sizeAggregation__ - The capitalized aggregation type (COUNT, AVG, SUM, MIN, MAX)
* __sizeField__ - The size field
* __sortField__ - The sort field
* __south__ - Number between -90 and 90
* __table__ - The table for a single layer visualization
* __type__ - The type of Map layer (points, cluster, heatmap, nodes and arrows) or Scatter Plot (scatter, heatmapScatter, histogramScatter)
* __west__ - Number between -180 and 180
* __xField__ - The x-axis field
* __yField__ - The y-axis field

The following visualizations use the listed bindings:

* Bar Chart: __aggregation__, __aggregationField__, __chartType__, __colorField__, __dataField__
* Data Table:  __allColumnStatus__, __arrayFilterOperator__, __exceptionToStatus__, __filterable__, __filterFields__, __idField__, __sortField__
* Document Viewer: __dataField__, __dateField__, __idField__, __metadataFields__, __popoutFields__, __showSelect__, __showText__
* Line Chart: __aggregation__, __aggregationField__, __dateField__, __groupField__
* Map: __clustering__, __clusterPixelRange__, __customServer__, __disableCtrlZooom__, __east__, __hoverPopupEnabled__, __hoverSelect__, __layers__, __minClusterSize__, __north__, __singleColor__, __south__, __west__
* Scatter Plot: __colorField__, __displayGridLines__, __displayTicks__, __lableField__, __xField__, __yField__
* Text Cloud: __configFilter__, __dataField__, __sizeAggregation__, __sizeField__
* Timeline: __dateField__, __granularity__

## __Document Viewer Metadata__

Example:
```JSON
{
    "name": "Document Viewer",
    "icon": "DocumentViewer64",
    "type": "document-viewer",
    "sizex": 4,
    "sizey": 4,
    "row":   0,
    "col":   0,
    "bindings": {
        "title": "myTitle",
        "metadataFields": [
            {
                "name": "Date",
                "field": "dateRecorded"
            },
            {
                "name": "Location",
                "field": "location.name"
            },
            {
                "name": "Poster",
                "field": "postedBy"
            }
        ]
    }
}
```

The Document Viewer can display a configurable set of data in addition to document text. The __metadataFields__ option is used to specify what additional fields should be shown (the "field" option of each entry in the list) as well as what label it should have (the "name" option).

## __Map Layer Object Options__

Example:

```JSON
"layouts": {
    "myLayout": [{
        "type": "map",
        "bindings": {
            "config": [{
                "database": "myDatabase",
                "table": "myTable",
                "latitudeField": "myLatitudeField1",
                "longitudeField": "myLongitudeField1",
                "title": "myDataLayerName1"
            },{
                "database": "myDatabase2",
                "table": "myTable2",
                "latitudeField": "myLatitudeField2",
                "longitudeField": "myLongitudeField2",
                "name": "myDataLayerName2"
            }],
        }
    }]
}
```

__title__ - (Optional) A label for the map layer displayed in the UI. Default: The map __title__.

__database__ - The name of the database.

__table__ - The name of the table.

__colorField__ - (Optional) The name of the color field.

__dateField__ - (Optional) The name of the date field.

__latitudeField__ - (Optional) The name of the latitude field.

__longitudeField__ - (Optional) The name of the longitude field.

__sizeField__ - (Optional) The name of the size field.

## __Dashboard Options__
__translationKeys__ - (Optional) An object containing pairs of translation API names to an API key. The following APIs are currently supported:

* __google__