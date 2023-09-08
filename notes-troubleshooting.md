These are the errors when testing a version

Attaching to existing dev-c7 container version latest ...
######  WARNING: Using unsupported profile, please inform controls group ######

order, from the bash man page is:

/etc/profile
~/.bash_profile
~/.bash_login
~/.profile


this section of the /dls_sw/profile script fails

    # Get OS version and set default EPICS version
    if [ -x /usr/bin/lsb_release ] ; then
      OS_VERSION=$(/usr/bin/lsb_release -sr | cut -d. -f1)
    else
      OS_VERSION=$(/bin/sed 's/^[^1-9]*\([0-9]*\).*$/\1/'  /etc/redhat-release)
    fi

    if (( $OS_VERSION >= 7 )) ; then
      epics_version=${DLS_EPICS_RELEASE:-R3.14.12.7}
    elif (( $OS_VERSION >= 6 )) ; then
      epics_version=${DLS_EPICS_RELEASE:-R3.14.12.3}
    else
      { echo "######## WARNING: Using unsupported OS version: ${OS_VERSION}" 1>&2 ; }
      epics_version=${DLS_EPICS_RELEASE:-R3.14.11}
    fi

This is because the release file in the container is called centos-release, not redhat-release
