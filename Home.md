Welcome to the data-mgmt-testing wiki. 

Here is the tutorial on how to start a VM on Fermi Cloud

https://cdcvs.fnal.gov/redmine/projects/fcl/wiki/OpenNebula4_New_User_Quick_Start_Tutorial

https://rucio.readthedocs.io/en/latest/installing_clients.html  is how to install the client, do this once your VM is up.
Actually, we're doing this using python3 so need to do

<pre>
python3 -m venv rucio
. rucio/bin/activate
pip3 install rucio-clients
export RUCIO_HOME=`pwd`/rucio/ 
</pre>



