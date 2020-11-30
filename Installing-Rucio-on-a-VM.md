Here is the tutorial on how to start a VM on Fermi Cloud

https://cdcvs.fnal.gov/redmine/projects/fcl/wiki/OpenNebula4_New_User_Quick_Start_Tutorial

to log in:

<pre>
ssh -K $USER@fcluigpvm01.fnal.gov
onetemplate list 
</pre>

Then, first time, make a VM following the above instructions. 

<pre>
onetemplate instantiate "SLF7V_DynIP_Home" --name "$USER test VM" 
onevm list
sleep 100  # wait for it to spin up!
one_check-pingVMs.sh
</pre>

You should now have a list of your VM's

You can keep them around but when you are really done you can remove via
<pre> onevm delete processid # processid is the # in the list of your vms.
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

You need to update the rucio config

<pre>
ksu # make yourself root
</pre>

edit `/opt/rucio/etc/rucio.cfg ` to look like:

<pre>
rucio_host = https://dune-rucio.okd.fnal.gov:443
auth_host = https://auth-dune-rucio.okd.fnal.gov:443

ca_cert = /etc/grid-security/certificates
account = schellma
auth_type = x509_proxy
#client_x509_proxy = $X509_USER_PROXY
request_retries = 3
</pre> 

but with your username.

That completes your one-time setup.

Whenever you log in for the day, invoke kx509 to get your certificate for the day and tell the system where rucio is.
<pre>
export RUCIO_HOME=$HOME/rucio/ 
kx509
</pre>


and an admin needs to add you to the list of authorized users (ask timm@fnal.gov to arrange)


