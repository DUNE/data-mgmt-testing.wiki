We can now mine xrootd transfers for specific sam data access projects.

One finds the projects (a run over a lot of files with a particular application) at:

https://samweb.fnal.gov:8483/station_monitor/dune/stations/dune/projects

One can then log into a machine at FNAL (or use the vpn) and

./curly.sh <project_id>  where the project id is for one of the larger projects on that page.

But to get a lot of data you need to do some coding.

There is now a python3 script [ByDay.py](https://github.com/DUNE/data-mgmt-testing/blob/main/XrootParser/ByDay.py) which drives a program called [Utils.py](https://github.com/DUNE/data-mgmt-testing/blob/main/XrootParser/Utils.py).

In Utils, it first finds a set of samweb projects that started over a date range.

It then pulls their sam_events logs from elastic search

It then sorts them by project_id and file_id and timestamp to figure out the first and last operations on a file

It then write out a json dump with the first and last operations performed on that file. 

Utils.py requires the sam-web-client