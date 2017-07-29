There is a pre-made virtual machine for developers that makes getting started on KitCat development very easy. It comes pre-loaded with all of the libraries, tools, and IDEs needed for the project.

The download link for the development virtual machine is below.

Development VM login: lunatics

Development VM PW: lunatics

Development VM OS: Ubuntu Studio 17.04


&nbsp;

TACTIC VM root password: south123paw

TACTIC VM OS: Fedora 19

TACTIC UI in browser - user: admin, password: tactic

TACTIC Windows Samba share - user: apache password: south123paw

&nbsp;

Step 1: Install [VMWare Player](https://my.vmware.com/en/web/vmware/free#desktop_end_user_computing/vmware_workstation_player/12_0) or Workstation (Virtualbox may also work).

Step 2: Install [7zip](http://www.7-zip.org/download.html) or similar application for extracting .7z archives.

Step 3: Download [the TACTIC 4.5 Virtual Machine](http://community.southpawtech.com/sites/all/modules/pubdlcnt/pubdlcnt.php?file=http://54.205.99.138/sites/default/files/download/TACTIC%20-%20VM/TACTIC_4.5_Fedora_19_VM.zip&nid=9047).

Step 4: Extract the TACTIC Virtual Machine.

Step 5: Download the [KitCat Development Virtual Machine](http://narya.net/download/kitcat/KitCatDevVM.7z).

Step 6: Extract the KitCat Development Virtual Machine

Step 7: Start the TACTIC Virtual Machine

Step 8: Obtain the TACTIC Virtual Machine IP address either from your router or by logging in as root (PW is given above) and running 'ifconfig' and looking at the value of 'inet' for the first device listed. It will probably be either 10.0.0.something or 192.168.something.something

Step 9: In a web browser, open this address and a page requesting you to change the password for admin should appear. If you get a login screen instead use the login and password given above. Otherwise set the password to 'lunatics'

Step 10: Select the Asset Library sample

Step 11: In the Development VM, save your GitHub SSH key to the ~/.ssh directory. In VMWare you can simply drag and drop from the host file manager to the .ssh directory in the guest. You may need to create the ~/.ssh directory in the VM first.

Step 12:  Assuming your ssh key is called "id_rsa" execute the following command:
 `cd ~/.ssh;chmod og-rwx id_rsa;chmod a-x id_rsa;`


Step 13: In the Development VM open a console and run: `cd ~/workspace;git clone git@github.com:Digitante/kitcat.git;`

Step 14: Launch QtCreator from the desktop icon

Step 15: open Tools->Options->Build and Run->Kits->Add; Change Qt Version to 5.7.1; OK

Step 16: open Project (on left)->Add kit->unnamed; select unnamed

Step 17: deslect Shadow Build

## Useful links

[TACTIC 4.5.0 Source Distribution](http://community.southpawtech.com/sites/all/modules/pubdlcnt/pubdlcnt.php?file=http://54.205.99.138/sites/default/files/download/TACTIC%20-%20Enterprise/TACTIC-4.5.0.v01.zip&nid=9046)

