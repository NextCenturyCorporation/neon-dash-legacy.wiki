# Overview #

The Neon Geo Temporal Dashboard (neon-gtd) is a sample analysis dashboard built upon the [Neon Framework][2]. It includes a number of geo-spatial and temporal data visualizations built as [AngularJS][9] directives that use the Neon framework to query and filter data served by [MongoDB][4] or an [Apache Spark][5] server. Additionally, each of the dashboard components can function as a widget within the [OZONE Widget Framework][7].

[Neon][2] is a software platform designed to help developers integrate disparate visualization widgets with your data stores. It includes a **Data Access API** that makes it easy to query an underlying database directly from JavaScript or RESTful endpoints. Additionally, the [Neon][2] **Interaction API** provides capabilities for inter-widget communication and shared data filters, allowing multiple visualizations to interact without being explicityly aware of one another.

## Want to See Neon Working? ##

To see an example of neon-gtd, [[Click here|http://54.88.152.130:8080/neon-examples/angular-demo/app/#]].  This dashboard application has been loaded with a few sample Earthquake and Twitter datasets to demonstrate multiple data views working together.  Use of the dashboard is described in the [[Neon GTD User Guide]].

Each of the widgets in the example application is independent; they do not communicate with each other directly.  Instead, the power of Neon is that the widgets set filters, get data from Neon, and receive alerts that they should update their view through Neon. 

##Getting Started with Development with Neon##
If you are a developer looking to get started with Neon or use this dashboard as a spring-board for another application, the best place to begin is by pulling down the [Neon Git][1] repo and visiting the [Neon Wiki][8] to learn how to build, deploy, and develop on core [Neon][2].  Pre-built Neon war files are available at the [Neon Framework Website][2].

For support or other questions, email the Neon team: **neon-support@nextcentury.com**

Copyright 2014 [Next Century Corporation][3]

[1]: https://github.com/NextCenturyCorporation/neon.git
[2]: http://neonframework.org/
[3]: http://www.nextcentury.com/
[4]: http://www.mongodb.org/
[5]: https://spark.apache.org/sql/
[6]: https://github.com/NextCenturyCorporation/neon-gtd.git
[7]: http://www.owfgoss.org/
[8]: https://github.com/nextcenturycorporation/neon/wiki
[9]: https://angularjs.org/