ok, so you've made a VM  

to get to the VM's from your own machine

 `kinit -f <username>@FNAL.GOV`

to get to Fermilab in the first place

 `ssh -K $USER@fcluigpvm01.fnal.gov  ` 
 
ok now you are there you need to find your VM - see 

 `one_check-pingVMs.sh`

tells you which vm's are available.  If you have one, 

 `ssh <username>@<thatvm>.fnal.gov`

otherwise you need to go to the [[Installing Rucio on a VM]] and start one up again

You then need to remember to redo your kx509 once a day.

to fire up rucio

<pre> cd $HOME/rucio
. bin/activate
</pre>

