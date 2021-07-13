We can now mine xrootd transfers for specific sam data access projects.

One finds the projects (a run over a lot of files with a particular application) at:

https://samweb.fnal.gov:8483/station_monitor/dune/stations/dune/projects

 
But to get a lot of data you need to do some coding.

There is now a python3 script [MultiDay.py](https://github.com/DUNE/data-mgmt-testing/blob/main/XrootParser/MultiDay.py) which drives a program called [Utils_multi.py](https://github.com/DUNE/data-mgmt-testing/blob/main/XrootParser/Utils_multi.py).

You run it telling it the date range and the optional expt

 python3 ByDay.py YYYY-MM-DD YYYY-MM-DD [exp="dune"] 

* In Utils_multi, it first finds a set of samweb projects that started over a date range.

* It then pulls their sam_events logs from elastic search and writes out a list of events for each project in directory data/

* It then sorts them by project_id and file_id and timestamp to figure out the first and last operations on a file

* It then write out a json dump with the first and last operations performed on that file. 

Utils_multi.py requires the [sam-web-client](https://cdcvs.fnal.gov/redmine/projects/sam-web-client/wiki/Wiki)

you can get it out of ups/upd or via 

 git clone http://cdcvs.fnal.gov/projects/sam-web-client

<pre>
export SAMWEB_DIR=$HOME/sam-web-client
export PATH=$PATH:$SAMWEB_DIR/bin
export SAMWEB_SRC=$SAMWEB_DIR/python
export PYTHONPATH=$PYTHONPATH:$SAMWEB_DIR/python
export EXPERIMENT=dune
</pre>

Outputs for each step look like:

<pre>
dune_raw_2021-01-13_2021-01-14.jsonl
dune_summary_2021-01-13_2021-01-14.jsonl
dune_summary_2021-01-13_2021-01-14.json
</pre>

Heidi runs this in /dune/data/users/schellma/data-mgmt-testing/XrootParser
which is accessible from dunegpvm01 by any dune user.

We need to clone this setup in our own area.


EXPERTS ONLY

Analyzing those data currently requires the Analyzer_multi.py script which depends on root and can be touchy.  I use a conda install of root to get it to work reliably but... 

<pre>
ups setup root v6_18_04d -f Linux64bit+3.10-2.17 -z /cvmfs/larsoft.opensciencegrid.org/products -q e19:prof
</pre>

py2 Analyzer_multi.py should spit out nice histograms based on a large # of files. 

