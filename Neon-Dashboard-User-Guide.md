# __Neon Dashboard User Guide__

Version 1.1.5

Created by the Next Century Neon Development Team

## __Table of Contents__
* [__Neon Introduction__](#neon-introduction)
* [__Getting Started__](#getting-started)
* [__Definitions__](#definitions)
* [__Relations__](#relations)
* [__Neon Dashboard Navigation__](#neon-dashboard-navigation)
* [__Neon Dashboard Visualizations__](#neon-dashboard-visualizations)
* [__Aggregation Table__](#aggregation-table)
* [__Bar Chart__](#bar-chart)
* [__Data Table__](#data-table)
* [__Filter Builder__](#filter-builder)
* [__Line Chart__](#line-chart)
* [__Map__](#map)
* [__Network Graph__](#network-graph)
* [__News Feed__](#news-feed)
* [__Ops Clock__](#ops-clock)
* [__Scatter Plot__](#scatter-plot)
* [__Sunburst Chart__](#sunburst-chart)
* [__Text Cloud__](#text-cloud)
* [__Timeline__](#timeline)
* [__External Applications__](#external-applications)
* [__Limitations__](#limitations)

## __Neon Introduction__

The __Neon Framework__ provides middleware services to visualization developers.  The __Neon Dashboard__ provides a suite of visualizations built on the __Neon Framework__ for big data analysis.  Each visualization allows the user to interact with the data from a collection of specified databases (called a __dataset__).  The visualizations themselves are highly customizable and can be added to, removed from, and resized/rearranged within the dashboard to suit the user's own needs.  Users can set __filters__ through the visualizations to restrict the data that is displayed across all visualizations in the dashboard based on a specified database, table, field, and value (or range of values).  This key functionality provides users with enhanced capabilities to explore and evaluate the information contained within their data on-demand without the need for significant data pre-processing.

## __Getting Started__

To try an online demo of the Neon Dashboard, please go [here](http://neonframework.org/).

To run Neon on your own computer, please read the instructions in the [Neon Overview](https://github.com/NextCenturyCorporation/neon).

To build your own Neon visualization, please visit the [Neon Dashboard GitHub page](https://github.com/NextCenturyCorporation/neon-gtd).

To configure your Neon Dashboard, please read the [Neon Dashboard Configuration Guide](https://github.com/NextCenturyCorporation/neon-gtd/wiki/Neon-Dashboard-Configuration-Guide).

## __Definitions__

__Dataset__:  A dataset represents a group of one or more databases that are accessible through the Neon Dashboard.  Multiple datasets may be available through the dashboard but only one dataset may be active (viewed) at a time.

__Database__:  A database corresponds to a single data store connection.  Currently supported data stores include Elasticsearch indices, Mongo databases, and SparkSQL databases.  Please note that while data stores of different types may use different terminology (for example, Elasticsearch refers to an “index” instead of a “database”), Neon calls all of these databases for simplicity.

__Table:__  A table is a collection of related data within a data store.  Please note that while data stores of different types may use different terminology (for example, Elasticsearch refers to a “type” instead of a “table”), Neon calls all of these tables for simplicity.

__Record__:  A record is a single item from a table.

__Field__:  A field is a property of a record.  Some data stores may have a specified set of fields for all records in a table; others may allow records in a table to have different sets of fields.

__Filter__:  A filter is an operation that is applied to all data queries on one or more fields.  For example, a filter could be set on records from the Person table where the Age field is greater than 18.  Filters affect all visualizations in the dashboard viewing data from the same table(s).

__Unshared Filter__:  An unshared filter is a filter that affects only a single visualization.  Other visualizations in the dashboard viewing data from the same table(s) are not affected.  This can be helpful to compare two different groups of data using different visualizations which is impossible to do with a normal filter (since it would affect data in all of the visualizations).

![](https://cloud.githubusercontent.com/assets/10994382/12754588/c40d241a-c999-11e5-8c40-6c28deee2375.png)

*Two Aggregation Tables displaying earthquake data:  the one on the left has an unshared filter on Northern California (NC) while the one on the right has an unshared filter on Southern California (CI).*

## __Relations__

__Relations__ may be defined in the Neon Dashboard configuration file.  Each relation is a set of fields in the dataset which correspond to each other.  Setting a filter on one field in the relation causes the Neon Dashboard to set a filter on all fields in the relation simultaneously.  These additional filters keep the same operator and value but substitute the database, table, and field for those specified in the relation.  For instructions on how to configure relations, please read the [Neon Dashboard Configuration Guide](https://github.com/NextCenturyCorporation/neon-gtd/wiki/Neon-Dashboard-Configuration-Guide).

For example, the tables in a dataset might have a date field with the same time zone.  A user might want to set a filter on the date fields in all tables simultaneously in order to affect visualizations in the dashboard that are viewing different tables.  Configuring a relation on the date fields ensures that setting a filter on one date field will automatically set a filter on all date fields.

## __Neon Dashboard Navigation__

The __navigation bar provides__ multiple options that affect the entire dashboard.

![](https://cloud.githubusercontent.com/assets/10994382/12754576/c3ca848e-c999-11e5-8b08-59cbcb2546f4.png)

The __Dataset Configuration__ displays the name of the dataset currently active in the dashboard.  Click on the Dataset Configuration button to open a dropdown menu containing the list of known datasets.  Select a dataset from the menu to replace the current dataset and all existing visualizations with the selected dataset and its visualizations.  Select __Custom...__ to open a popup with options to create a new dataset using one or more databases accessible to the server running Neon.

![](https://cloud.githubusercontent.com/assets/10994382/12754559/c36d31f8-c999-11e5-9f62-579b722144a2.png)

Click on the __Add Visualization__ button to open a popup containing a list of all the available visualizations.  Select an item from the list to add a new visualization of that type to the dashboard.  Please note that this button may be made unavailable through the dashboard configuration.

For more information on how to define the list of visualizations which are available in the Neon Dashboard, please see the Neon Dashboard Configuration Guide on how to configure [Visualizations](https://github.com/NextCenturyCorporation/neon-gtd/wiki/Neon-Dashboard-Configuration-Guide#visualization-object-options).

![](https://cloud.githubusercontent.com/assets/10994382/12754556/c356691e-c999-11e5-8625-57b0cbf170a0.png)

The __Filter Tray__ displays the number of filters currently set in visualizations throughout the dashboard.  Click on the Filter Tray button to open a dropdown menu containing the list of set filters.  Select the trashcan icon next to a filter in order to remove that filter from the dashboard.  Please note that this button may be made unavailable through the dashboard configuration.

![](https://cloud.githubusercontent.com/assets/10994382/12754564/c38b2b18-c999-11e5-936d-9fe3707c65a3.png)

Click on the __Options__ button to open a dropdown menu containing the different options available for the dashboard, including changing the color theme.  If made available through the dashboard configuration, users can also import or export data.

![](https://cloud.githubusercontent.com/assets/10994382/12754579/c3e52f28-c999-11e5-9c5d-22f0b3b2d3f1.png)

Click on the __Help__ button to open a dropdown menu containing the available help resources (like a user guide or tutorial video) that are made available through the dashboard configuration.

Click on the __Powered by Neon__ button to open a popup containing a Neon description, weblinks and version.

## __Neon Dashboard Visualizations__

The following __visualizations__ are available through the Neon Dashboard:

* [__Aggregation Table__](#aggregation-table)
* [__Bar Chart__](#bar-chart)
* [__Data Table__](#data-table)
* [__Filter Builder__](#filter-builder)
* [__Line Chart__](#line-chart)
* [__Map__](#map)
* [__Network Graph__](#network-graph)
* [__News Feed__](#news-feed)
* [__Ops Clock__](#ops-clock)
* [__Scatter Plot__](#scatter-plot)
* [__Sunburst Chart__](#sunburst-chart)
* [__Text Cloud__](#text-cloud)
* [__Timeline__](#timeline)

Each visualization is described in detail below.  The configurations for the visualizations available through the dashboard are listed in the following section.

To __resize__ a visualization, click and drag on its side or bottom edge or one of its corners.  To __move__ a visualization, hover over its top edge and click and drag on the __gray drag handle__ that appears.  The drag handle for each visualization also contains the Grow, Delete, Move to Top, and Move to Bottom buttons.  Click the __green Grow__ button to make the visualization expand or contract to fill more or less of the dashboard.  Click the __red Delete (X)__ button to remove the visualization from the dashboard.  Click the __green Move to Top__ or __green Move to Bottom__ button to make the visualization move to the top or bottom of the dashboard as if it was moved by clicking and dragging.

### __Aggregation Table__

![](https://cloud.githubusercontent.com/assets/10994382/12754562/c3826bae-c999-11e5-8059-33ed098835c3.png)

The __Aggregation Table__ visualization displays __aggregations of grouped data__ in a __tabular view__.  Each row represents a unique value (__group__) from the selected __group field__ and its corresponding __aggregated value__.  The aggregated value can be either the __count__ of the occurrences of the group or the __minimum__ or __maximum__ item from the selected __aggregation field__.  Click on a column header to __sort__ the column toggling between ascending and descending.  By default, the Aggregation Table has a __group limit__ of __5000__, restricting the data it displays to the __largest 5000 groups__.

Click on a row to set a __filter__ on the group for that row.  A __filter notification__ will appear in the visualization and the other rows in the Aggregation Table will be grayed out.  Setting a filter causes other visualizations in the dashboard to update based on the filter's parameters.  Click on the __Delete (X)__ button in the filter notification to remove the filter and cause other visualizations to update again.  Click on a different row to change the filter to the group for that row.

Click on the gear icon in the upper-right corner to open the __Aggregation Table's options menu__.  Change the __database__, __table__, __group field__, __aggregation__, and (if aggregation is set to minimum or maximum) __aggregation field__ to recreate the Aggregation Table with data from the selected source.  Under __Unshared Filter__, select a __field__ and __value__ and click on the Refresh button to add an __unshared filter__ and recreate the Aggregation Table with data using that filter.  Change the __group limit__ and click on the __Refresh__ button to recreate the Aggregation Table using the new limit.  If enabled through the dashboard configuration, click on the __Export to File__ button to download the Aggregation Table data.

### __Bar Chart__

![](https://cloud.githubusercontent.com/assets/10994382/12754558/c365596a-c999-11e5-92b4-5e074f1b3df4.png)

The __Bar Chart__ visualization plots __aggregations of grouped data__ as scaled __bars__.  Each bar represents a unique value (__group__) from the selected __group field__ and its corresponding __aggregated value__.  The aggregated value can be either the __count __of the occurrences of the group or the __sum__ or __average__ value from the selected __aggregation field__.  By default, the Bar Chart has a __group limit__ of __100__, restricting the data it displays to the __largest 100 groups__.  Hover over a bar to show a __tooltip__ containing the group and aggregated value represented by that bar.

Click on a bar to set a __filter__ on the group for that bar.  A __filter notification__ will appear in the visualization and the other bars in the Bar Chart will be grayed out.  Setting a filter causes other visualizations in the dashboard to update based on the filter's parameters.  Click on the __Delete (X)__ button in the filter notification to remove the filter and cause other visualizations to update again.  Click on a different bar to change the filter to the group for that bar.

Click on the __gear icon__ in the upper-right corner to open the __Bar Chart's options menu__.  Change the __database__, __table__, __group field__, __aggregation__, and (if aggregation is set to sum or average) __aggregation field__ to recreate the Bar Chart with data from the selected source.  Change the __group limit__ and click on the __Refresh__ button to recreate the Bar Chart using the new limit.  If enabled through the dashboard configuration, click on the __Export to File__ button to download the Bar Chart data.

### __Data Table__

![](https://cloud.githubusercontent.com/assets/10994382/12754561/c382bd34-c999-11e5-8e2d-5c4e293f8fde.png)

The __Data Table__ visualization displays __raw data__ in a __tabular view__.  Each __row__ is a __record__ in the data and each __column__ is a __field__.  By default, the Data Table has a __record limit__ of __5000__, restricting the data it displays to the __first 5000 records__ based on the selected __sort order__ and __sort field__.  Any __URLs__ in the records will be __hyperlinked__ and, when clicked, open in a new browser tab.

Click on the __Toolbox__ button to open the __Toolbox Panel__ listing all of the columns available for the Data Table.  In the Toolbox Panel, click on the checkbox next to a column to remove that column from (or add a removed column back to) the Data Table, or click and drag a column to reorder that column in the Data Table.  Click on the Toolbox button again to close the Toolbox Panel.

If enabled through the dashboard configuration, a Data Table showing records that contain a __latitude field__ and __longitude field__ can __highlight__ records as points in a Map visualization.  To do so, click on a row in the Data Table to show a __star__ in the Map corresponding to the latitude and longitude for that record.  Click on the record again to remove the star from the Map.  

Click on the __gear icon__ in the upper-right corner to open the __Data Table's options menu__.  Change the __database__ or __table__ to recreate the Data Table with data from the selected source.  Under __Sort By Field__, change the __field__ and __order__ in which to sort the data.  Change the __record limit__ and click on the __Refresh__ button to recreate the Data Table using the new limit.  If enabled through the dashboard configuration, click on the __Export to File__ button to download the Data Table data.

### __Filter Builder__

![](https://cloud.githubusercontent.com/assets/10994382/12754560/c371da00-c999-11e5-8caf-cb324a604484.png)

The __Filter Builder__ visualization allows users to set __custom filters__ on their data.  Unlike other visualizations, the Filter Builder does not connect to a single database or table; users specify the database and table each filter affects.  The Filter Builder lists all filters it creates as individual __filter rows__; the last row in the list is an empty filter row for new filters.

To add a new __filter__, select the __database__, __table__, __field__, __operator__, and __value__ for the filter in the empty filter row and click on the __Add (+)__ button.  For a __date field__, a button will be shown for the value instead of a text field; click on this button to display a __calendar__ and select the value for the date.  Once a filter is added, the Filter Builder will display a new filter row for another filter.  To __replace__ an existing filter, change the values in the filter row and click on the __Refresh__ button in that filter row.  To __delete__ an existing filter, click on the __Delete (X)__ button in that filter row.

By default, data affected by multiple filters from the Filter Builder must fulfill the conditions of __all filters__.  To change this setting so that data must only fulfill the conditions of __one or more filters__, click on the __OR__ button in the top-right corner of the visualization.  To change this setting back, click on the __AND__ button.  To remove all filters from the Filter Builder simultaneously, click on the __Reset Filter Builder__ button.

Please note that filters other visualizations have set will be displayed in those visualizations and not in the Filter Builder.  The Filter Builder only manages the filters it creates.

### __Line Chart__
 
![](https://cloud.githubusercontent.com/assets/10994382/12754565/c38d4790-c999-11e5-8103-94e18e10523b.png)

![](https://cloud.githubusercontent.com/assets/10994382/12754563/c388529e-c999-11e5-95b2-4dd836af654e.png)

*__Top__:  A Line Chart containing a chart with a line for a single (combined) group.  __Bottom__:  A Line Chart containing a chart with multiple colored lines for different groups.*

The __Line Chart__ visualization plots __aggregations of grouped data over time__ as __lines__.  The Line Chart can have one or more __charts__ each containing data from a single __table__.  Each chart can be configured to show either __multiple lines__ which each represent a unique value (__group__) from the selected __group field__ or a __single line__ which represents the combined data from the table (a single __group__).  Each line contains one or more __points__ that correspond to a specific __date__ along the __x-axis__ and a specific __aggregated value__ along the __y-axis__.  The aggregated values can either be the __count__ of the occurrences of the group or the __sum__, __average__, __minimum__, or __maximum__ value from the selected __aggregation field__.

Hover over a point to show a __tooltip__ containing the group, date, and aggregated value represented by that point as well as trigger a __gold highlight__ on that date in all Line Charts and Timelines.  Highlighting a date may cause other Map or Network Graph visualizations to recreate themselves to display only data that occurred on that date.  Click on the __Legend__ button to open the legend and view the list of charts.  Click on a chart in the list to show the groups for that chart.  Click on a group in the list to __hide or show__ that group which recreates the chart with new axes.  Click on the Legend button again to close the legend.

Click and drag on the Line Chart to set a __date filter__ on the selected __date range__ (between where you click and release).  A __filter notification__ will appear in the visualization and the Line Chart will recreate each chart to only show data within the date filter.  Setting a filter causes other visualizations in the dashboard to update based on the filter's parameters.  Click on the __Delete (X)__ button in the filter notification to remove the filter and cause other visualizations to update again.

Click on the __gear icon__ in the upper-right corner to open the __Line Chart's options menu__.  Change the __Date Granularity__ setting of the charts (__day__ or __hour__) and whether to __Show Trendlines__ in the charts.  The menu also lists each chart by name and its set of action buttons.  Click on the __Visibility__ button to __hide or show__ a chart.  Click on the __Filtering__ button to __enable or disable filtering__ for the chart:  when filtering is disabled, the chart will ignore the date range restriction of the date filter.  Click on the __Edit__ button to show the list of options needed to create the chart, including the __chart name__, __database__, __table__, __date field__, __group field__, __aggregation__, and __aggregation field__.  Click on the __Save__ button to hide the list of options and recreate the chart using the new options.  Click on the __Delete__ button to remove the chart from the Line Chart.  If enabled through the dashboard configuration, click on the __Export to File__ button to download the Line Chart data.

![](https://cloud.githubusercontent.com/assets/10994382/12754573/c3c60238-c999-11e5-8170-1851f385f641.png)

_Example of editing a chart in the options menu._

![](https://cloud.githubusercontent.com/assets/10994382/12754566/c392a3c0-c999-11e5-9494-ba7a04712e4b.png)

*Options menu buttons from left to right:  Visibility, Filtering, Edit/Save, Delete.*

### __Map__

![](https://cloud.githubusercontent.com/assets/10994382/12754571/c3c0ef3c-c999-11e5-8684-cc5e1116e5e7.png)

![](https://cloud.githubusercontent.com/assets/10994382/12754568/c3a90e44-c999-11e5-86bf-fb2d1b6e3597.png)

*__Top__:  A Map containing a points layer.  __Bottom__:  A Map containing a heatmap layer.*

The __Map__ visualization charts __geographic data__ on a __world map__.  The Map has a __base layer__ illustrating the geography of the world.  The Map can have one or more __data layers__ which each contain data from a single __table__.  The appearance of each data layer changes based on the Map's current __zoom level__.  Each data layer has a __data limit__ specified in its configuration that restricts the amount of data from its table that it can display in the Map.  The __name__ of each data layer and whether that layer has reached its data limit are displayed in the upper-right corner of the visualization.

The Map supports four different types of data layers:

- A __points layer__ displays each of its data records as an individual point on the map.  Points can be colored based on their value in a specified field in the table.  Click on a point to show a __popup__ containing the __raw data__ for the record represented by that point.
- A __cluster layer__ displays __cluster points__ on the map that each represent one or more data records near the cluster's location.  Each cluster is labelled with the number of records it represents.  Click on a cluster to show a __popup__ containing the fields specified in the layer's configuration.
- A __heatmap layer__ displays a __colored gradient__ across the map symbolizing the quantity of data records over the geographic region.  By default, the gradient goes from blue to red:  areas that are shown in red or orange contain many data records while areas that are shown in green or blue contain very few data records.  Areas that are not colored contain no data records.
- A __nodes and arrows layer__ displays each of its data records as two points on the map connected by an arrow.  Each record must contain two sets of latitude fields and longitude fields representing the __source__ and __target__ points.

Click and drag the Map to move (__pan__) the Map.  Use the mouse wheel or click on the __green Zoom (+) / (–)__ buttons to change the __zoom level__ of the Map.  Click on the __Legend__ button to open the legend and view the list of point and cluster layers.  Click on a layer in the list to open the legend for that layer.  Click on the Legend button again to close the legend.

While holding the __SHIFT__ key, click and drag a __bounding box__ over the area of the Map to set a __map filter__ on that area.  A __filter notification__ will appear in the visualization and each data layer will automatically update itself based on the coordinates of the map filter.  Setting a filter causes other visualizations in the dashboard to update based on the filter's parameters.  Click on the __Delete (X)__ button in the filter notification to remove the filter and cause other visualizations to update again.

![](https://cloud.githubusercontent.com/assets/10994382/12754569/c3b026de-c999-11e5-92c8-0d6c15ab92d6.png)

*Example of editing a map layer in the options menu.*

Click on the __gear icon__ in the upper-right corner to open the __Map's options menu__.  Click on the __Reset Map View__ button to the move the Map to its __default position and zoom level__, the __Light__ and __Dark__ buttons to change the color of the __Base Layer__, or the __Add a New Layer__ button to __add a new data layer__.  The menu also lists each data layer by name and its set of action buttons.  Click on the __Visibility__ button to __hide or show__ a data layer.  Click on the __Filtering__ button to __enable or disable filtering__ for the data layer:  when filtering is disabled, the data layer will ignore the bounding box restriction of the map filter.  Click on the __Edit__ button to show the list of options needed to create the data layer, including the __layer name__, __layer type__, __data limit__, __database__, __table__, __latitude field__, __longitude field__, and other options specific to the layer type such as __size__ or __color__.  Click on the __Save__ button to hide the list of options and recreate the data layer using the new options.  Click on the __Delete__ button to remove the data layer from the Map.  If enabled through the dashboard configuration, click on the __Export to File__ button to download the Map data.

![](https://cloud.githubusercontent.com/assets/10994382/12754566/c392a3c0-c999-11e5-9494-ba7a04712e4b.png)

*Options menu buttons from left to right:  Visibility, Filtering, Edit/Save, Delete.*

### __Network Graph__

![](https://cloud.githubusercontent.com/assets/10994382/12754574/c3c7bc5e-c999-11e5-8248-082d78889650.png)

The __Network Graph__ visualization displays __networks of connected data__ as a __directed graph__.  Each __record__ from a single __table__ is represented as a circle (__node__) and lines (__links__) connecting the record's node to other nodes; a set of nodes that is linked together is called a __network__.  By default, the Network Graph has a __data limit__ of __500,000__, restricting the data it displays to the __first 500,000 records__ from the table.

The __node field__ determines the node that is created while the __linked node(s) field__ (which can be either a __single value__ or a __list of values__) determines the links that are created connecting the new node with nodes from other records.  If the __linked node(s) field__ lists one or more nodes that __do not exist__ in the data, __additional nodes__ will be created as necessary.  A __name field__, __size field__, __date field__, __flag field__, and/or __text field__ can be specified for the nodes to change their color, size, and tooltip information.

For example, the Network Graph could show the following data table:

<table>
<tr><th>Name</th><th>Friends</th></tr>
<tr><td>Alice</td><td>Bob, Carol</td></tr>
<tr><td>Bob</td><td>Alice, Carol</td></tr>
<tr><td>Carol</td><td>Alice, Bob</td></tr>
<tr><td>Eve</td></td><td></tr>
<tr><td>Matthew</td><td>Thomas</td></tr>
</table>

The __node field__ is __Name__ and the __linked node(s) field__ is __Friends__.  The graph would display three networks:  one containing nodes for Alice, Bob, and Carol with two-directional links to each other, one containing a node for Eve with no links, and one containing nodes for Matthew and Thomas with a one-directional link to each other.  The node for Thomas will be colored in __orange__ because the record for Thomas is not present in the data (the node was created because the record for Matthew is connected to Thomas through its __linked node(s) field__).

Click on the __Load Network__ button to load the network graph using the current set of filters.  Please note that this may take a long time and is not suggested on large datasets until one or more filters have been set to reduce the amount of data.

The following options are available through toggle buttons at the top of the visualization:

The __Hide/Show Simple Networks__ option determines whether __simple networks__ are displayed in the graph.  A simple network is a network containing a single node (with no links), a single cluster (see clustering below), two nodes with a single link, or two clusters with a single link.  Such networks may improve data exploration by reducing clutter in the graph.
The __Clustering__ option determines whether __clustering__ is enabled in the graph.  While clustering, multiple nodes that have only one or two links which connect to the same set of nodes will be combined into a single __purple__ node (__cluster__).  Clusters are sized and labelled based on the number of nodes they represent.  Clustering may improve data exploration by reducing clutter in the graph as well as improving visualization performance.
The __Auto-Reload__ option determines whether the graph is automatically recreated whenever a filter is set in another visualization.  If this option is disabled, the user must click on the Load Network button to manually load the graph as desired.

Hover over a node or link to show a __tooltip__ containing the information about that node as well as __highlight__ that node's or link's network by making the other networks more transparent.  The __labels__ used in the tooltip can be configured through the dashboard configuration.

![](https://cloud.githubusercontent.com/assets/10994382/12754575/c3c83e54-c999-11e5-9a1e-4ea3bb797751.png)

*An example of hovering over the green node.*

Click on a node to __select__ that node or click on a link to __select__ the nodes connected by the link.  Clicking on a cluster selects all the nodes represented by the cluster.  Nodes that are selected (or hovered over) are colored __green__.  Selecting one or more nodes causes a __notification__ to appear and the Load Network button to change to the __Load Selected Network__ button.  Click on the Load Selected Network button to recreate the graph displaying only the selected nodes and the nodes to which they are connected by a single link.  Click on the __Deselect (X)__ button in the notification to deselect all nodes.  If enabled through the dashboard configuration, selecting one or more nodes can cause a News Feed visualization to display only data corresponding to the selected node(s).

Click on the __gear icon__ in the upper-right corner to open the __Network Graph's options menu__.  Change the __database__, __table__, __node field__, __name field__, __size field__, __linked node(s) field__, __linked node(s) name field__, __linked node(s) size field__, __date field__, __flag field__, or __text field__ to recreate the Network Graph with data from the selected source.  Change the __data limit__ and click on the __Refresh__ button to recreate the Network Graph using the new limit.  If enabled through the dashboard configuration, click on the __Export to File__ button to download the Network Graph data.

### __News Feed__

![](https://cloud.githubusercontent.com/assets/10994382/12754580/c3e6e2b4-c999-11e5-9e40-7f1263261bf4.png)

The __News Feed__ visualization lists __summarized information__ from __chronological data__.  Each __news item__ in the News Feed represents a __record__ from a single __table__ and contains the values of selected fields from that record.  News items are __sorted__ by the __date field__ and contain a __content field__ as well as (optionally) a __primary title field__ and a __secondary title field__.  By default, the News Feed has a __news limit__ of __50__, restricting the data it displays to the __first 50 records__ in the table based on the __sort order__ and __date field__.  Scroll down on the News Feed to load the next set of news items.

Click on the __gear icon__ in the upper-right corner to open the __News Feed's options menu__.  Change the __database__, __table__, __primary title field__, __secondary title field__, __date field__, or __content field__ to recreate the News Feed with data from the selected source.  Under __Unshared Filter__, select a __field__ and __value__ and click on the __Refresh__ button to add an __unshared filter__ and recreate the News Feed with data using that filter.  Change the __news limit__ and click on the __Refresh__ button to recreate the News Feed using the new limit.  If either are enabled through the dashboard configuration, click on the __Show Translation__ button to translate the items in the News Feed or the __Export to File__ button to download the News Feed data.

### __Ops Clock__

![](https://cloud.githubusercontent.com/assets/10994382/12754581/c3e92858-c999-11e5-9beb-63d793f20cd6.png)

The __Ops Clock__ visualization displays __time data grouped by hour and day-of-week__ in a __circular chart__.  Each section of the chart (__bucket__) represents a specific __hour__ and __day-of-week__.  Buckets are colored with a __gradient__ based on the number of __records__ from a single __table__ that occur at that time:  the background color (white or dark gray) symbolizes few or no records while the main theme color (green) symbolizes a plurality of records compared to other buckets.

Click on the __gear icon__ in the upper-right corner to open the __Ops Clock's options menu__.  Change the __database__, __table__, or __date field__ to recreate the Ops Clock with data from the selected source.  If enabled through the dashboard configuration, click on the __Export to File__ button to download the Ops Clock data.


### __Scatter Plot__

![](https://cloud.githubusercontent.com/assets/10994382/12754577/c3dbaa3e-c999-11e5-9526-3b6467699d3c.png)

![](https://cloud.githubusercontent.com/assets/10994382/12754582/c3ed3b32-c999-11e5-8bb6-8dfd46df9db5.png)

*__Top__:  A traditional scatter plot.  __Bottom__:  A histogram scatter plot.*

The __Scatter Plot__ draws data as __points__ in a __two-dimensional plot__.  Each __record__ from a single __table__ is plotted as an individual point based on the selected __x-axis field__ and __y-axis field__.  Hover over a point to show __lines__ that identify the values corresponding to the point along each axis.

Click and drag a __bounding box__ over the plot to __zoom-in__ on that area and reduce the __x-axis range__ and __y-axis range__ to the values selected in the bounding box.  This will recreate the plot to display only points within the new x-axis range and y-axis range.  Alternatively, click on the __Zoom In__ button in the upper-right corner of the plot to __zoom-in__ on the center of the plot.  The __zoom-in__ action will also set a __filter__ on the x-axis range and y-axis range in the data.  Setting a filter causes other visualizations in the dashboard to update based on the filter's parameters.  Click on the __Zoom Out__ button in the upper-right corner of the plot to to remove the filter, recreate the original plot and cause other visualizations to update again.

Three types of Scatter Plot are available:

- A traditional __scatter plot__ draws each data record as an individual point.
- A __heatmap scatter plot__ draws a __colored gradient__ over the plot symbolizing the quantity of data records in a continuous area. The gradient goes from green to red:  areas that are shown in red contain many data records while areas that are shown in green contain very few data records.  Areas that are not colored contain no data records.
- A __histogram scatter plot__ draws a __colored grid__ of squares (__buckets__) across the plot symbolizing the quantity of data records over the plot in each bucket. The color of the buckets goes from green to red: buckets that are shown in red contain many data records while buckets that are shown in green contain very few data records.  Buckets that are not colored contain no data records.

Click on the __gear icon__ in the upper-right corner to open the __Scatter Plot's options menu__.  Change the __database__, __table__, __x-axis field__, or __y-axis field__ to recreate the Scatter Plot with data from the selected source.  Change the __type__ of the Scatter Plot to recreate the Scatter Plot using the selected type.  Change the __points limit__ and click on the __Refresh__ button to recreate the Scatter Plot with the new limit.  The points limit will restrict the amount of data that the Scatter Plot can show from its table.  The points limit is optional; clear the points limit and click on the Refresh button to remove the limit and allow the Scatter Plot to show all of the data from its table.

### __Sunburst Chart__

![](https://cloud.githubusercontent.com/assets/10994382/12754578/c3dd9ce0-c999-11e5-910a-0e2432fe6566.png)

![](https://cloud.githubusercontent.com/assets/10994382/12754586/c3fb0fb4-c999-11e5-97a4-488218e27be2.png)

*__Top__:  A Sunburst Chart showing the networks (Net) of earthquake activity.  __Bottom__:  A Sunburst Chart showing the type (Type) of earthquake activity for each network (Net).*

The __Sunburst Chart__ visualization displays __grouped hierarchical data__ in __concentric circles__.  Each __ring__ represents a __field__ from a single __table__ separated into __segments__ by unique values (__groups__).  Segments of a ring have a __hierarchical relationship__ to their __parent segments__ in the __inner rings__.  Hover over a ring in the chart to show a __tooltip__ containing the group represented by that segment and the __count__ of the value of the selected __count field__ in the data.  Click on a segment to __hide__ the other segments in that ring; click on the center (__root__) of the chart to __show__ the hidden segments of the inner ring.  Hover over the name of a ring field above the chart to show a __Remove (X)__ button; click on this button to remove the ring.

Click on the __gear icon__ in the upper-right corner to open the __Sunburst Chart's options menu__.  Change the __database__, __table__, or __count field__ to recreate the Sunburst Chart with data from the selected source.  Under __Add a Ring__, select a __field__ to add it as a __new ring__ to the chart.  If enabled through the dashboard configuration, click on the __Export to File__ button to download the Sunburst Chart data.

### __Text Cloud__

![](https://cloud.githubusercontent.com/assets/10994382/12754584/c3f48f36-c999-11e5-85b2-d6be14ea2f74.png)

The __Text Cloud__ visualization lists __text data aggregated and ordered by frequency__.  The __text items__ are extracted from a single __table__ based on the selected __data field__ (which can be either a __single value__ or a __list of values__).  The visualization displays the __top 40 text items__ in descending frequency; items that are the most frequent appear first and in larger font.  Hover over an item to show a __tooltip__ containing that item's __frequency__.

Click on a text item to set a __filter__ on that item.  A __filter notification__ will appear in the visualization and the Text Cloud will automatically update its data based on the filter.  While a filter is set, the Text Cloud will only display text items that appear in the data record alongside the filtered item.  Setting a filter causes other visualizations in the dashboard to update based on the filter's parameters.  Click on the __Delete (X)__ button in the filter notification to remove the filter and cause other visualizations to update again.  Click on __additional text items__ to set filters on those items.

Click on the __gear icon__ in the upper-right corner to open the __Text Cloud's options menu__.  Change the __database__, __table__, or __data field__ to recreate the Text Cloud with data from the selected source.  Under __Unshared Filter__, select a __field__ and __value__ and click on the __Refresh__ button to add an __unshared filter__ and recreate the Text Cloud with data using that filter.  If filtering on __multiple text items__, change whether the data must contain items from __All Filters__ or from __Any Filters__ through the __Show Records With__ option.  If either are enabled through the dashboard configuration, click on the __Show Translation__ button to translate the items in the Text Cloud or the __Export to File__ button to download the Text Cloud data.

### __Timeline__

![](https://cloud.githubusercontent.com/assets/10994382/12754585/c3fe124a-c999-11e5-91e4-7a9de095f340.png)

![](https://cloud.githubusercontent.com/assets/10994382/12754587/c401aff4-c999-11e5-9e08-9cec35949450.png)

*__Top__:  A Timeline.  __Bottom__:  A Timeline with a date filter displaying a Focus Timeline.*

The __Timeline__ visualization plots __time data__ as a __histogram__.  The time data is extracted from a single __table__ and is aggregated in __chronological order__ as __bars__ based on the selected __date granularity__.  The numbers of __valid and invalid records__ are shown at the top and the __date range__ is shown in the __Date Filter__ button.  Hover over a bar to show a __tooltip__ containing the __count__ of data on that date as well as trigger a __gold highlight__ on that date in all Timelines and Line Charts.  Highlighting a date may cause other Map or Network Graph visualizations to recreate themselves to display only data that occurred on that date.

Click on the __Date Filter__ button to display a __dropdown__ containing two __calendars__.  Select the __start date__ for the __date range__ of the __date filter__ in the left calendar and the __end date__ in the right calendar.  Click on the __Save__ button to close the dropdown and set the requested date filter.  Click on the __Cancel__ button to close the dropdown without setting or changing the filter.

Alternatively, click and drag on the Timeline to set a __date filter__ on the selected __date range__ (between where you click and release).

Either way, a __filter notification__ will appear in the visualization and the __number of records__ and __date range__ will update based on the date filter.  The parts of the Timeline that are outside the date range will be grayed out.  The Timeline itself will shrink and the __Focus Timeline__ will appear in place above the Timeline displaying only the data within the date filter.  Setting a filter causes other visualizations in the dashboard to update based on the filter's parameters.  Click on the __Delete (X)__ button in the filter notification to remove the filter and cause other visualizations to update again.

Click on the __gear icon__ in the upper-right corner to open the __Timeline's options menu__.  Change the __database__, __table__, or __date field__, to recreate the Timeline with data from the selected source.  Change the settings for the __Date Granularity__ of the Timeline data (__hours__, __days__, __months__, or __years__), when to __Show the Focus Timeline__ (__on filter__, __always__, or __never__), and whether to __show__ the __Animation Controls__.  If it is enabled through the dashboard configuration, click on the __Export to File__ button to download the Timeline data.

If enabled through the settings in the Timeline's options menu, the __Animation Controls__ allow the user to __animate the data over time__.  Click on the __Play__ button to start the animation:  a __gold highlight__ will appear on the first date in the Timeline (as if you hovered over that date), then move to the second, then the third, and so on.  When the animation reaches the end of the Timeline it will __loop__ back to the start.  Click on the __Pause__ button to pause the animation, the __Resume__ button to resume playing the animation, and the __Stop__ button to stop the animation.  Click on the __Step__ button to pause the animation and advance the highlight to the next date.  If a __date filter__ is set, the animation will only play through the __date range__ of the filter, ignoring dates outside the range.

## __External Applications__

![](https://cloud.githubusercontent.com/assets/10994382/12754570/c3b21f48-c999-11e5-9f3f-98400a3e46fd.png)

*A link icon for opening external applications and services.*

The Neon Dashboard can be configured to link from its visualizations to one or more __external applications__ accessible through the browser.  Each link is generated based on the types of data available in the dataset:  for example, a user could open Google Maps using the coordinates from a point in a Map or Twitter using a Twitter username from an Aggregation Table or News Feed.  If this feature is enabled through the dashboard configuration, look for the __link icon__ (see image above) throughout the dashboard in __filter notifications__, __tabular views__, and the News Feed.  Click on a link icon to open a __popup__ containing a list of the available external applications.  Click on an application in the list to open it in a new browser tab.

![](https://cloud.githubusercontent.com/assets/10994382/12754557/c363f93a-c999-11e5-8753-78b85ff2837c.png)

For more information on how to enable external applications available in the Neon Dashboard, please see the Neon Dashboard Configuration Guide on how to configure [External Services](https://github.com/NextCenturyCorporation/neon-gtd/wiki/Neon-Dashboard-Configuration-Guide#external-services-options).

## __Limitations__

Many visualizations have data limits that restrict the amount of data they display.  This improves performance both server-side (the database queries) and client-side (drawing the visualizations in the browser).  The data limits may be detrimental while exploring datasets with lots of data since you might miss something in the data that has been hidden due to the data limits.  Therefore we recommend that you set one or more filters before analyzing your datasets so the visualizations don't reach their data limits.  We're constantly working to improve our performance in order to loosen the data limits and we're making progress with each new version of Neon and the Neon Dashboard.
