OrchardOS ansible role for network installs
===========================================

Run manually as ``root`` in a local checkout on PoS device.  Requires
gentoolkit and appropriate ansible.cfg and inventory targets. Handles
one or more PoS or VM targets (both amd64 and i686) from a contoller
host (eg, appleseed or laptop).  You will need to know at least the
IP address of target hosts; note VM targets must be created first (see
updated mk-vm-orchard.sh script).

.. note:: Automated creation of target VMs is planned for later.


Pre-requisites
--------------

* for VM targets

  - create one or more target VMs (use ``mk-vm-orchard.sh`` in the
    orchardos-tools repo)
  - get the IP address for each target (see `remote-vm-access`_ in
    docs repo wiki)
  - copy and edit the ansible.cfg and VM inventory files

* for PoS targets

  - boot one or more targets using orchardos installer 0.4 or higher
  - setup inventory file for targets (or use one from ``files/user``)


.. _remote-vm-access: https://github.com/teamorchard/docs/wiki/remote-vm-access

Run the install playbook in check mode::

  $ ansible-playbook -e "build=20190227 pipeline=dev" --check --diff local.yml

If you pass a bad combination of ``build`` and ``pipeline`` the copy task
will fail.

Test with::

  # ansible-playbook -u gentoo ./orchardos-role-installer/tests/test.yml --syntax-check
  
  # ansible-playbook -u gentoo ./orchardos-role-installer/tests/test.yml --check --diff
  
Run the role by itself via the test playbook::

  # ansible-playbook -u gentoo ./orchardos-role-installer/tests/test.yml

Verify the proper state afterwards::

  # ansible-playbook -u gentoo ./orchardos-role-installer/tests/test.yml --check --diff

The default local config for pushing to remote hosts looks like this::

  $ cat $HOME/.ansible.cfg
  [defaults]
  # Default remote user
  remote_user = gentoo
  # SSH timeout in seconds
  timeout = 10
  
  # we don't need retry files
  retry_files_enabled = no
  
  inventory = ~/.ansible/hosts
  
  #callback_whitelist = profile_tasks, timer
  
  [ssh_connection]
  pipelining = True
  
  #control_path = /tmp/ansible-%%h-%%p-%%r

An example inventory file with a single VM in the ``pos`` group:

  $ cat $HOME/.ansible/hosts 
  [pos]
  192.168.122.225 ansible_user=gentoo
