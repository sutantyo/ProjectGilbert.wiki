At the start of the project in April 2015, two datasets of taxi movements were used;
one collected from taxis in San Francisco and the other collected from taxis in Rome.
Both data were obtained from http://www.crawdad.org/ (full links below).
Please note that to obtain these data, you need to be registered with crawdad.

For the project, we only need three properties from the dataset:

1. ``id``, the unique identifier for the taxi,
2. ``time``, the timestamp, in UNIX epoch format, and
3. ``x`` and ``y``, the latitudinal and longitudinal coordinates of the taxi at the time.

For each dataset, we extract only these three properties and then store the information in a csv file, in this order.
We later import the data into a postgresql database which serves the API.

### The San Francisco dataset

Source: http://www.crawdad.org/epfl/mobility/20090224/cab/

How to cite:

>Michal Piorkowski, Natasa Sarafijanovic‑Djukic, Matthias Grossglauser, CRAWDAD dataset epfl/mobility (v. 2009‑02‑24),
traceset: cab, downloaded from http://crawdad.org/epfl/mobility/20090224/cab, doi:10.15783/C7J010, Feb 2009.

The dataset contains mobility traces of taxis in San Francisco, USA, in the form of GPS coordinates of approximately 500
taxis collected over 30 days.
The data are separated over 536 text files, with each file containing the trace movement of one taxi. The total size is roughly
380 MB (95 MB zipped).
In each file, the id of the taxi is the filename, and the data is presented as follows:
> 37.75134 -122.39488 0 1213084687

respectively denoting the latitude, longitude, whether or not the taxi is occupied (0 for empty), and the timestamp in
UNIX epoch time. We combined the data into one CSV file, adding the id of the taxi on each row, i.e.

> abboip,1213084687,37.75134,-122.39488,0

The earliest timestamp we have in the data is 1211018404, corresponding to 03:00:04 on 17 May 2008, local time
(PDT, UTC -7:00, daylight saving time). The final timestamp is 02:25:34 on 10 June 2008.
The CSV file is about 457MB in size, which is actually larger than the original files since we had to add the taxi name on
each row.

It should be noted that there are some quirks with the data. For example, several taxis sometimes gave a reading of  50.30 N
122.00 W, which corresponds to somewhere north of Vancouver, Canada.
We kept these values as they were. When the application processes the data to construct the graph, it rejects the data if
the coordinate value is outside certain boundary. We only accept a row if the location reported has latitude coordinate between
37.20 N and 37.99 N and longitudinal coordinate between 122.00 W and 122.56 W.

var map_boundaries = [  {id : 'NW', x: 37.99, y: -122.56},
                        {id : 'NE', x: 37.99, y: -122.00},
                        {id : 'SE', x: 37.20, y: -122.00},
                        {id : 'SW', x: 37.20, y: -122.56} ];


### The Rome dataset

How to cite:

> Lorenzo Bracciale, Marco Bonola, Pierpaolo Loreti, Giuseppe Bianchi, Raul Amici, Antonello Rabuffi,
CRAWDAD dataset roma/taxi (v. 2014‑07‑17), downloaded from http://crawdad.org/roma/taxi/20140717, doi:10.15783/C7QC7M, Jul 2014.

The dataset contains mobility traces of taxis in Rome, Italy, in the form of GPS coordinates of approximately 320 taxis collected
over 30 days.

The data was stored in a 1.6 GB plaintext file with 21,817,851 lines. The Rome data is larger than the San Francisco data
since each taxi reports its location every 15 seconds, so it is about four times larger in size.
Each entry is formatted as follows:
>368;2014-02-01 00:00:08.646102+01;POINT(41.8904533333333 12.4741966666667)

In converting the data from UTC+01 to UNIX epoch time, we truncated the timestamp to the previous second, and then
store the

Problem with truncation: we lost the +1
