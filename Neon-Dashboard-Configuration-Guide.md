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
* [__Map Configuration Options__](#map-configuration-options)
* [__Linky Configuration Options__](#linky-configuration-options)
* [__Option Object Options__](#option-object-options)
* [__Visualization Object Options__](#visualization-object-options)
* [__Multiple Layer Visualization Configuration__](#multiple-layer-visualization-configuration)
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
* __mapConfig__
* __linkyConfig__
* __options__

Please see [__Dataset Object Options__](#dataset-object-options) for details.

__layouts__ - An object containg names of visualization layouts each mapped to an array of visualization objects. These define the structure, orientation, and default options for visualizations in a dashboard. Layouts here are available for the objects in the __datasets__ property. Each visualization object has the following properties:

* __type__ (Required)
* __name__ (Optional)
* __icon__ (Optional)
* __sizeX__ (Optional)
* __sizeY__ (Optional)
* __bindings__ (Optional)
 
Undefined properties are set to their default values.  Please see [__Visualization Object Options__](#visualization-object-options) for details.

__visualizations__ - (Optional) An array of visualization objects that updates the objects in the default list of visualizations available through the "Add Visualization" button in the navigation bar. Each visualization object has the following properties:

* __type__ (Required)
* __name__ (Optional)
* __icon__ (Optional)
* __sizeX__ (Optional)
* __sizeY__ (Optional)
* __exclude__ (Optional)

Undefined properties are set to their default values.  Please see [__Visualization Object Options__](#visualization-object-options) for details.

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
        "mapConfig": {
            "myMap1": {
                "bounds" : {
                    "left": -180,
                    "bottom": -90,
                    "right": 180,
                    "top": 90
                }
            }
        }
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

__mapConfig__ - (Optional) An object that maps Map visualization names to configuration options each with the following properties:

* __bounds__

Please see [__Map Configuration Options__](#map-configuration-options) for details.

__linkyConfig__ - (Optional) Link configuration options for with the following properties:

* __mentions__
* __hashtags__
* __urls__
* __linkTo__

Please see [__Linky Configuration Options__](#linky-configuration-options) for details.

__options__ - (Optional) Miscellaneous configuration options with the following properties:

* __colorMaps__
* __mapBaseLayer__
* __checkForCoordinateValidation__

Please see [__Option Object Options__](#option-object-options) for details.

## __Database Object Options__
__name__ - The name of the database.

__prettyName__ - (Optional) A label for the database displayed in the UI. Default: The database __name__.

__tables__ - An array of table/collection objects each with the following properties:

* __name__
* __prettyName__
* __fields__
* __mappings__
* __enableRowSelection__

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

* __date__ - The date field used by the Timeline, Ops Clock, Line Chart, Graph, Filter Builder, News Feed, and Map.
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
* __graph_nodes__ - The nodes field used by the Graph.
* __graph_links__ - The links field used by the Graph.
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
    "icon": "Map64",
    "type": "map",
    "sizeX": 4,
    "sizeY": 4,
    "bindings": {
        "title": "myTitle"
    }
}
```

__type__ - The type of visualization:

* Aggregation Table:  __aggregationTable__
* Bar Chart:  __barChart__
* Data Table:  __dataTable__
* Gantt Chart:  __ganttChart__
* Filter Builder:  __filterBuilder__
* Line Chart:  __lineChart__
* Map:  __map__
* Network Graph:  __networkGraph__
* News Feed:  __newsFeed__
* Ops Clock:  __opsClock__
* Scatter Plot:  __scatterPlot__
* Suburst Chart:  __sunburstChart__
* Text Cloud:  __textCloud__
* Timeline:  __timeline__

__name__ - (Optional) A label for the visualization displayed in the "Add Visualization" popup and filters in the Filter Tray.

__icon__ - (Optional) The name of the icon for the visualization displayed in the "Add Visualization" popup.

__sizeX__ - (Optional) The starting width of the visualization. By default, the width is divided into 24 columns. Therefore, a visualization with a __sizeX__ of 6 would have a width of 1/3rd of the screen.

__sizeY__ - (Optional) The starting height of the visualization which is directly proportional to the width.

__exclude__ - (Optional) Whether to exclude the visualization from the list available through the "Add Visualization" popup.

__bindings__ - (Optional) The data bindings used by the visualization. Whenever visualizations are created (by loading a dashboard or dataset) they will use the data bindings defined in the __layouts__ property of the configuration file to set their starting database, table, fields, and other options. If no data binding is set for a database, table, or field, a visualization will use the first option in the appropriate dropdown (or no option). We suggest that you configure bindings for visualization objects in the __layouts__ property so the dashboard shows the desired data whenever the corresponding dataset is loaded.

The following bindings are available for all visualizations except the Filter Builder:

* __title__ - The title displayed in the UI for the visualization
* __unsharedFilterField__ - The unshared filter field
* __unsharedFilterValue__ - The unshared filter value

The following bindings are also available for specific visualizations:

* __aggregationField__ - The aggregation field for the Aggregation Table, Bar Chart, or Line Chart, used for non-count aggregation types
* __aggregationType__ - The aggregation type for the Aggregation Table, Bar Chart, or Line Chart (count, average, sum, max, min)
* __arcValue__ - The value to display of the last arc in the Suburst Chart. Options:
count or total. Defaults to count.
* __colorCode__ - The HTML color code to use for a Map points or cluster layer
* __colorField__ - The color field for the Gantt Chart or Map
* __config__ - An array containing the configuration of the data layers for a Line Chart or Map (Please see [__Multiple Layer Visualization Configuration__](#multiple-layer-visualization-configuration) for details)
* __contentField__ - The content field for the News Feed
* __database__ - The database for a single layer visualization
* __dataField__ - The data field for the Text Cloud
* __dateField__ - The date field
* __endField__ - The end field for the Gantt Chart
* __feedName__ - The name of the News Feed (for the Network Graph, the name of the News Feed to update with node selections)
* __feedType__ - The type of the News Feed (for the Network Graph, the type of the News Feed to update with node selections)
* __filterable__ - Whether a data layer in a multiple layer visualization is filterable by default
* __flagField__ - A boolean flag field for coloring and labeling nodes in the Network Graph
* __flagMode__ - The mode for the boolean flag field in the Network Graph (all, linked, result)
* __gradientColorCode[1-5]__ - The HTML color codes to use for a Map heatmap layer
* __granularity__ - The date granularity for the Line Chart or Timeline
* __groupField__ - The group field for the Aggregation Table, Bar Chart, or Line Chart
* __groupFields__ - A string of group fields separated by a comma for the Gantt Chart or Sunburst Chart
* __latitudeField__ - The latitude field for the Map
* __longitudeField__ - The longitude field for the Map
* __limit__ - The data record limit
* __lineColorCode__ - The HTML color code for lines in a Map nodes and arrows layer
* __lineColorField__ - The color field for lines in a Map nodes and arrows layer
* __lineSizeField__ - The color field for lines in a Map nodes and arrows layer
* __linkedNodeField__ - The field containing linked node IDs or arrays of node IDs for the Network Graph
* __linkedNameField__ - The field containing linked node names or arrays of node names for the Network Graph
* __linkedSizeField__ - The field containing linked node sizes or arrays of node sizes for the Network Graph
* __nameField__ - The node name field for the Network Graph
* __nodeColorCode__ - The HTML color code for nodes in a Map nodes and arrows layer
* __nodeColorField__ - The color field for nodes in a Map nodes and arrows layer
* __nodeField__ - The node ID field for the Network Graph
* __nodeSizeField__ - The color field for nodes in a Map nodes and arrows layer
* __overrideStartDate__ - The start date for the Timeline
* __overrideEndDate__ - The end date for the Timeline
* __popupFields__ - An array of fields to display in a popup in a Map cluster layer
* __primaryTitleField__ - The primary title field for the News Feed
* __rowTitleField__ - The row title field for the Gantt Chart
* __secondaryTitleField__ - The secondary title field for the News Feed
* __selectedGroups__ - A string of selected group fields separated by a comma for the Gantt Chart
* __show__ - Whether a data layer in a multiple layer visualization is shown by default
* __sizeField__ - The size field for the Map or Network Graph
* __sourceLatitudeField__ - The source latitude field for a Map nodes and arrows layer
* __sourceLongitudeField__ - The source longitude field for a Map nodes and arrows layer
* __targetLatitudeField__ - The target latitude field for a Map nodes and arrows layer
* __targetLongitudeField__ - The target longitude field for a Map nodes and arrows layer
* __startField__ - The start field for the Gantt Chart
* __subType__ - The line or marker type of the Scatter Plot (lines, markers, lines+markers)
* __table__ - The table for a single layer visualization
* __textField__ - The node text field for the Network Graph
* __tooltipDataLabel__ - The label for node data to show in tooltips in the Network Graph
* __tooltipFlagLabel__ - The label for flagged nodes to show in tooltips in the Network Graph
* __tooltipIdLabel__ - The label for node IDs to show in tooltips in the Network Graph
* __tooltipNameLabel__ - The label for node names to show in tooltips in the Network Graph
* __tooltipSizeLabel__ - The label for node sizes to show in tooltips in the Network Graph
* __tooltipSourceNameLabel__ - The label for source node names in links to show in tooltips in the Network Graph
* __tooltipTargetNameLabel__ - The label for target node names in links to show in tooltips in the Network Graph
* __tooltipSourceSizeLabel__ - The label for source node sizes in links to show in tooltips in the Network Graph
* __tooltipTargetSizeLabel__ - The label for target node sizes in links to show in tooltips in the Network Graph
* __type__ - The type of Map layer (points, cluster, heatmap, nodes and arrows) or Scatter Plot (scatter, heatmapScatter, histogramScatter)
* __valueField__ - The field to use for the total value for the Sunburst Chart.
* __xAxisField__ - The x-axis field for the Scatter Plot
* __yAxisField__ - The y-axis field for the Scatter Plot

The following visualizations use the listed bindings:

* Aggregation table: __groupField__, __aggregationType__, __aggregationField__, __limit__
* Bar Chart: __groupField__, __aggregationType__, __aggregationField__, __limit__
* Gantt Chart: __rowTitle-field__, __startField__, __endField__, __colorField__, __groupFields__, __selectedGroups__
* Line Chart: __config__, __granularity__
* Map: __config__
* Network Graph: __nodeField__, __nameField__, __sizeField__, __dateField__, __flagField__, __textField__, __linkedNodeField__, __linkedNameField__, __linkedSizeField__, __flagMode__, __tooltipIdLabel__, __tooltipDataLabel__, __tooltipNameLabel__, __tooltipSizeLabel__, __tooltipFlagLabel__, __tooltipSourceNameLabel__, __tooltipTargetNameLabel__, __tooltipSourceSizeLabel__, __tooltipTargetSizeLabel__, __feedName__, __feedType__
* News Feed: __dateField__, __primaryTitleField__, __secondaryTitleField__, __contentField__, __feedName__, __feedType__
* Ops Clock: __dateField__
* Scatter Plot: __type__, __subType__, __xAxisField__, __yAxisField__, __limit__
* Sunburst: __groupFields__, __valueField__, __arcValue__
* Text Cloud: __dataField__
* Timeline: __dateField__, __granularity__, __overrideStartDate__, __overrideEndDate__

## __Multiple Layer Visualization Configuration__
Example:

```JSON
"layouts": {
    "myLayout": [{
        "type": "lineChart",
        "bindings": {
            "config": [{
                "name": "myDataLayerName1",
                "database": "myDatabase",
                "table": "myTable",
                "dateField": "myDateField",
                "aggregationType": "count"
            },{
                "name": "myDataLayerName2",
                "database": "myDatabase",
                "table": "myTable",
                "dateField": "myDateField",
                "aggregationType": "sum",
                "aggregationField": "myAggregationField",
                "groupField": "groupField"
            }],
        }
    }]
}
```

Visualizations that have multiple data layers (the Line Chart and the Map) can have a __config__ binding containing an array of objects for each data layer to be created.  Each data layer object can have its own bindings as listed above.  The following visualizations use the following bindings for data layer objects in __config__:

* Line Chart:  __dateField__, __aggregationType__, __aggregationField__, __groupField__
* Map:  __type__, __limit__, __latitudeField__, __longitudeField__, __sourceLatitudeField__, __sourceLongitudeField__, __targetLatitudeField__, __targetLongitudeField__, __colorField__, __dateField__, __sizeField__, __colorCode__, __lineColorField__, __nodeColorField__, __lineSizeField__, __nodeSizeField__, __lineColorCode__, __nodeColorCode__, __gradientColorCode1__, __gradientColorCode2__, __gradientColorCode3__, __gradientColorCode4__, __gradientColorCode5__, __popupFields__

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
__enable__ - (Optional) If false, then User-ALE logging will be disabled, and the log messages will be ignored. Default: true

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
            "date-field": "'time'"
        }
    }, {
        "sizeX": 4,
        "sizeY": 2,
        "type": "query-results-table"
    }]
}

```
