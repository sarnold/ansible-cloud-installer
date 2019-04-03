OrchardOS ansible installer front-end playbook
==============================================

This is the baseline installer tool for current PoS target devices; both x86
and amd64 targets are handled automatically based on which installer ISO is
used to boot the target PoS or hardware VM (supported target devices are
described in the `draft install/checkout procedures`_).


Pre-requisites
--------------

The intent is to run these commands from a "remote" controller node such as
appleseed, a deployment laptop, or your own qemu/kvm host.  This requires
both public keys on all targets booted from the ISO build and proper ssh
forwarding.  The "pre-install" playbook ``clean_ssh_keys.yml`` is provided
for handling the ssh key tasks; see below for examples.  The requirement
is that the user running these playbooks has `ssh-agent`` running and
an ssh key on at least the host running the playbook (if you are logging
into another host remotely to run the playbook, you will need `ssh-agent``
and keys on both hosts).

ssh-agent and cloning from github
---------------------------------

The most finicky item (task) in this playbook is the ``git clone`` task
("Clone orchardos-tools branch into /tmp") since it relies on proper
ssh forwarding of the playbook user ssh identity to the target hosts.

If it fails:

* check the error messages, try it again
* make sure your user ssh pub-key is valid on github
* make sure ``ssh-agent`` is running with the correct keys

  - run ``ssh-add -k`` in your shell and try the same playbook
    command again with ``--check``
  - clean_ssh_keys.yml, validate_vms.yml, and local.yml should all
    run to completion with no errors using ``--check`` argument
  - note that ``clean_ssh_keys.yml`` may fail in check mode
    without ``-k``

* if you think everything is correct, it may be a (hopefully) transient
  network error.  Open a github page in a browser or try cloning to
  your $HOME dir.  Then try it again...

Assumptions
-----------

The controller node and install targets are on the same LAN/subnet;
examples include:

* any host with KVM/qemu and libvirt (eg, appleseed)
* a deployment host and PoS hardware targets

  + appleseed/laptop in the office
  + deployment laptop at a customer location
  + anyone with PoS hardware or VM host


Quick Start
-----------

* for all targets

  - setup inventory file for targets

    + copy examples from ``roles/orchardos-role-installer/files/user``
      to ``$HOME/.ansible/hosts and $HOME/.ansible.cfg
    + edit the ansible hosts file as shown below

      * the ``vmhost`` section is the ansible group name for localhost
      * the ``pos`` host group contains either PoS hardware or VM targets

  - boot the install targets using the latest orchardos installer

* for PoS hardware targets

  - boot the target devices with the latest orchardos ISO
  - use ``mk-hybrid-iso-installer-stick.sh`` if needed
  - add the target IP addresses to the hosts file (and comment or
    delete the old ones)

    + get the IP address from the display or poslist

  - devices in poslist will get hostnames from installer
  - for other targets set ``posname=<my_hostname>`` in extra args
  - run ``clean_ssh_keys.yml`` with ``-k``

* for VM targets

  - create one or more target VMs (use ``mk-vm-orchard.sh`` in the
    orchardos-tools repo) with unique VNC ports
  - get the IP address for each target

    + run ``query_vms.yml`` to list VM info
    + check IP addresses and VNC port numbers

  - setup the ansible.cfg and ansible hosts files
  - recommended: use the VM name for ``posname``
  - add ``is_vm=true`` to playbook extra_args
  - run ``validate_vms.yml``

    + use ``validate_vms.yml -k``... if your key is not already in the ISO build

  - verify your VM names, IP addresses, and port numbers

* for all targets

  - run the installer playbook with ``--check`` to verify your
    ansible/ssh configs
  - remove ``--check`` and run the installer playbook with the
    appropriate arguments

* post-install

  - reboot your PoS devices or wait a minute or so for VMs to reboot
  - run ``clean_ssh_keys.yml`` again to pick up new keys and install
    your key if needed (with ``-k`` if your key is not in the build)


.. _draft install/checkout procedures: https://github.com/teamorchard/qms-document-tree
.. _remote-vm-access: https://github.com/teamorchard/docs/wiki/remote-vm-access


Example commands
----------------

Create two test VMs for ``dev`` branch installs::

  $ ~/bin/mk-vm-orchard.sh 0.4 amd64 5904 dev
  $ ~/bin/mk-vm-orchard.sh 0.4 i686 5905 dev

Run the install playbook in check mode::

  $ ansible-playbook -e "build=20190227 pipeline=dev" --check --diff local.yml

If you pass a bad combination of ``build`` and ``pipeline`` the copy task
will fail.

Test playbooks with::

  # ansible-playbook local.yml --syntax-check

  # ansible-playbook -e 'build=<arch>' -k clean_ssh_keys.yml --check --diff

An example inventory file with VM, PoS, and vm/loghost devices::

  $ cat $HOME/.ansible/hosts
  [all:vars]
  # IMPORTANT
  ansible_python_interpreter=/usr/bin/python3
  ansible_ssh_user=gentoo

  [loghost]
  # use appleseed for now
  appleseed ansible_host=173.95.79.146 ansible_ssh_user=nerdboy ansible_ssh_port=26

  [vmhost]
  localhost ansible_connection=local

  [pos]
  #192.168.122.201 posname=nerdboy-amd64-vm06 ansible_user=gentoo
  #192.168.122.89 posname=nerdboy-amd64-vm07 ansible_user=gentoo
  #192.168.0.130 ansible_user=gentoo
  #192.168.0.132 ansible_user=gentoo
  192.168.0.197 ansible_user=gentoo posname=nerdboy-cubox-03
  192.168.0.129 ansible_user=gentoo posname=nerdboy-cubox-02
  192.168.0.185 ansible_user=gentoo posname=nerdboy-udoo-01


The default local config for pushing to remote hosts looks like this::

  $ cat $HOME/.ansible.cfg
  [defaults]
  # Default remote user
  remote_user = gentoo
  # SSH timeout in seconds
  timeout = 10
  host_key_checking = False
  #private_key_file = /home/<user>/.ssh/id_rsa

  # we do need retry files for multiple hosts
  retry_files_enabled = no

  inventory = ~/.ansible/hosts

  #callback_whitelist = profile_tasks, timer

  [ssh_connection]
  # note this may cause problems for ssh privs (eg, clone task)
  #pipelining = True

  control_path = /tmp/ansible-%%h-%%p-%%r
