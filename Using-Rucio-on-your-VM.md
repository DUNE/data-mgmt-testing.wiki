ok, so you've made a VM  

to get to the VM's from your own machine, need to do this once a day

 <pre> kinit -f username@FNAL.GOV </pre>

to get to Fermilab in the first place

 <pre> ssh -K $USER@fcluigpvm01.fnal.gov </pre>
 
ok now you are there you need to find your VM - see 

 <pre> one_check-pingVMs.sh  </pre>

tells you which vm's are available.  If you have one, 

 <pre> ssh username@thatvm.fnal.gov # thatvm looks like fermicloud027 </pre>

otherwise you need to go to the [[Installing Rucio on a VM]] and start one up again

You then need to remember to redo your kx509 once a day.

<pre> kx509 </pre>

to fire up rucio

<pre> cd $HOME/rucio
. bin/activate
rucio whoami # to test that you exist
</pre>

To see what rucio is doing:

<pre>
rucio list-rules --account=dunepro  #lists all the rules

rucio list-rules --account=dunepro | grep np04_raw_run_number_4578  # shows you the rules for a particular dataset

rucio list-file-replicas protodune-sp:np04_raw_run004578_0001_dl5.root shows you where a particular datafile is.

rucio list-dids --account=dunepro # list all data identifiers. (seems to only do CONTAINERS, and DATASET for now 


