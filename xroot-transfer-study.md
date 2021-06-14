We can now mine xrootd transfers for specific sam data access projects.

One finds the projects (a run over a lot of files with a particular application) at:

https://samweb.fnal.gov:8483/station_monitor/dune/stations/dune/projects

 
But to get a lot of data you need to do some coding.

There is now a python3 script [ByDay.py](https://github.com/DUNE/data-mgmt-testing/blob/main/XrootParser/ByDay.py) which drives a program called [Utils2.py](https://github.com/DUNE/data-mgmt-testing/blob/main/XrootParser/Utils2.py).

You run it by editing ByDay to have the right date range and then

 python3 ByDay.py

* In Utils2, it first finds a set of samweb projects that started over a date range.

* It then pulls their sam_events logs from elastic search

* It then sorts them by project_id and file_id and timestamp to figure out the first and last operations on a file

* It then write out a json dump with the first and last operations performed on that file. 

Utils2.py requires the [sam-web-client](https://cdcvs.fnal.gov/redmine/projects/sam-web-client/wiki/Wiki)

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
raw_2021-01-13_2021-01-14.jsonl
summary_2021-01-13_2021-01-14.jsonl
summary_2021-01-13_2021-01-14.json
</pre>

Heidi runs this in /dune/data/users/schellma/data-mgmt-testing/XrootParser
which is accessible from dunegpvm01 by any dune user.

We need to clone this setup in our own area.


EXPERTS ONLY

Analyzing those data currently requires the Analyzer.py script which depends on root and can be touchy.  I use a conda install of root to get it to work reliably but... 

<pre>
ups setup root v6_18_04d -f Linux64bit+3.10-2.17 -z /cvmfs/larsoft.opensciencegrid.org/products -q e19:prof
</pre>

py2 Analyzer.py should spit out nice histograms based on a large # of files. 

