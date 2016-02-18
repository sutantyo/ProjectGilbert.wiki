In this wiki entry we discuss the objectives of the project and give an overview of the data
and the tools which were used to achieve these objectives.
It is a good starting point to understand how the project was put together,
and it contains links to other parts of the wiki where you can find
a more detailed explanation of a particular topic.

### The objective of the project

The objective of the project is quite simple: given a set of locations of taxis
in a city at a given time, construct a graph using these locations as the nodes and connect
any two taxis if they are within a certain distance.
We then analyse the properties of the constructed graph and observe how these
properties change over time.

For a given graph, the properties that we are interested in are:
1. The average degree of the nodes, i.e. on average, how many other taxis are connected to a single taxi.
2. The number of connected components in the graph, i.e. how many connected subgraphs are there.
3. The average size of the connected components in the graph.
4. The average diameters of the connected components in the graph.
5. The number of triangles in the graph. A triangle is a set of three vertices which are all connected
   to each other. A component may contain many triangles.

The project offers several ways to visualise the data. The most interactive method is the map
with a simple animation of the locations of the taxis.


### The taxi data

The data used was obtained from [CRAWDAD](http://www.crawdad.org/), in particular,
[the dataset of mobility traces of taxi cabs in Rome](http://www.crawdad.org/roma/taxi/20140717/)
and
[taxi cabs in San Francisco](http://www.crawdad.org/epfl/mobility/20090224/).
To reduce the size of the data, we modified it by reducing each entry to contain only four basic properties,
namely:
1. ``id``, the unique identifier for the taxi,
2. ``time``, the timestamp, in UNIX epoch format, and
3. ``x`` and ``y``, the latitudinal and longitudinal coordinates of the taxi at that given time
In the case of the San Francisco data, we have one more property, ``occupied`` which denotes
whether or not the taxi was occupied at the time.

The data for Rome is obtained from approximately 320 taxis over a period of 30 days
whereas the data for San Francisco is obtained from approximately 500 taxis, also over a period
of 30 days.
The data are stored in two CSV files of sizes 1.04 GB and 457 MB respectively.
The Rome data is larger since the taxis report their locations at every 15 seconds interval, whereas
in the San Francisco data, the taxis report at every 60 seconds interval.

### The graph
