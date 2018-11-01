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

* Aggregation:  __aggregation__ (__WIP__)
* Annotation Viewer:  __annotationViewer__ (__WIP__)
* Bar Chart:  __barChart__
* Data Table:  __dataTable__
* Document Viewer:  __documentViewer__
* Filter Builder:  __filterBuilder__
* Line Chart:  __lineChart__
* Map:  __map__
* Media Viewer:  __mediaViewer__ (__WIP__)
* Network Graph:  __networkGraph__ (__WIP__)
* Scatter Plot:  __scatterPlot__
* Text Cloud:  __textCloud__
* Thumbnail Grid:  __thumbnailGrid__ (__WIP__)
* Timeline:  __timeline__
* Wiki Viewer:  __wikiViewer__

__sizex__ - (Optional) The starting width of the visualization.  The width is divided into 24 columns.  Therefore, a visualization with a __sizeX__ of 6 would have a width of 1/3rd of the screen.

__sizey__ - (Optional) The starting height of the visualization which is directly proportional to the width.

__row__ - (Optional) The starting row position of the visualization. Note that if another visualization is in that spot, the visualization will appear in the next available position.

__col__ - (Optional) The starting column position of the visualization. Note that if another visualization is in that spot, the visualization will appear in the next available position.

__bindings__ - (Optional) The data bindings used by the visualization. Whenever visualizations are created (by loading a dashboard or dataset) they will use the data bindings defined in the __layouts__ property of the configuration file to set their starting database, table, fields, and other options. If no data binding is set for a database, table, or field, a visualization will use the first option in the appropriate dropdown (or no option). We suggest that you configure bindings for visualization objects in the __layouts__ property so the dashboard shows the desired data whenever the corresponding dataset is loaded.

### __Bindings by Visualization__

#### __Aggregation__

Required:
* __database__ - The database name.
* __table__ - The table name.
* __type__ - The visualization type.  Options:  `'bar-h'`, `'bar-v'`, `'doughnut'`, `'histogram'`, `'line'`, `'list'`, `'line-xy'`, `'pie'`, `'scatter'`, `'scatter-xy'`.
* __xField__ - The field name for the X-axis data.

Required if __type__ is `'list-xy'` or`'scatter-xy'`:
* __yField__ - The field name for the Y-axis data.

Optional:
* __aggregation__ - The aggregation type.  Options:  `'count'`, `'average'`, `'sum'`, `'max'`, `'min'`.  Default:  `'count'`
* __aggregationField__ - The field name for all queries with non-count __aggregation__ types.
* __configFilter__ - An object with `lhs`, `operator`, and `rhs` string properties that sets a hidden background filter on the visualization.
* __dualView__ - Whether to show a dual view with main and zoomed visualizations.  Ignored unless __type__ is `'histogram'`, `'line'`, or `'line-xy'`.  Options:  `'on'` (always on), `'filter'` (only show zoom on filter), or other (always off).  Default:  `''` (none)
* __granularity__ - The granularity of any date axis.  Options:  `'minute'`, `'hour'`, `'day'`, `'month'`, `'year'`.  Default:  `'year'`
* __groupField__ - The field name for the groups in the visualization (stacked bars, separate lines, pie layers, etc.).
* __hideGridLines__ - Whether to hide grid lines.  Default:  `false`
* __hideGridTicks__ - Whether to hide grid ticks.  Default:  `false`
* __hideUnfiltered__ - Whether to hide all the visualization data if it is unfiltered.  Default:  `false`
* __ignoreSelf__ - Whether the visualization will ignore its own filters.  Default:  `false`
* __limit__ - The query results limit.  Default:  `10000`
* __lineCurveTension__ - The bezier curve tension of lines (between 0 and 1).  Default:  `0.3`
* __lineFillArea__ - Whether to fill the area below lines.  Default:  `false`
* __logScaleX__ - Whether to use a log scale for the X-axis.  Default:  `false`
* __logScaleY__ - Whether to use a log scale for the Y-axis.  Default:  `false`
* __notFilterable__ - Whether the visualization is not filterable.  Default:  `false`
* __requireAll__ - Whether to AND all of the filters rather than OR them.  Default:  `false`
* __savePrevious__ - Whether to save previous data that may be hidden once filtered.  Default:  `false`
* __scaleMaxX__ - The maximum value of the X-axis.  If none, it will be set automatically.  Default:  `''` (none)
* __scaleMinX__ - The minimum value of the X-axis.  If none, it will be set automatically.  Default:  `''` (none)
* __scaleMaxY__ - The maximum value of the Y-axis.  If none, it will be set automatically.  Default:  `''` (none)
* __scaleMinY__ - The minimum value of the Y-axis.  If none, it will be set automatically.  Default:  `''` (none)
* __showHeat__ - Whether to show heat in a `list` visualization.  Default:  `false`
* __sortByAggregation__ - Whether to sort by the aggregation value (high to low) rather than alphabetically.  Default:  `false`
* __timeFill__ - Whether to fill the visualization with missing times for any date axis based on the __granularity__.  Default:  `false`
* __title__ - The visualization title shown in the UI.  Default:  the visualization name
* __unsharedFilterField__ - The unshared filter field name.
* __unsharedFilterValue__ - The unshared filter value.  Default:  `''`
* __yPercentage__ - The percentage of the visualization width used for the Y-axis.  Default:  `0.3`

