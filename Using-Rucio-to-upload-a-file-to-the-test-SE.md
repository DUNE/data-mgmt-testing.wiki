To successfully use rucio to upload and download files:
<ol>
<li> have to enable "EPEL" repo on your VM: cd /tmp; 
wget https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm ; 
ls *.rpm; yum install epel-release-latest-7.noarch.rpm

<li> you must be part of the "test" account
<li> you must add a number of RPMS to the rucio client installation:
<li> yum install xrootd-client fetch-crl gfal2-python3
<li> In your rucio directory-- ln -s /usr/lib64/python3.6/site-packages/gfal2.so lib/python3.6/sit-packages/gfal2.so (substitute python2.7 if you are using python2.7)
<li> yum install vo-client voms-clients-cpp
<li> make a 1gbtestfile as follows:  dd if=/dev/zero of=1gbtestfile.myname  bs=1024 count=1000000
<li> get a voms proxy as follows
<li> voms-proxy-init -voms dune:/dune/Role=Analysis -noregen
<li> rucio -v -a test  upload --rse FNAL_DCACHE_TEST --lifetime 1 --scope test --register-after-upload --protocol root --name 1gbtestfile.myname 1gbtestfile.myname 
</ol>
