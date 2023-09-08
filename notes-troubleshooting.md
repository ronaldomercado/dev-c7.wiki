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

