# __Neon Dashboard Configuration Guide (Development Version)__

Development Version

Created by the Next Century Neon Development Team

## __Table of Contents__
* [__Configuration Introduction__](#configuration-introduction)
* [__Configuration File Options__](#configuration-file-options)
* [__Dataset Object Options__](#dataset-object-options)
* [__Database Object Options__](#database-object-options)
* [__Table Object Options__](#table-object-options)
* [__Field Object Options__](#field-object-options)
* [__Visualization Object Options__](#visualization-object-options)
* [__Document Viewer Metadata Object Options__](#document-viewer-metadata-object-options)
* [__Map Layer Object Options__](#map-layer-object-options)
* [__Dashboard Options__](#dashboard-options)

## __Configuration Introduction__

To run the Neon Dashboard, create a configuration file at __app/config/config.json__ or __app/config/config.yaml__.  If __config.json__ is present, __config.yaml__ will be ignored.

Sample configuration files are available in the git repository at __app/config/sample.config.json__ and __app/config/sample.config.yaml__. This file will contain an example configuration of every widget.

Notes on file protections:

 * The configuration values can in theory be set by anyone.  However, the config.json is within the
   war at app/config/config.yaml or app/config.json.  Under tomcat, this file is within the webapps
   directory.  Therefore, the file will need to be modified by someone with write privileges on that
   directory.

 * The user of the dashboard has the option to save the work that they do.  This data is saved in a Derby
   database, which is written to the savedStates directory located under the root Tomcat directory in
   Linux and under the bin directory on Windows. This can only be written if the process that runs
   Tomcat (often a tomcat7 user) has write privileges on that directory.  If you want to be able to
   save the state, an administrator will need to make that directory writable by the appropriate user.
   In the future, the location that the Derby database will be written to will be configurable.


## __Configuration File Options__

__datasets__ - (Required) An array of dataset objects representing datasets available through the NEON Dashboard. Each dataset objects has the following properties:

* __name__
* __datastore__
* __hostname__
* __layout__
* __connectOnLoad__
* __databases__
* __relations__

Please see [__Dataset Object Options__](#dataset-object-options) for details.

__layouts__ - (Required) An object containg names of visualization layouts each mapped to an array of visualization objects. These define the structure, orientation, and default options for visualizations in a dashboard. Layouts here are available for the objects in the __datasets__ property. Each visualization object has the following properties:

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

__name__ - (Required) A label for the dataset displayed in the UI.

__datastore__ - (Required) The type of database server:

* mongo
* sparksql
* elasticsearch

__hostname__ - (Required) The host name/address of the database server.

__layout__ - (Optional) The name of the visualization layout created when the dataset is displayed. The name corresponds to the layout in the __layouts__ property. Default: "default".

__connectOnLoad__ - (Optional) Whether this dataset is automatically displayed when the dashboard is first loaded. If multiple datasets have this value set to true, only the first one with this field will be loaded. Default: false.

__databases__ - (Required) An array of database objects each with the following properties:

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

__name__ - (Required) The name of the database.

__prettyName__ - (Optional) A label for the database displayed in the UI. Default: The database __name__.

__tables__ - (Required) An array of table/collection objects each with the following properties:

* __name__
* __prettyName__
* __fields__
* __mappings__

Tables will appear in dropdown boxes in the oreder they are listed. Please see [__Table Object Options__](#table-object-options) for details.

## __Table Object Options__

__name__ - (Required) The name of the table.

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

__Note:  Mappings are now deprecated in favor of [__Visualization Object Options__](#visualization-object-options).__

## __Field Object Options__

__columnName__ - (Required) The name of the field in the table.

__prettyName__ - (Optional) A label for the field displayed in the UI. Default: The field __name__.

__hide__ - (Optional) If true, will hide the field in the Data Table. Default: false.

## __Visualization Object Options__

Example:
```JSON
{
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

__type__ - (Required) The type of visualization:

* Bar Chart:  __barChart__
* Data Table:  __dataTable__
* Document Viewer:  __documentViewer__
* Filter Builder:  __filterBuilder__
* Line Chart:  __lineChart__
* Map:  __map__
* Media Viewer:  __mediaViewer__ (__WIP__)
* Network Graph:  __networkGraph__ (__WIP__)
* Scatter Plot:  __scatterPlot__
* Stacked Timeline:  __stackedTimeline__ (__WIP__)
* Text Cloud:  __textCloud__
* Timeline:  __timeline__
* Wiki Viewer:  __wikiViewer__

__sizex__ - (Optional) The starting width of the visualization.  The width is divided into 24 columns.  Therefore, a visualization with a __sizeX__ of 6 would have a width of 1/3rd of the screen.

__sizey__ - (Optional) The starting height of the visualization which is directly proportional to the width.

__row__ - (Optional) The starting row position of the visualization. Note that if another visualization is in that spot, the visualization will appear in the next available position.

__col__ - (Optional) The starting column position of the visualization. Note that if another visualization is in that spot, the visualization will appear in the next available position.

__bindings__ - (Optional) The data bindings used by the visualization. Whenever visualizations are created (by loading a dashboard or dataset) they will use the data bindings defined in the __layouts__ property of the configuration file to set their starting database, table, fields, and other options. If no data binding is set for a database, table, or field, a visualization will use the first option in the appropriate dropdown (or no option). We suggest that you configure bindings for visualization objects in the __layouts__ property so the dashboard shows the desired data whenever the corresponding dataset is loaded.

List of bindings by visualization:

__Bar Chart__
* __aggregation__ - The aggregation type.  Options:  count, average, sum, max, min
* __aggregationField__ - The aggregation field for for non-count aggregation types
* __chartType__ - The bar chart type.  Default:  bar.  Options:  bar, horizontal
* __colorField__ - The color field
* __database__ - The database
* __dataField__ - The data field
* __limit__ - The bar limit
* __table__ - The table
* __title__ - The visualization title shown in the UI
* __unsharedFilterField__ - The unshared filter field
* __unsharedFilterValue__ - The unshared filter value

__Data Table__
* __allColumnStatus__ - Whether to show or hide the data columns on load.  Default:  show.  Options:  show, hide
* __arrayFilterOperator__ - The operator to use on multiple filters.  Default:  and.  Options:  and, or
* __database__ - The database
* __exceptionToStatus__ - The array of fields names to exempt from __allColumStatus__
* __filterable__ - Whether a visualization is filterable.  Default:  false
* __filterFields__ - The array of filter field objects
* __idField__ - The ID field
* __limit__ - The row limit
* __sortField__ - The sort field
* __table__ - The table
* __title__ - The visualization title shown in the UI
* __unsharedFilterField__ - The unshared filter field
* __unsharedFilterValue__ - The unshared filter value

__Document Viewer__
* __database__ - The database
* __dataField__ - The data field
* __dateField__ - The date field
* __idField__ - The ID field
* __limit__ - The document limit
* __metadataFields__ - The array of fields to show in the Document Viewer in addition to document text.  Please see [__Document Viewer Metadata Object Options__](#document-viewer-metadata-object-options)
* __popoutFields__ - The array of fields to show in the Document Viewer popout.  Please see [__Document Viewer Metadata Object Options__](#document-viewer-metadata-object-options)
* __showSelect__ - Whether to show the select button.  Default:  false
* __showText__ - Whether to show the text button.  Default:  false
* __table__ - The table
* __title__ - The visualization title shown in the UI
* __unsharedFilterField__ - The unshared filter field
* __unsharedFilterValue__ - The unshared filter value

__Line Chart__
* __aggregation__ - The aggregation type.  Options:  count, average, sum, max, min
* __aggregationField__ - The aggregation field for for non-count aggregation types
* __database__ - The database
* __dateField__ - The date field
* __groupField__ - The group field
* __limit__ - The group limit
* __table__ - The table
* __title__ - The visualization title shown in the UI
* __unsharedFilterField__ - The unshared filter field
* __unsharedFilterValue__ - The unshared filter value

__Map__
* __clustering__ - The clustering mode.  Default:  points.  Options:  points, clusters
* __clusterPixelRange__ - The cluster pixel range.  Default:  15
* __customServer__ A custom map server object with __useCustomServer__, __mapUrl__, and __layer__ string properties
* __disableCtrlZoom__ - Whether to disable ctrl-zoom.  Default:  false
* __east__ - Number between -180 and 180
* __hoverPopupEnabled__ - Whether to enable hover popups.  Default:  false
* __hoverSelect__ - A configuration object with a __hoverTime__ number property
* __layers__ - An array of layer configuration objects.  Please see [__Map Layer Object Options__](#map-layer-object-options)
* __mapType__ - The map type.  Default:  Leaflet.  Options:  Leaflet, Cesium
* __minClusterSize__ - The minimum cluster size.  Default:  5
* __north__ - Number between -90 and 90
* __singleColor__ - Whether to only show points in a single color.  Default:  false
* __south__ - Number between -90 and 90
* __west__ - Number between -180 and 180

__Media Viewer__
* __border__ - The border color.  Options:  `'blue'`, `'grey'`, `'red'`, `'yellow'`.  Default:  `''` (no border)
* __delimiter__ - The delimiter for the linkField.  Default:  `','`
* __id__ - The ID to show on initialization.  Default:  `''` (none)
* __idField__ - The field name for the select_id events.
* __linkField__ - The field name for the media links.  (__Deprecated__!  Please use __linkFields__)
* __linkFields__ - The array of field name for the media links.
* __linkPrefix__ - The prefix to add to the start of all links.  Default:  `''` (none)
* __nameField__ - The field name for the media names.
* __resize__ - Whether to resize the media to fit the visualization.  Default:  `true`
* __typeField__ - The field name for the media types (with values `'img'`, `'vid'`, or other).
* __typeMap__ - An object of extensions mapped to media types (`'img'`, `'vid'`, or other), like `{"jpg": "img", "mov": "vid", "png": "img"}`.  Ignored if __typeField__ is populated.  Default:  `{}`
* __url__ - Shows the media at the given URL.  Default:  `''` (none)

__Scatter Plot__
* __colorField__ - The color field
* __database__ - The database
* __displayGridLines__ - Whether to show gridlines.  Default:  true
* __displayTicks__ - Whether to show ticks.  Default:  true
* __labelField__ - The label field
* __limit__ - The point limit
* __table__ - The table
* __title__ - The visualization title shown in the UI
* __unsharedFilterField__ - The unshared filter field
* __unsharedFilterValue__ - The unshared filter value
* __xField__ - The x-axis field
* __yField__ - The y-axis field

__Text Cloud__
* __configFilter__ - A filter object with __lhs__, __operator__, and __rhs__ string properties
* __database__ - The database
* __dataField__ - The data field
* __limit__ - The text limit
* __sizeAggregation__ - The capitalized aggregation type.  Default:  AVG.  Options:  COUNT, AVG, SUM, MIN, MAX
* __sizeField__ - The size field
* __table__ - The table
* __title__ - The visualization title shown in the UI
* __unsharedFilterField__ - The unshared filter field
* __unsharedFilterValue__ - The unshared filter value

__Thumbnail Grid__
* __ascending__ - Whether to sort ascending.  Default:  `false`
* __border__ - The border type from the following list.  Overrides __categoryField__.  Default:  `''`
  * `'percentField'` (uses the __percentField__ and __borderPercentThreshold__)
  * `'percentCompare'` (uses the __compareField__, __percentField__, and __borderCompareValue__, and __borderPercentThreshold__)
  * A color.  Options:  `'blue'`, `'grey'`, `'red'`, `'yellow'`
* __borderCompareValue__ - The value to compare to the value in __compareField__ if __border__ is `'percentCompare'`.  Default:  `''` (none)
* __borderPercentThreshold__ - The threshold to compare to the value in __percentField__ if __border__ is either `'percentCompare'` or `'percentField'`.  Default:  `0.5`
* __categoryField__ - The field name for the media category to compare to the __objectIdField__ and set the border if __border__ is not set.
* __compareField__ - The field name to compare to the __borderCompareValue__ if __border__ is `'percentCompare'`.
* __cropAndScale__ - Whether to crop and/or scale the media in the grid.  Options:  `'scale'`, `'crop'`, `'both'`.  Default:  `''` (none)
* __defaultLabel__ - The default label to show for the media if their __objectNameField__ and __predictedNameField__ are empty.  Default:  `''` (none)
* __defaultPercent__ - The default percent to show for the media if their __percentField__ is empty.  Default:  `''` (none)
* __filterField__ - The field name to use for the filter.
* __idField__ - The field name for the select_id events.
* __ignoreSelf__ - Whether to ignore its own filters.  Default:  `'false'`
* __linkField__ - The field name for the media links.
* __linkPrefix__ - The prefix to add to the start of all links.  Default:  `''` (none)
* __nameField__ - The field name for the media names shown in the title tooltip.
* __objectIdField__ - The field name for the media identifier to compare to the __categoryField__ and set the border if __border__ is not set.
* __objectNameField__ - The field name for the media names shown in the labels.
* __openOnMouseClick__ - Whether to open the media in a new tab on mouse click.  Default:  `'true'`
* __percentField__ - The field name for the media percents.
* __predictedNameField__ - The field name for the media names shown in the labels.
* __sortField__ - The field name for the media query sorting.
* __textMap__ - An object with the optional properties `actual`, `name`, and `prediction` mapped to labels shown in the title tooltip.  Default:  `{ actual: 'Actual', name: '', prediction: 'Prediction' }`
* __typeField__ - The field name for the media types (with values `'img'`, `'vid'`, or other).
* __typeMap__ - An object of extensions mapped to media types (`'img'`, `'vid'`, or other), like `{"jpg": "img", "mov": "vid", "png": "img"}`.  Ignored if __typeField__ is populated.  Default:  `{}`

__Timeline__
* __database__ - The database
* __dateField__ - The date field
* __granularity__ - The date granularity.  Default:  day.  Options:  minute, hour, day, month, year
* __table__ - The table
* __title__ - The visualization title shown in the UI
* __unsharedFilterField__ - The unshared filter field
* __unsharedFilterValue__ - The unshared filter value

## __Document Viewer Metadata Object Options__

Example:
```JSON
{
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

__title__ - A label for the map layer displayed in the UI. Default: The map __title__.

__database__ - The name of the database.

__table__ - The name of the table.

__colorField__ - The name of the color field.

__dateField__ - The name of the date field.

__latitudeField__ - The name of the latitude field.

__longitudeField__ - The name of the longitude field.

__sizeField__ - The name of the size field.

## __Dashboard Options__

__Note:  Translation is a WIP__

__translationKeys__ - (Optional) An object containing pairs of translation API names to an API key. The following APIs are currently supported:

* __google__