#### __Annotation Viewer__
TODO

#### __Bar Chart__

Required:
* __database__ - The database name.
* __dataField__ - The field name for the bars.
* __table__ - The table name.

Optional:
* __aggregation__ - The aggregation type.  Options:  `'count'`, `'average'`, `'sum'`, `'max'`, `'min'`.  Default:  `'count'`
* __aggregationField__ - The field name for all queries with non-count __aggregation__ types.
* __andFilters__ - Whether to AND multiple filters together rather than OR them.  Default:  `true`
* __chartType__ - The bar chart type.  Options:  `'bar'`, `'horizontal'`.  Default:  `'bar'`
* __colorField__ - The field name for the bar color.
* __configFilter__ - An object with `lhs`, `operator`, and `rhs` string properties that sets a hidden background filter on the visualization.
* __hideUnfiltered__ - Whether to hide all the visualization data if it is unfiltered.  Default:  `false`
* __ignoreSelf__ - Whether the visualization will ignore its own filters.  Default:  `true`
* __limit__ - The bar limit.  Default:  `10`
* __logScale__ - Whether to use a log scale for the main data axis.  Default:  `false`
* __scaleManually__ - Whether to scale the main data axis manually using __scaleMin__ and/or __scaleMax__.  Default:  `false`
* __scaleMax__ - The maximum value on the main data axis if __scaleManually__ is true.  Default:  `''` (none)
* __scaleMin__ - The minimum value on the main data axis if __scaleManually__ is true.  Default:  `''` (none)
* __sortAlphabetically__ - Whether to sort the bars alphabetically.  Default:  `false`
* __title__ - The visualization title shown in the UI.  Default:  the visualization name
* __unsharedFilterField__ - The unshared filter field name.
* __unsharedFilterValue__ - The unshared filter value.  Default:  `''`
* __yPercentage__ - The percentage of the visualization width used for the Y-axis.  Default:  `0.2`

#### __Data Table__

Required:
* __database__ - The database name.
* __table__ - The table name.
* __sortField__ - The field name for the query sorting.

Optional:
* __allColumnStatus__ - Whether to show or hide the data columns on load.  Options:  `'show'`, `'hide'`.  Default:  `'show'`
* __arrayFilterOperator__ - The operator to use on multiple filters.  Default:  `'and'`.  Options:  `'and'`, `'or'`
* __configFilter__ - An object with `lhs`, `operator`, and `rhs` string properties that sets a hidden background filter on the visualization.
* __customEventsToPublish__ - An array of objects with a string `id` (event name) and an array `fields` of objects with a string `field` (field name).  Default:  `[]`
* __exceptionToStatus__ - The array of fields names to exempt from __allColumStatus__.
* __fieldsConfig__ - An array of objects with `name` and `hide` properties to configure the columns that are shown on initialization and their order.  Overrides __exceptionToStatus__.  Default:  `[]`
* __filterable__ - Whether the visualization is filterable.  Default:  `false`
* __filterFields__ - The array of field names to use for the filters.
* __heatmapDivisor__ - The divisor used with __heatmapField__.  Default:  `0` (none)
* __heatmapField__ - The field name for coloring the rows with an orange-to-blue heatmap.
* __hideUnfiltered__ - Whether to hide all the visualization data if it is unfiltered.  Default:  `false`
* __idField__ - The field name for the unique IDs.  Sends __select_id__ events.
* __ignoreSelf__ - Whether the visualization will ignore its own filters.  Default:  `true`
* __limit__ - The row limit.  Default:  `100`
* __singleFilter__ - Whether to only allow a single filter at a time.  Default:  `false`
* __skinny__ - Whether to show the table with skinny styling.  Default:  `false`
* __sortDescending__ - Whether to sort the rows descending.  Default:  `true`
* __title__ - The visualization title shown in the UI.  Default:  the visualization name
* __unsharedFilterField__ - The unshared filter field name.
* __unsharedFilterValue__ - The unshared filter value.  Default:  `''`

