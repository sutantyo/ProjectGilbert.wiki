In this wiki entry we discuss the objectives of the project and give an overview of the data
and the tools which were used to achieve these objectives.
It is a good starting point to understand how the project was put together,
and contains links to other parts of the wiki where one can find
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

The project offers several ways to visualise the data.
One method is a simple animation of the taxi movements on a google map overlay.

### The taxi data

The data used was obtained from [CRAWDAD](http://www.crawdad.org/), in particular,
[the dataset of mobility traces of taxi cabs in Rome](http://www.crawdad.org/roma/taxi/20140717/)
and
[taxi cabs in San Francisco](http://www.crawdad.org/epfl/mobility/20090224/).
To reduce the size of the data, we modified it by reducing each entry to contain only four basic properties,
namely:

1. ``id``, the unique identifier for the taxi,
2. ``time``, the timestamp, in UNIX epoch format, and
3. ``x`` and ``y``, the latitudinal and longitudinal coordinates of the taxi at the time.

In the case of the San Francisco data, we have one more property, ``occupied`` which denotes
whether or not the taxi was occupied at the time.

The data for Rome is obtained from approximately 320 taxis over a period of 30 days
whereas the data for San Francisco is obtained from approximately 500 taxis, also over a period
of 30 days.
The data are stored in two CSV files of sizes 1.04 GB and 457 MB respectively.
The Rome data is larger since the taxis report their locations every 15 seconds, whereas
in the San Francisco data, the taxis report in 60-seconds intervals.

We also note that the original dataset contains some incorrect GPS readings,
such as a taxi traversing the Pacific Ocean.
It seemed necessary to cull these incorrect data, and it is easy enough to do so: simply decide
on the map boundary and remove any data beyond these boundary.
Another inconsistency which is harder to manage is erratic movements due to incorrect GPS reading,
for example when a taxi gives a location readout 50km apart within a minute.
Obviously it is too demanding to try to deal with this problem from the application (e.g. detecting
if a movement is impossible), so we believe that any fix to this problem must come from fixing the data.
We have not done any modification on this yet, and therefore it is possible to see this strange
behaviour on the animation from time to time.

### Constructing the graph

The graph consists of taxi nodes with edges between two taxi nodes if one taxi is within a certain
radius of the other.
The algorithm to construct the graph is therefore straightforward: for each taxi node, look at every other taxi
nodes and construct an edge if the distance to the other node is less than a certain value.

Of course this method can be improved, for example,
by dividing the map into sectors and checking only nodes in neighbouring sectors.
However, since there are only hundreds of taxis, we think our simple approach is sufficient
for the time being.

Now, the important question is, how often do we update the graph, i.e. how often do we reconstruct the graph
to reflect the movements of the taxis, hence creating new edges, components, etc?
Since the taxis themselves only
update their locations once in every 15 or 60 seconds interval, we have to make certain adjustments
if we were to update the graph every second, for example by interpolating the intermediate location
between two GPS readings.

(Note that this is already done in the taxi animation. The d3.js animation library interpolates the location, with
the unfortunate side effects of taxis going through blocks of buildings at times).

In the end, we made the decision to update the graph only on certain time intervals, for example every 45 or 60 seconds
(which can be selected by the user).
In each update, we use the last known position of a taxi as its current location.
For example, if we update the graph every minute, then the graph at timestamp 13:41 would show the location of each taxi
based on the reported location after 13:40. If a taxi reports twice within this timeframe, then only the last location
will be displayed, the first report will simply be discarded. If a taxi did not update its location within this time frame,
then it will be removed. It is therefore possible to have a 'disappearing act' from time to time caused by a taxi not updating
its location for some time.

### Summary of project outcomes


### Further challenges

- two nodes meeting each other.
