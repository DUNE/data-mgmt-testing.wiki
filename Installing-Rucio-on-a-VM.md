Here is the tutorial on how to start a VM on Fermi Cloud

https://cdcvs.fnal.gov/redmine/projects/fcl/wiki/OpenNebula4_New_User_Quick_Start_Tutorial

to log in:

<pre>
ssh -K $USER@fcluigpvm01.fnal.gov
onetemplate list 
</pre>

https://rucio.readthedocs.io/en/latest/installing_clients.html  is how to install the client, do this once your VM is up.
Actually, we're doing this using python3 so need to do

<pre>
python3 -m venv rucio
. rucio/bin/activate
pip3 install rucio-clients

</pre>

You then need to get access to the Fermilab Certificates  - install the certs once

<pre>
wget http://repo.opensciencegrid.org/osg/3.5/osg-3.5-el7-release-latest.rpm
yum install osg-ca-certs
</pre>

That completes your one-time setup.

Whenever you log in for the day, invoke kx509 to get your certificate for the day and tell the system where rucio is.
<pre>
export RUCIO_HOME=$HOME/rucio/ 
kx509
</pre>


and an admin needs to add you to the list of authorized users (ask timm@fnal.gov to arrange)


