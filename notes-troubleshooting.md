These are the errors when testing a version

Attaching to existing dev-c7 container version latest ...
######  WARNING: Using unsupported profile, please inform controls group ######

order, from the bash man page is:

/etc/profile
~/.bash_profile
~/.bash_login
~/.profile


this section of the /dls_sw/profile script fails

    if [[ -f "/etc/profile.d/modules.sh" ]]; then
    # If the module alias is not declared, declare it.

# build of container image

The centos mirrors are empty and no update is possible

https://www.getpagespeed.com/server-setup/how-to-fix-yum-after-centos-6-went-eol

The fix that works on a centos:6 image is in the page above

# note of vault images

from the readme file at vault.epe.cloud/readme.txt

Unless you have a reason to use old, outdated and insecure software, you should
instead be using http://mirror.centos.org/ or a mirror from
https://www.centos.org/download/mirrors/

The Following External Vault mirrors (not monitored by the CentOS Infra team !) also provide direct downloads for all content, including isos and rsync access:

USA: 

http://archive.kernel.org/centos-vault/
rsync://archive.kernel.org::centos-vault/

Europe: 

http://mirror.nsc.liu.se/centos-store/
rsync://mirror.nsc.liu.se::centos-store/



