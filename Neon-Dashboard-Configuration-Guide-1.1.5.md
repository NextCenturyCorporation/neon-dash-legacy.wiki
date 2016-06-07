# __Neon Dashboard Configuration Guide__

Version 1.1.5

Created by the Next Century Neon Development Team

## __Table of Contents__
* [__Configuration Introduction__](#configuration-introduction)
* [__Configuration File Options__](#configuration-file-options)
* [__Dataset Object Options__](#dataset-object-options)
* [__Database Object Options__](#database-object-options)
* [__Table Object Options__](#table-object-options)
* [__Field Object Options__](#field-object-options)
* [__Map Configuration Options__](#map-configuration-options)
* [__Map Layer Object Options__](#map-layer-object-options)
* [__Line Chart Object Options__](#line-chart-object-options)
* [__Linky Configuration Options__](#linky-configuration-options)
* [__Option Object Options__](#option-object-options)
* [__Visualization Object Options__](#visualization-object-options)
* [__Dashboard Options__](#dashboard-options)
* [__External Services Options__](#external-services-options)
* [__User-ALE Options__](#user-ale-options)
* [__OpenCPU Options__](#opencpu-options)
* [__Help Options__](#help-options)
* [__File Options__](#file-options)

## __Configuration Introduction__

To run the Neon Dashboard, create a configuration file at __app/config/config.yaml__ or __app/config/config.json__.  If __config.yaml__ is present, __config.json__ will be ignored.

Sample configuration files are available in the git repository at __app/config/sample.config.yaml__ and __app/config/sample.config.json__.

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
* __mapLayers__
* __lineCharts__
* __mapConfig__
* __linkyConfig__
* __options__

Please see [__Dataset Object Options__](#dataset-object-options) for details.

__layouts__ - An object containg names of visualization layouts each mapped to an array of visualization objects. These define the structure, orientation, and default options for visualizations in a dashboard. Layouts here are available for the objects in the __datasets__ property. Each visualization object has the following properties:

* __name__
* __icon__
* __type__
* __sizeX__
* __sizeY__
* __minSizeX__
* __minSizeY__
* __bindings__

Please see [__Visualization Object Options__](#visualization-object-options) for details.

__visualizations__ - An array of visualization objects representing visualizations available through the "Add Visualization" button in the navigation bar. Please see [__Visualization Object Options__](#visualization-object-options) for details.

__dashboard__ - (Optional) Miscellaneous properties. Please see [__Dashboard Options__](#dashboard-options) for details.

__externalServices__ - (Optional) Properties for linking the Neon Dashboard to external applications through web-intents-like services.  Please see [__External Services Options__](#external-services-options) for details.

__userale__ - (Optional) Properties for logging user interaction through Draper Laboratory's User-ALE library.  Please see [__User-ALE Options__](#user-ale-options) for details.

For more information about the User-ALE library, visit their [GitHub Page](https://github.com/draperlaboratory/user-ale).

__opencpu__ - (Optional) Properties for adding behavior from the Neon OpenCPU library to the Timeline.  Please see [__OpenCPU Options__](#opencpu-options) for details.

For more information about OpenCPU, visit their [website](https://www.opencpu.org/).

__help__ - (Optional) Location paths to guides and videos to link to in the navigation bar help menu. Please see [__Help Options__](#help-options) for details.

__files__ - (Optional) File paths to other configuration files containing additional datasets and layouts.  This option is available for users who want to save datasets and/or layouts in files separate from the config.json file.  Please see [__File Options__](#file-options) for details.

__theme__ - (Optional) The starting dashboard theme.  Options:  light-green, dark-green.  Default:  light-green.

## __Dataset Object Options__
Example:

```JSON
{
    "datasets": [{
        "name": "Earthquakes",
        "datastore": "mongo",
        "hostname": "localhost",
        "layout": "default",
        "databases": [{
            "name": "test",
            "prettyName": "Default DB",
            "tables": [{
                "name": "earthquakes",
                "prettyName": "Earthquakes",
                "fields": [{
                    "columnName": "_id",
                    "hide": true
                }],
                "mappings": {
                    "date": "time",
                    "latitude": "latitude",
                    "longitude": "longitude",
                    "line_category": "type",
                    "bar_x_axis": "net",
                    "y_axis": "mag",
                    "color_by": "magType",
                    "size_by": "mag",
                    "sort_by": "time",
                    "count_by": "net"
                }
            }]
        }],
        "lineCharts": {
            "myLineChart1" : [{
                "name": "Earthquake Magnitude over Time",
                "database": "test",
                "table": "earthquakes",
                "xAxis": "time",
                "yAxis": "mag",
                "aggregation": "sum",
                "category": "net",
                "active": true
            }]
        },
        "mapConfig": {
            "myMap1": {
                "bounds" : {
                    "left": -180,
                    "bottom": -90,
                    "right": 180,
                    "top": 90
                }
            }
        },
        "mapLayers": {
            "myMap1": [{
                "name": "Earthquakes Points",
                "database": "test",
                "table": "earthquakes",
                "type": "points",
                "limit": 5000,
                "latitudeMapping": "latitude",
                "longitudeMapping": "longitude",
                "colorBy": "magType",
                "sizeBy": "mag",
                "active":  true
            }]
        }
    }]
}
```
__name__ - The human-readable label for the dataset displayed in the UI (can contain spaces and punctuation).

__datastore__ - The type of database server (for details on which versions are supported, see [Neon Run-time Dependencies](https://github.com/NextCenturyCorporation/neon/wiki/Requirements#run-time-dependencies)):

* mongo
* sparksql
* elasticsearch

__hostname__ - The host name/address of the database server and the port number, if not the standard port number for that database (e.g., "example.com:1234").

__layout__ - _(Optional)_ The name of the visualization layout created when the dataset is displayed. The name corresponds to the layout in the __layouts__ property. Default: "default".

__connectOnLoad__ - _(Optional)_ Whether this dataset is automatically displayed when the dashboard is first loaded. If multiple datasets have this value set to true, only the first one with this field will be loaded. Default: false.

__databases__ - An array of database objects each with the following properties:

* __name__
* __prettyName__
* __tables__

Please see [__Database Object Options__](#database-object-options) for details. Databases will appear in dropdown boxes in the order they are listed.

__relations__ - _(Optional)_ An array of relation objects. Each relation obect has one or more properties whose names each correspond to a database in the dataset ("database property"). Each database property is mapped to another object which has one or more properties whose names each correspond to a table in the database ("table property"). Each table property is mapped to the name of a field in that table. The primary use of this feature is to sync filters on like fields in different tables/collections.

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
For more information about relations, please see the [Neon Dashboard User Guide](https://github.com/NextCenturyCorporation/neon-gtd/wiki/Neon-Dashboard-User-Guide).

__mapLayers__ - _(Optional)_ An object that maps Map visualization names to arrays of map layer configuration objects each with the following properties:

* __name__
* __database__
* __table__
* __type__
* __active__
* __limit__
* __latitudeMapping__
* __longitudeMapping__
* __colorBy__
* __sizeBy__
* __defaultColor__
* __gradient__
* __popupFields__
* __sourceLatitudeMapping__
* __sourceLongitudeMapping__
* __targetLatitudeMapping__
* __targetLongitudeeMapping__
* __nodeWeightMapping__
* __lineWeightMapping__
* __nodeColorBy__
* __lineColorBy__
* __nodeDefaultColor__
* __lineDefaultColor__

Please see [__Map Layer Object Options__](#map-layer-object-options) for details.

__lineCharts__ - _(Optional)_ An object that maps Line Chart visualization names to arrays of line chart configuration objects each with the following properties:

* __database__
* __table__
* __active__
* __name__
* __xAxis__
* __aggregation__
* __yAxis__
* __category__

Please see [__Line Chart Object Options__](#line-chart-object-options) for details.

__mapConfig__ - _(Optional)_ An object that maps Map visualization names to configuration options each with the following properties:

* __bounds__

Please see [__Map Configuration Options__](#map-configuration-options) for details.

__linkyConfig__ - _(Optional)_ Link configuration options for with the following properties:

* __mentions__
* __hashtags__
* __urls__
* __linkTo__

Please see [__Linky Configuration Options__](#linky-configuration-options) for details.

__options__ - _(Optional)_ Miscellaneous configuration options with the following properties:

* __colorMaps__
* __mapBaseLayer__
* __checkForCoordinateValidation__

Please see [__Option Object Options__](#option-object-options) for details.

## __Database Object Options__
__name__ - The name of the database.

__prettyName__ - _(Optional)_ A label for the database displayed in the UI. Default: The database __name__.

__tables__ - An array of table/collection objects each with the following properties:

* __name__
* __prettyName__
* __fields__
* __mappings__
* __enableRowSelection__

Please see [__Table Object Options__](#table-object-options) for details. Tables will appear in dropdown boxes in the oreder they are listed.

## __Table Object Options__
__name__ - The name of the table.

__prettyName__ - _(Optional)_ A label for the table displayed in the UI. Default: The table __name__.

__fields__ - _(Optional)_ An array of field objects with the following properties:

* __columnName__
* __prettyName__
* __hide__

Please see [__Field Object Options__](#field-object-options) for details. Fields will appear the the Data Table in the order they are listed.

__mappings__ - _(Optional)_ A mapping of specific configuration properties to field names. These fields will be used by any instance of the specified visualization unless that instance has an overriding field data binding. The following properties are available:

* __date__ - The date and time field used by the Timeline, Ops Clock, Line Chart, Graph, Filter Builder, News Feed, and Map. If a record only has a date without time information, 12:00 AM will be assumed.
* __latitude__ - The latitude field used by the Map.
* __longitude__ - The longitude field used by the Map.
* __line_category__ - The group field used by the Line Chart.
* __bar_x_axis__ - The X-axis field used by the Bar Chart.
* __y_axis__ - The Y-axis field used by the Bar Chart and Line Chart.
* __x_attr__ - The X-axis field used by the Scatter Plot.
* __y_attr__ - The Y-axis field used by the Scatter Plot.
* __color_by__ - The coloring field used by the Map.
* __size_by__ - The sizing field used by the Map.
* __nodeColorBy__ - The nodes coloring field used in the map.
* __lineColorBy__ - The lines coloring field used in the map.
* __sort_by__ - The sorting field used by the Data Table.
* __count_by__ - The field used by the Aggregation Table.
* __tags__ - The tag field used by the Text Cloud.
* __graph_nodes__ - The field that contains the Graph node identifier that the record belongs to.
* __graph_links__ - The field that contains the Graph node identifier(s) that the record links to. This can either be a string or an array of strings.
* __graph_node_name__ - The nodes name field used by the Graph.
* __graph_link_name__ - The links name field used by the Graph.
* __graph_node_size__ - The nodes size field used by the Graph.
* __graph_link_size__ - The links size field used by the Graph.
* __graph_flag__ - The flag field used by the Graph.
* __graph_flag_mode__ - The flag mode used by the Graph. Options: result, linked, or all.
* __graph_tooltip_id_label__ - A label for the id field in the tooltip used by the Graph.
* __graph_tooltip_data_label__ - A label for the data field in the tooltip used by the Graph.
* __graph_tooltip_name_label__ - A label for the name field in the tooltip used by the Graph.
* __graph_tooltip_size_label__ - A label for the size field in the tooltip used by the Graph.
* __graph_tooltip_flag_label__ - A label for the flag field in the tooltip used by the Graph.
* __graph_tooltip_source_name_label__ - A label for the source name field in the tooltip used by the Graph.
* __graph_tooltip_target_name_label__ - A label for the target name field in the tooltip used by the Graph.
* __graph_tooltip_source_size_label__ - A label for the source size field in the tooltip used by the Graph.
* __graph_tooltip_target_size_label__ - A label for the target size field in the tooltip used by the Graph.
* __newsfeed_name__ - A name for the news feed used by the News Feed and Graph.
* __newsfeed_type__ - The type of news feed used by the News Feed and Graph.
* __newsfeed_text__ - The text field used by the Graph.
* __newsfeed_author__ - The nodes name field used by the Graph.
* __allCoordinates__ - A list of objects containing mappings of all coordinate fields used by the map upon row selection in the Data Table. Each mapping has the following properties:
    * __latitude__ - A latitude field
    * __longitude__ - A longitude field

__enableRowSelection__ - (Optional) Whether selecting a row in the Data Table results in a new point to be added to the Map that displays the location. Default: false.

## __Field Object Options__
__columnName__ - The name of the field in the table.

__prettyName__ - (Optional) A label for the field displayed in the UI. Default: The field __name__.

__hide__ - (Optional) If true, will hide the field in the Data Table. Default: false.

## __Map Configuration Options__
__bounds__ - The starting bounds (the zoom and position of the map) for each Map using the latitude and longitude coordinates set in the following properties:

* __top__ - Number between -90 and 90.
*  __bottom__ - Number between -90 and 90.
*  __left__ - Number between -180 and 180.
*  __right__ - Number between -180 and 180.

If no bounds are configured, each map will set its starting bounds to the minimum required to display all of its current data.

## __Map Layer Object Options__
__name__ - (Optional) A label for the map layer displayed in the UI. Default: The map layer __table__.

__database__ - The name of the database.

__table__ - The name of the table.

__type__ - The type of map layer:

* __points__
* __heatmap__
* __cluster__
* __nodes and arrows__

__active__ - (Optional) Whether filtering on this map layer starts enabled. Filtering on map layers can be enabled or disabled through a Map's options menu. If false, a layer will not restrict its data to a user-selected geo box. Default: false.

__limit__ - (Optional) A number for the data record limit on all queries for this map layer because quieres resulting in too many data records can cause the dashboard to crash. Default: 1000.

__latitudeMapping__ - (Optional) The name of the latitude field. Default: latitude.

__longitudeMapping__ - (Optional) The name of the longitude field. Default: longitude.

__colorBy__ - (Optional) The name of the field used to color points on this map layer. Used by points layer and cluster layers. Its recommended that only fields with a small set of discrete values be used. Default: All points are the same color.

__sizeBy__ - (Optional) The name of the fields used to size points on the map layer. Only used by points and heatmap layers. Its recommended that only numeric fields be used. Default: All points are the same size.

__defaultColor__ - (Optional) The default color of points on the points and cluster layers. Default: #00ff00.

__gradient__ - (Optional) Whether a gradient is applied to a points layer. If true, the points are colored in a gradient from red to blue based on the date specified in the __sizeBy__ property. Default: false.

__popupFields__ - (Optional) An array of fields to display when a cluster is selected. Default: The number of points in the cluster.

__sourceLatitudeMapping__ - (Optional) The name of the source latitude field used on a node layer. Default: from.latitude.

__sourceLongitudeMapping__ - (Optional) The name of the source longitude field used on a node layer. Default: from.longitude.

__targetLatitudeMapping__ - (Optional) The name of the target latitude field used on a node layer. Default: to.latitude.

__targetLongitudeMapping__ - (Optional) The name of the target longitude field used on a node layer. Default: to.longitude.

__nodeWeightMapping__ - (Optional) The name of the weight field used on a node layer to determine the size of the nodes. Default: wgt.

__lineWeightMapping__ - (Optional) The name of the weight field used on a node layer to determine the size of the lines. Default: wgt.

__nodeColorBy__ - (Optional) The name of the field that is used on a node layer to color nodes by.

__lineColorBy__ - (Optional) The name of the field used on a node layer to color lines by.

__nodeDefaultColor__ - (Optional) The default node color used on a nodes layer.

__lineDefaultColor__ - (Optional) The default line color used on a nodes layer.

## __Line Chart Object Options__
Example:

```JSON
"lineCharts": {
    "lineChart1": [
        {
            "database": "test",
            "table": "earthquakes",
            "active":  true,
            "name": "Quakes",
            "xAxis": "time",
            "aggregation": "sum",
            "yAxis": "mag",
            "category": "magType"
        },{
            "database": "test",
            "table": "twitter",
            "active":  false,
            "name": "twitter",
            "xAxis": "created_at",
            "aggregation": "count"
        }
    ],
    "lineChart2": [
        {
            "database": "test",
            "table": "earthquakes",
            "active":  false,
            "name": "Earthquakes",
            "xAxis": "time",
            "aggregation": "count",
            "category": "magType"
        }
    ]
}
```

__database__ - The name of the database.

__table__ - The name of the table.

__active__ - (Optional) Whether filtering on this line chart starts enabled. Filtering on line charts can be enabled or disabled through a Line Chart visualization options menu. If false, a line chart won't affect other visualization's filters. Default: true.

__name__ - (Optional) A label for the line chart displayed in the UI. Default: The map layer __table__.

__xAxis__ - The name of the x-axis field used to draw the line chart.

__aggregation__ - The line chart aggregation type. Options:

* count
* sum
* average
* minium
* maximum

__yAxis__ - The line chart y-axis field used to draw the line chart. This field is optional if the __aggregation__ is "count".

__category__ - (Optional) The category field used to draw groups on the line chart.

## __Linky Configuration Options__
__mentions__ - (Optional) Whether mentions should be linked. Default: false.

__hashtags__ - (Optional) Whether hashtags should be linked. Default: false.

__urls__ - (Optional) Whether urls should be linked. Default: false.

__linkTo__ - (Optional) Where __mentions__ and __hashtags__ should link to. Available options are:

* twitter
* instagram
* github

Default: twitter

## __Option Object Options__
__colorMaps__ - (Optional) A list of objects containing color mappings for specific fields in a database. Each item contains a database name with an object containing table names. Each table name contains a list of fields in that table with a list of field values to colors. These values will be used to color points in the map on the points layer if the field is defined in __colorBy__ with the correct database and table name. Any missing field values will use the __defaultColor__ property. Example:

```JSON
{
    "datasets": [{
        "options": {
            "colorMaps": {
                "myDatabase": {
                    "myTable": {
                        "myField": {
                            "fieldA": "#123456",
                            "fieldB": "#654321"
                        }
                    }
                }
            }
        }
    }]
}
```

__mapBaseLayer__ - (Optional) The Map's base layer configuration options with the following properties:

* __color__: dark or light
* __protocol__: http or https

Default: light and http

__checkForCoordinateValidation__ - (Optional) The validation check the Map should apply to coordinates using the following properties:
* __valid_numbers__: Check for numbers within the valid coordinate range. Use this if some records have nulls, strings, or out of range numbers for latitude/longitude.
* __null_values__: Check for null coordinates only. This is generally slower than __valid_numbers__. The only reason to use this is that on systems that have indexes to speed up range queries (e.g., MongoDB), the __valid_numbers__ check will return the results in order by latitude/longitude. If the map limit is less than the number of records that match the current filter, this will cause the points to fill the map from the bottom or top. If you aren't experiencing this problem, then __valid_numbers__ will probably give better performance.

## __Visualization Object Options__
Example:

```JSON
{
    "name": "Map",
    "icon": "img/visualizations/Map64.png" ,
    "type": "map",
    "sizeX": 4,
    "sizeY": 4,
    "minSizeX": 2,
    "minSizeY": 2,
    "bindings": {}
}
```

__name__ - (Optional) A label for the visualization displayed in the "Add Visualization" popup.

__icon__ - (Optional) The file path to the icon for the visualization displayed in the "Add Visualization" popup.

__type__ - The type of visualization:

* Aggregation Table:  __count-by__
* Bar Chart:  __barchart__
* Data Table:  __query-results-table__
* Gantt Chart:  __gantt-chart__
* Filter Builder:  __filter-builder__
* Line Chart:  __linechart__
* Map:  __map__
* Network Graph:  __directed-graph__
* News Feed:  __newsfeed__
* Ops Clock:  __circular-heat-form__
* Scatter Plot:  __plotly-graph__
* Suburst Chart:  __sunburst__
* Text Cloud:  __tag-cloud__
* Timeline:  __timeline-selector__

__sizeX__ - The starting width of the visualization. By default, the width is divided into 6 columns. Therefore, a visualization with a __sizeX__ of 2 would have a width of 1/3rd of the screen.

__sizeY__ - The starting height of the visualization.

__minSizeX__ - (Optional) The minimum width of the visualization. Note that most visualizations do not support a width of less than 2. Default: 2.

__minSizeY__ - (Optional) The minimum height of the visualization. Note that most visualizations do not support a width of less than 2. Default: 2.

__bindings__ - (Optional) The data bindings used by the visualization. Whenever the visualization is created - either by selecting a dataset (in the __layouts__ property) or through the "Add Visualization" popup (in the __visualizations__ property) - it will use its data bindings to set is starting database, table, and fields. If no data binding is set for an option, the visualization will  use the first option in the appropriate dropdown. We suggest that you only configure bindings for visualization objects in the __layouts__ property.

The following bindings are available:

* __bind-title__ - The title displayed in the UI for the visualization
* __bind-database__ - The database
* __bind-table__ - The table
* __bind-date-field__ - The date field
* __bind-granularity__ - The date granularity for the Line Chart or Timeline
* __bind-x-axis-field__ - The x-axis field for the Bar Chart or Scatter Plot
* __bind-y-axis-field__ - The y-axis field for the Bar Chart or Scatter Plot
* __bind-group-field__ - The group field for the Aggregation Table
* __bind-aggregation__ - The aggregation type for the Aggregation Table or Bar Chart
* __bind-aggregation-field__ - The secondary aggregation field for the Aggregation Table
* __bind-tag-field__ - The tag field for the Text Cloud
* __bind-limit__ - The data record limit
* __bind-filter-field__ - The unshared filter field
* __bind-filter-value__ - The unshared filter value
* __bind-feed-name__ - The name of the News Feed (for the Network Graph, the name of the News Feed to update with node selections)
* __bind-feed-type__ - The type of the News Feed (for the Network Graph, the type of the News Feed to update with node selections)
* __bind-primary-title-field__ - The primary title field for the News Feed
* __bind-secondary-title-field__ - The secondary title field for the News Feed
* __bind-content-field__ - The content field for the News Feed
* __bind-config__ - A name for a Line Chart or Map corresponding to its lineCharts or mapLayers configuration
* __bind-start-field__ - The start field for the Gantt Chart
* __bind-end-field__ - The end field for the Gantt Chart
* __bind-color-field__ - The color field for the Gantt Chart
* __bind-row-title-field__ - The row title field for the Gantt Chart
* __bind-group-fields__ - A string of group fields separated by a comma for the Gantt Chart or Sunburst Chart
* __bind-selected-groups__ - A string of selected group fields separated by a comma for the Gantt Chart
* __override-start-date__ - The start date
* __override-end-date__ - The end date
* __graph-type__ - The type of Scatter Plot (scatter, heatmapScatter, histogramScatter)
* __sub-type__ - The line or marker type of the Scatter Plot (lines, markers, lines+markers)
* __bind-value-field__ - The field to use for the total value for the Sunburst Chart.
* __bind-arc-value__ - The value to display of the last arc in the Suburst Chart. Options:
count or total. Defaults to count.
* __bind-count-field__ - Deprecated.  Please use bind-group-field instead.
* __bind-head-field__ - Deprecated.  Please use bind-primary-title-field instead.
* __bind-name-field__ - Deprecated.  Please use bind-secondary-title-field instead.
* __bind-text-field__ - Deprecated.  Please use bind-content-field instead.
* __limit-count__ - Deprecated.  Please use bind-limit instead.
* __bind-attr-x__ - Deprecated.  Please use bind-x-axis-field instead.
* __bind-attr-y__ - Deprecated.  Please use bind-y-axis-field instead.

All visualizations except the Filter Builder, Line Chart, Map, Network Graph, and Scatter Plot use the __bind-database__ and __bind-table__ bindings.  All visualizations except the Filter Builder, Gantt Chart, Line Chart, Map, and Scatter Plot use the __bind-title__ binding.  The following visualizations use the listed bindings:

* Aggregation table: __bind-group-field__, __bind-aggregation__, __bind-aggregation-field__, __bind-filter-field__, __bind-filter-value__, __bind-limit__
* Bar Chart: __bind-x-axis-field__, __bind-y-axis-field__, __bind-aggregation__, __bind-limit__
* Gantt Chart: __bind-row-title-field__, __bind-start-field__, __bind-end-field__, __bind-color-field__, __bind-group-fields__, __bind-selected-groups__
* Line Chart: __bind-config__, __bind-granularity__
* Map: __bind-config__
* Network Graph: __bind-feed-name__, __bind-feed-type__
* News Feed: __bind-date-field__, __bind-primary-title-field__, __bind-secondary-title-field__, __bind-content-field__, __bind-feed-name__, __bind-feed-type__, __bind-filter-field__, __bind-filter-value__
* Ops Clock: __bind-date-field__
* Scatter Plot: __graph-type__, __sub-type__, __bind-x-axis-field__, __bind-y-axis-field__, __bind-limit__, __bind-filter-field__
* Sunburst: __bind-group-fields__, __bind-value-field__, __bind-arc-value__
* Text Cloud: __bind-tag-field__, __bind-filter-field__, __bind-filter-value__
* Timeline: __bind-date-field__, __bind-granularity__, __override-start-date__, __override-end-date__

## __Dashboard Options__
__gridsterColumns__ - (Optional) The width of the Neon Dashboard in gridster units.  Default:  6.

__gridsterMargins__ - (Optional) The margins for the visualizations in the Neon Dashboard in pixels.  Default:  10.

__hideNavbarItems__ - (Optional) Whether to hide the buttons in the navigation bar, including the “Choose Dataset” and “Add Visualization” buttons.  Default:  false.

__hideAdvancedOption__ - (Optional) Whether to hide all database, table, and field selection dropdowns in the options menus for all visualizations.  Default:  false.

__hideAddVisualizationsButton__ - (Optional) Whether to hide the "Add Visualizations" button. Default: false.

__hideErrorNotifications__ - (Optional) Whether to hide the error notification popups for all visualizations .  Default:  false.

__hideHeaders__ - (Optional) Whether to hide the headers containing the table name and options menu for all visualizations.  Default:  false.

__hideFilterStatusTray__ - (Optional) Whether to hide the filter status menu in the navigation bar. Default: false.

__hideCloseButton__ - (Optional) Whether to hide the close button for all visualizations. Default: false.

__showVideoOnLoad__ - (Optional) Whether to show the help video when a page is loaded. Default: false.

__showImport__ - (Optional) Whether to enable import in the navigation bar options menu. Default: false.

__showExport__ - (Optional) Whether to enable export in the navigation bar options menu and in the options menu for all visualizations. Default: true.

__translationKeys__ - (Optional) An object containing pairs of translation API names to an API key. The following APIs are currently supported:

* __google__

## __External Services Options__
Example:
```JSON
{
    "externalServices": {
        "configList": ["./config/services.json", "http://1.2.3.4:8080/config"],
        "imageDirectory": "./images",
        "fileProperties": {
            "url": "url",
            "name": "name",
            "image": "image",
            "services": "services"
        },
        "servicesMappings": {
            "bounds": "geobounds",
            "date": "daterange",
            "point": "geoloc",
            "tags": "hashtag",
            "custom_number_1": "id",
            "custom_string_1": "user"
        },
        "argsMappings": {
            "bounds": {
                "geobounds": {
                    "lat0": "minLat",
                    "long0": "minLon",
                    "lat1": "maxLat",
                    "long1": "maxLon"
                }
            },
            "date": {
                "daterange": {
                    "start": "startDate",
                    "end": "endDate"
                }
            },
            "point": {
                "geoloc": {
                    "lat": "latitude",
                    "long": "longitude"
                }
            },
            "tags": {
                "hashtag": "tags"
            },
            "custom_number_1": {
                "id": "custom_number_1"
            },
            "custom_string_1": {
                "user": "custom_string_1"
            }
        }
    }
}
```

__configList__ - The list of JSON configuration objects that contain registries of external intents-like services.  These objects can either be read from JSON files available through a local or remote web server or be returned in responses from HTTP requests.

__imageDirectory__ - The directory containing the images for the applications used in the links.  This directory can be located on either a local or remote web server.

__fileProperties__ - (Optional) An object containing the names of specific properties used for the applications in the JSON configuration:

* __url__: The name of the URL field containing the base URL of the application.  Default:  url
* __name__: The name of the application.  Default:  name
* __image__: The name of the image field containing the image for the application.  Default:  image
* __services__: The name of the object containing the list of available services for the application.

Example JSON configuration object for external services:
```JSON
{
  "Google Maps": {
    "url": "https://www.google.com/maps",
    "name": "Google Maps",
    "image": "google-maps.png",
    "services": {
      "geoloc": "@{{geoloc.lat}},{{geoloc.long}},12z",
      "geobounds": "@{{geobounds.lat0}},{{geobounds.long0}},12z"
    }
  },
  "Twitter": {
    "url": "https://twitter.com",
    "name": "Twitter",
    "image": "twitter.png",
    "services": {
      "hashtag": "hashtag/{{hashtag}}",
      "user": "{{user}}"
    }
  },
  "My Application": {
    "url": "http://my-application",
    "name": "My Application",
    "image": "my-application.png",
    "services": {
      "daterange": "?date={{daterange.start}},{{daterange.end}}",
      "geoloc": "?location={{geoloc.lat}},{{geoloc.long}}",
      "geobounds": "?bounds={{geobounds.lat0}},{{geobounds.long0}},{{geobounds.lat1}},{{geobounds.long1}}",
      "hashtag": "?hashtag={{hashtag}}",
      "id": "?id={{id}}",
      "user": "?user={{user}}"
    },
  }
}
```

__servicesMappings__ - An object containing Neon mappings and their equivalents from the "services" in the JSON configuration.  Note that multiple Neon mappings can refer to the same service.

__argsMappings__ - An object containing Neon mappings and the data expected by their equivalents from the "services" in the JSON configuration.  The data may be an object containing the service argument and its equivalent Neon mapping:
```JSON
{
    "externalServices": {
        "argsMappings": {
            "tags": {
                "hashtag": "tags"
            }
        }
    }
}
```
Alternatively, the data may be an object containing the service argument and another object containing properties of the service argument and their equivalent Neon mappings:
```JSON
{
    "externalServices": {
        "argsMappings": {
            "date": {
                "daterange": {
                    "start": "startDate",
                    "end": "endDate"
                }
            }
        }
    }
}
```
Each table can specify the Neon mappings for its own columns; please see [__Table Object Options__](#table-object-options) for details.  The following mappings are automatically derived from other Neon mappings and thus do not have to be specified in the Neon configuration file:
* __startDate__ - Derived from __date__
* __endDate__ - Derived from __date__
* __minLat__ - Derived from __latitude__
* __maxLat__ - Derived from __latitude__
* __minLon__ - Derived from __longitude__
* __maxLon__ - Derived from __longitude__

## __User-ALE Options__
__loggingUrl__ - (Optional) The url of the User-ALE logging server. Default: `http://192.168.1.100`

__toolName__ - (Optional) The name of your tool. Default: Neon Dashboard

__toolVersion__ - (Optional) The version of your tool. No default.

__elementGroups__ - (Optional) List of element groups used. Default:

```JSON
[
    "top",
    "map_group",
    "table_group",
    "chart_group",
    "query_group",
    "graph_group"
]
```

__workerUrl__ - (Optional) File location of the User-ALE worker file. Default: lib/user-ale/js/userale-worker.js

__debug__ - (Optional) Whether to log messages to the console. Default: false.

__sendLogs__ - (Optional) Whether to send logs to the __loggingUrl__. Default: false.

## __OpenCPU Options__
__enableOpenCpu__ - (Optional) Whether to enable OpenCPU. Default: false.

__enableLogging__ - (Optional) Whether to enable logging. Default: false.

__useAlerts__ - (Optional) Whether to use alerts. Default: false.

__enableAnomalyDetection__ - (Optional) Whether to enable anomaly detection. Default: false.

__enableStl2__ - (Optional) Whether to enable STL2 . Default: false.

__enableMmpp__ - (Optional) Whether to enable MMPP. Default: false.

__url__ - The OpenCPU url.

## __Help Options__
__guide__ - (Optional) File location of a guide to link to in the navigation bar help menu.

__video__ - (Optional) Location of a video to link to in the navigation bar help menu.

## __File Options__
__datasets__ - (Optional) List of JSON file locations containing an object with a __dataset__ property that has the same options as [__Dataset Object Options__](#dataset-object-options).

__layouts__ - (Optional) List of JSON file locations containing other layouts. Each file has the following properties:

* __name__: The name of the layout
* __layout__: List of visualization objects with the same properties as [__Visualization Object Options__](#visualization-object-options). Example:

```JSON
{
    "name": "earthquakes",
    "layout": [{
        "sizeX": 2,
        "sizeY": 2,
        "type": "timeline-selector",
        "bindings": {
            "bind-date-field": "'time'"
        }
    }, {
        "sizeX": 4,
        "sizeY": 2,
        "type": "query-results-table"
    }]
}

```




