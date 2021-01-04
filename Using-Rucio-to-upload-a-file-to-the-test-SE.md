To successfully use rucio to upload and download files:
<ol>
<li> (root) have to enable "EPEL" repo on your VM: cd /tmp; 
wget https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm ; 
ls *.rpm; yum install epel-release-latest-7.noarch.rpm

<li> you must be part of the "test" account
<li> you must add a number of RPMS to the rucio client installation:
<li> (root) yum install xrootd-client fetch-crl gfal2-python3 gfal2-plugin-http gfal2-plugin-xrootd gfal2-plugin-file gfal2-plugin-srm gfal2-plugin-gridftp
<li> (user) In your rucio directory-- ln -s /usr/lib64/python3.6/site-packages/gfal2.so lib/python3.6/site-packages/gfal2.so (substitute python2.7 if you are using python2.7)
<li> (root) yum install vo-client voms-clients-cpp
<li> (user) make a 1gbtestfile as follows:  dd if=/dev/zero of=1gbtestfile.myname  bs=1024 count=1000000
<li> (user) get a voms proxy as follows
<li> (user) voms-proxy-init -voms dune:/dune/Role=Analysis -noregen
<li> (user) rucio -v -a test  upload --rse FNAL_DCACHE_TEST --lifetime 1 --scope test --register-after-upload --protocol root --name 1gbtestfile.myname 1gbtestfile.myname 
</ol>

Then to transfer a file (to Manchester for example)

rucio -a test add-rule test:1gbtestfile.myname 1 MANCHESTER


