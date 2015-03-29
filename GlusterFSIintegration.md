_How to use JEM,The Bee Sandbox with GlusterFS_

# JEM, the Bee Sandbox with GlusterFS #

In addition to [Stand-Alone sandbox (JSAS)](https://code.google.com/p/jem-the-bee/wiki/SandBoxStandAlone), you can try Jem, the Bee running on [GlusterFS](http://www.gluster.org/) as Global File System.

You can get a two nodes GlusterFS installation from [gluster-node1](http://www.pepstock.org/download/gluster-node-1.ova) and [gluster-node2](http://www.pepstock.org/download/gluster-node-2.ova)

The sandbox is provided as a standard Open Virtualization Format (OVA) file, we tried it on both [Oracle VirtualBox](https://www.virtualbox.org/wiki/Downloads) and [VMware Player](https://my.vmware.com/web/vmware/free#desktop_end_user_computing/vmware_player/6_0) ([VMware Fusion](https://my.vmware.com/web/vmware/info/slug/desktop_end_user_computing/vmware_fusion/6_0) if you run it on OS X).

# HW Requirements #

To run JEM, the Bee along with 2 GlusterFS nodes, you need:
  * 3 GB of free RAM (1024 MB for JSAS plus 512 MB for each GlusterFS node)
  * 5 GB of free Hard Disk space (2 GB for JSAS plus 1.5GB for each GlusterFS node)

# Install Jem, the Bee with GlusterFS #

The first step is to install Jem, the Bee Stand-Alone Sandbox as described in [Wiki page](https://code.google.com/p/jem-the-bee/w/edit/SandBoxStandAlone).
After that, you need to run a very similar installation twice, once for each GlusterFS node.

## Install GlusterFS nodes on Oracle VirtualBox ##
  1. Click on **File** > **Import Appliance**;
  1. Select the file **gluster-node-1.ova** (**gluster-node-2.ova** for the 2<sup>nd</sup> node);
  1. Click **Next**;
  1. Select installation directory;
  1. **DO NOT** flag MAC address reinitialize option
  1. Click on import (this operation could take a few of minutes, depending on your computer).

## Install GlusterFS nodes on VMware Player ##
  1. Click on **Player** > **File** > **Open**
  1. Select the file **gluster-node-1.ova** (**gluster-node-2.ova** for the 2<sup>nd</sup> node);
  1. Choose the name and the path for the Virtual Machine and click **Import**
  1. If you get a warning about the OVF specification, click on **Retry**
> > ![http://www.pepstock.org/resources/vmware_ovf_warning.png](http://www.pepstock.org/resources/vmware_ovf_warning.png)
  1. The import starts (this operation could take a few of minutes, depending on your computer).

# Run GlusterFS nodes #

The integration works only if the JSAS server is started **after** the two GlusterFS nodes. So, in case you already started it, switch it off with the 'halt' command (or reboot it after the GlusterFS node have been started).

Select the VM for node 1 and click on **Start** button.
Repeat the same with the VM for node 2.

After a while, depending on your computer, you'll get your sandboxes working:

![http://www.pepstock.org/resources/gluster-node1.png](http://www.pepstock.org/resources/gluster-node1.png)

![http://www.pepstock.org/resources/gluster-node2.png](http://www.pepstock.org/resources/gluster-node2.png)

Now you can start Jem Sandbox: when you get the splash screen, if everything is ok, you'll see that GlusterFS integration is active.

![http://www.pepstock.org/resources/JSAS-GlusterOn.png](http://www.pepstock.org/resources/JSAS-GlusterOn.png)

# Let's Play with JEM #

You can now start using Jem as described in [JSAS Wiki page](https://code.google.com/p/jem-the-bee/wiki/SandBoxStandAlone).

# GlusterFS Administration #

Usually, you won't need to administer the GlusterFS nodes: anyway, you've been automatically logged in as root on both.

For more information about GlusterFS, please refer to [Gluster Community Website](http://www.gluster.org/).