#### __Document Viewer__

Required:
* __database__ - The database name.
* __dataField__ - The field name for the main text data.
* __table__ - The table name.

Optional:
* __configFilter__ - An object with `lhs`, `operator`, and `rhs` string properties that sets a hidden background filter on the visualization.
* __dateField__ - The field name for the dates.
* __hideSource__ - Whether to hide the source button.  Default:  `false`
* __hideUnfiltered__ - Whether to hide all the visualization data if it is unfiltered.  Default:  `false`
* __idField__ - The field name for the unique IDs.  Sends __select_id__ events.
* __limit__ - The document limit.  Default:  `50`
* __metadataFields__ - The array of fields to show in the Document Viewer in addition to document text.  Please see [__Document Viewer Metadata Object Options__](#document-viewer-metadata-object-options)
* __popoutFields__ - The array of fields to show in the Document Viewer popout.  Please see [__Document Viewer Metadata Object Options__](#document-viewer-metadata-object-options)
* __showSelect__ - Whether to show the select button.  Default:  `false`
* __showText__ - Whether to show the text button.  Default:  `false`
* __sortField__ - The field name for the query sorting.
* __title__ - The visualization title shown in the UI.  Default:  the visualization name
* __unsharedFilterField__ - The unshared filter field name.
* __unsharedFilterValue__ - The unshared filter value.  Default:  `''`

#### __Filter Builder__

Optional:
* __clauseConfig__ - The filters to set in the visualization on initialization.  An array of objects with `database`, `field`, `id`, `operator`, `table`, and `value` properties (all required).  Default:  `[]`
* __requireAll__ - Whether to AND all of the filters rather than OR them.  Default:  `false`

#### __Line Chart__

Required:
* __database__ - The database name.
* __dateField__ - The field name for the dates (X-axis data).
* __table__ - The table name.

Optional:
* __aggregation__ - The aggregation type.  Options:  `'count'`, `'average'`, `'sum'`, `'max'`, `'min'`.  Default:  `'count'`
* __aggregationField__ - The field name for all queries with non-count __aggregation__ types.
* __configFilter__ - An object with `lhs`, `operator`, and `rhs` string properties that sets a hidden background filter on the visualization.
* __granularity__ - The date granularity.  Options:  `'hour'`, `'day'`, `'month'`, `'year'`.  Default:  `'day'`
* __groupField__ - The field name for the groups (individual lines).
* __hideUnfiltered__ - Whether to hide all the visualization data if it is unfiltered.  Default:  `false`
* __limit__ - The group limit.  Default:  `10`
* __title__ - The visualization title shown in the UI.  Default:  the visualization name
* __unsharedFilterField__ - The unshared filter field name.
* __unsharedFilterValue__ - The unshared filter value.  Default:  `''`

#### __Map__

Optional:
* __clustering__ - The clustering mode.  Options:  `'points'`, `'clusters'`.  Default:  `'points'`
* __clusterPixelRange__ - The clustering pixel range.  Default:  `15`
* __configFilter__ - An object with `lhs`, `operator`, and `rhs` string properties that sets a hidden background filter on the visualization.
* __customServer__ A custom map server object with `useCustomServer`, `mapUrl`, and `layer` string properties.
* __disableCtrlZoom__ - Whether to disable ctrl-zoom behavior.  Default:  `false`
* __east__ - The right bounds of the map view on initialization (between -180 and 180).
* __hoverPopupEnabled__ - Whether to enable hover popups.  Default:  `false`
* __hoverSelect__ - A configuration object with a `hoverTime` number property.
* __layers__ - An array of layer configuration objects.  Please see [__Map Layer Object Options__](#map-layer-object-options)
* __mapType__ - The map type.  Options:  `'Leaflet'`, `'Cesium'`.  Default:  `'Leaflet'`
* __minClusterSize__ - The minimum clustering size.  Default:  `5`
* __north__ - The top bounds of the map view on initialization (between -90 and 90).
* __singleColor__ - Whether to only show points in a single color.  Default:  `false`
* __south__ - The bottom bounds of the map view on initialization (between -90 and 90).
* __title__ - The visualization title shown in the UI.  Default:  the visualization name
* __unsharedFilterField__ - The unshared filter field name.
* __unsharedFilterValue__ - The unshared filter value.  Default:  `''`
* __west__ - The left bounds of the map view on initialization (between -180 and 180).

#### __Media Viewer__

Required:
* __database__ - The database name.
* __idField__ - The field name for the unique IDs.  Listens for __select_id__ events.
* __linkField__ - The field name for the media links.  (__Deprecated__!  Please use __linkFields__)
* __linkFields__ - The array of field name for the media links.
* __table__ - The table name.

Optional:
* __border__ - The border color.  Options:  `'blue'`, `'grey'`, `'red'`, `'yellow'`.  Default:  `''` (none)
* __configFilter__ - An object with `lhs`, `operator`, and `rhs` string properties that sets a hidden background filter on the visualization.
* __customEventsToReceive__ - An array of objects with a string `id` (event name) and an array `fields` of objects with a string `field` (field name) and a string `label` (pretty name).  Added given link data as media to existing tabs (with slider if needed).  Default:  `[]`
* __delimiter__ - The delimiter for the linkField.  Default:  `','`
* __hideUnfiltered__ - Whether to hide all the visualization data if it is unfiltered.  Default:  `false`
* __id__ - The ID to show on initialization.  Default:  `''` (none)
* __linkPrefix__ - The prefix to add to the start of all links.  Default:  `''` (none)
* __nameField__ - The field name for the media names.
* __resize__ - Whether to resize the media to fit the visualization.  Default:  `true`
* __title__ - The visualization title shown in the UI.  Default:  the visualization name
* __typeField__ - The field name for the media types with values `'img'`, `'vid'`, or other.
* __typeMap__ - An object of extensions mapped to media types (`'img'`, `'vid'`, or other), like `{"jpg": "img", "mov": "vid", "png": "img"}`.  Ignored if __typeField__ is populated.  Default:  `{}`
* __unsharedFilterField__ - The unshared filter field name.
* __unsharedFilterValue__ - The unshared filter value.  Default:  `''`
* __url__ - Shows the media at the given URL.  Default:  `''` (none)

#### __Network Graph__
TODO

#### __Scatter Plot__

Required:
* __database__ - The database name.
* __table__ - The table name.
* __xField__ - The field name for the X-axis data.
* __yField__ - The field name for the X-axis data.

Optional:
* __colorField__ - The field name for the point colors.
* __configFilter__ - An object with `lhs`, `operator`, and `rhs` string properties that sets a hidden background filter on the visualization.
* __displayGridLines__ - Whether to show gridlines.  Default:  `true`
* __displayTicks__ - Whether to show ticks.  Default:  `true`
* __hideUnfiltered__ - Whether to hide all the visualization data if it is unfiltered.  Default:  `false`
* __labelField__ - The field name for the point labels.
* __limit__ - The point limit.  Default:  `1000`
* __title__ - The visualization title shown in the UI.  Default:  the visualization name
* __unsharedFilterField__ - The unshared filter field name.
* __unsharedFilterValue__ - The unshared filter value.  Default:  `''`

#### __Text Cloud__

Required:
* __database__ - The database name.
* __dataField__ - The field name for the text data.
* __table__ - The table name.

Optional:
* __configFilter__ - An object with `lhs`, `operator`, and `rhs` string properties that sets a hidden background filter on the visualization.
* __hideUnfiltered__ - Whether to hide all the visualization data if it is unfiltered.  Default:  `false`
* __limit__ - The text limit.  Default:  `40`
* __sizeAggregation__ - The capitalized aggregation type.  Options:  `'COUNT'`, `'AVG'`, `'SUM'`, `'MIN'`, `'MAX'`.  Default:  `'AVG'`
* __sizeField__ - The field name for the text size.
* __title__ - The visualization title shown in the UI.  Default:  the visualization name
* __unsharedFilterField__ - The unshared filter field name.
* __unsharedFilterValue__ - The unshared filter value.  Default:  `''`

#### __Thumbnail Grid__

Required:
* __database__ - The database name.
* __linkField__ - The field name for the media links.
* __sortField__ - The field name for the media query sorting.
* __table__ - The table name.

Optional:
* __ascending__ - Whether to sort ascending.  Default:  `false`
* __border__ - The border type from the following list.  Overrides __categoryField__.  Default:  `''`
  * `'percentField'` (uses the __percentField__ and __borderPercentThreshold__)
  * `'percentCompare'` (uses the __compareField__, __percentField__, and __borderCompareValue__, and __borderPercentThreshold__)
  * A color.  Options:  `'blue'`, `'grey'`, `'red'`, `'yellow'`
* __borderCompareValue__ - The value to compare to the value in __compareField__ if __border__ is `'percentCompare'`.  Default:  `''` (none)
* __borderPercentThreshold__ - The threshold to compare to the value in __percentField__ if __border__ is either `'percentCompare'` or `'percentField'`.  Default:  `0.5`
* __categoryField__ - The field name for the media category to compare to the __objectIdField__ and set the border if __border__ is not set.
* __compareField__ - The field name to compare to the __borderCompareValue__ if __border__ is `'percentCompare'`.
* __configFilter__ - An object with `lhs`, `operator`, and `rhs` string properties that sets a hidden background filter on the visualization.
* __customEventsToPublish__ - An array of objects with a string `id` (event name) and an array `fields` of objects with a string `field` (field name).  Default:  `[]`
* __cropAndScale__ - Whether to crop and/or scale the media in the grid.  Options:  `'scale'`, `'crop'`, `'both'`.  Default:  `''` (none)
* __defaultLabel__ - The default label to show for the media if their __objectNameField__ and __predictedNameField__ are empty.  Default:  `''` (none)
* __defaultPercent__ - The default percent to show for the media if their __percentField__ is empty.  Default:  `''` (none)
* __filterField__ - The field name to use for the filter.
* __hideUnfiltered__ - Whether to hide all the visualization data if it is unfiltered.  Default:  `false`
* __idField__ - The field name for the unique IDs.
* __ignoreSelf__ - Whether the visualization will ignore its own filters.  Default:  `false`
* __limit__ - The bar limit.  Default:  `30`
* __linkPrefix__ - The prefix to add to the start of all links.  Default:  `''` (none)
* __nameField__ - The field name for the media names shown in the title tooltip.
* __objectIdField__ - The field name for the media identifier to compare to the __categoryField__ and set the border if __border__ is not set.
* __objectNameField__ - The field name for the media names shown in the labels.
* __openOnMouseClick__ - Whether to open the media in a new tab on mouse click.  Default:  `true`
* __percentField__ - The field name for the media percents.
* __predictedNameField__ - The field name for the media names shown in the labels.
* __title__ - The visualization title shown in the UI.  Default:  the visualization name
* __textMap__ - An object with the optional properties `actual`, `name`, and `prediction` mapped to labels shown in the title tooltip.  Default:  `{ actual: 'Actual', name: '', prediction: 'Prediction' }`
* __typeField__ - The field name for the media types (with values `'img'`, `'vid'`, or other).
* __typeMap__ - An object of extensions mapped to media types (`'img'`, `'vid'`, or other), like `{"jpg": "img", "mov": "vid", "png": "img"}`.  Ignored if __typeField__ is populated.  Default:  `{}`
* __unsharedFilterField__ - The unshared filter field name.
* __unsharedFilterValue__ - The unshared filter value.  Default:  `''`

#### __Timeline__

Required:
* __database__ - The database name.
* __dateField__ - The field name for the dates.
* __table__ - The table name.

Optional:
* __configFilter__ - An object with `lhs`, `operator`, and `rhs` string properties that sets a hidden background filter on the visualization.
* __granularity__ - The date granularity.  Options:  `'minute'`, `'hour'`, `'day'`, `'month'`, `'year'`.  Default:  `'day'`
* __hideUnfiltered__ - Whether to hide all the visualization data if it is unfiltered.  Default:  `false`
* __title__ - The visualization title shown in the UI.  Default:  the visualization name
* __unsharedFilterField__ - The unshared filter field name.
* __unsharedFilterValue__ - The unshared filter value.  Default:  `''`
* __yLabel__ - The Y-axis label.  Default:  `'Count'`

#### __Wiki Viewer__

Required:
* __database__ - The database name.
* __idField__ - The field name for the unique IDs.  Listens for __select_id__ events.
* __linkField__ - The field name for the wikipedia links.
* __table__ - The table name.

Optional:
* __id__ - The ID to show on initialization.  Default:  `''` (none)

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

Required:
* __database__ - The name of the database.
* __latitudeField__ - The name of the latitude field.
* __longitudeField__ - The name of the longitude field.
* __table__ - The name of the table.

Optional:
* __colorField__ - The name of the color field.
* __dateField__ - The name of the date field.
* __sizeField__ - The name of the size field.
* __title__ - A label for the map layer displayed in the UI. Default: The map __title__.

## __Dashboard Options__

__Note:  Translation is a WIP__

__translationKeys__ - (Optional) An object containing pairs of translation API names to an API key. The following APIs are currently supported:

* __google__