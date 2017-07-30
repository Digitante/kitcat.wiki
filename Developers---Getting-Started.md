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

# Download and install the virtual machines

Step 1: Install [VMWare Player](https://my.vmware.com/en/web/vmware/free#desktop_end_user_computing/vmware_workstation_player/12_0) or Workstation (Virtualbox may also work).

Step 2: Install [7zip](http://www.7-zip.org/download.html) or similar application for extracting .7z archives.

Step 3: Download [the TACTIC 4.5 Virtual Machine](http://community.southpawtech.com/sites/all/modules/pubdlcnt/pubdlcnt.php?file=http://54.205.99.138/sites/default/files/download/TACTIC%20-%20VM/TACTIC_4.5_Fedora_19_VM.zip&nid=9047).

Step 4: Extract the TACTIC Virtual Machine.

Step 5: Download the [KitCat Development Virtual Machine](http://narya.net/download/kitcat/KitCatDevVM.7z).

Step 6: Extract the KitCat Development Virtual Machine

# Start TACTIC

Step 1: Start the TACTIC Virtual Machine

Step 2: Obtain the TACTIC Virtual Machine IP address either from your router or by logging in as root (PW is given above) and running 'ifconfig' and looking at the value of 'inet' for the first device listed. It will probably be either 10.0.0.something or 192.168.something.something

Step 3: In a web browser, open this address and a page requesting you to change the password for admin should appear. If you get a login screen instead use the login and password given above. Otherwise set the password to 'lunatics'

Step 4: Select the Asset Library sample

# Check out the project

Step 1: In the Development VM, save your GitHub SSH key to the ~/.ssh directory. In VMWare you can simply drag and drop from the host file manager to the .ssh directory in the guest. You may need to create the ~/.ssh directory in the VM first.

Step 2:  Assuming your ssh key is called "id_rsa" execute the following command: `cd ~/.ssh;chmod og-rwx id_rsa;chmod a-x id_rsa;`

Step 3: In the Development VM open a console and run: `cd ~/workspace;git clone git@github.com:Digitante/kitcat.git;`

Step 4: `git config --global user.email "your@email.com"`

Step 5: `git config --global user.name "Your Name Here"`

# Update Eclipse

Eclipse that comes with Ubuntu Studio is not recent enough (not even close) so this must be updated

Step 1: Open a Terminal Emulator from the Ubuntu menu

Step 2: `sudo apt-add-repository ppa:mmk2410/eclipse-ide-java`

Step 3: `sudo apt-get install eclipse-ide-java`

Step 4: edit the Eclipse desktop icon by right clicking and selecting Properties

Step 5: select the Launch tab and change command to 'eclipse-ide', click [Close]

Step 6: Launch Eclipse from the Desktop icon

Step 7: Click [Next >] in the import wizard twice, accept the licenses, click [Finish], [Install Anyway]

Step 8: [Restart Now]

Step 9: Select /home/lunatics/workspace as the workspace if asked

Step 10: Help->Install New Software

Step 11: Click [Add]

Step 12: PyDev / http://www.pydev.org/updates

Step 13: Select PyDev, click [Next >] twice

Step 14: Agree to licenses

Step 15: [Finish] click [OK] on message about unsigned content

Step 16: Select the only item in the list and click [OK]/[Accept Selected]

Step 17: Click [Yes] to restart Eclipse

Step 18: Preferences->PyDev->Python Interpreters->[Add]

Step 19: python3.5 ; /usr/bin/python3.5, click [OK] twice

Step 20: Select the Forced Builtins tab

Step 21: [New...], PyQt5, [OK]

Step 22: [Apply and Close]

# Import the KitCAT project into Eclipse

Step 1: File->Open Projects from the Filesystem, /home/lunatics/eclipse-workspace/kitcat, [Next >]

If asked, select the python3.5 interpreter and python 3.0-3.5 as the grammar

# Create a Qt Designer launcher (optional)

Step 1: Right-click the desktop and select Create Launcher

Step 2: name: Qt Designer ; Command: /usr/lib/x86_64-linux-gnu/qt5/bin/designer ; Working Directory: /home/lunatics/kitcat/src/ui

# Time Tracking

If you wish to track your time spent working on this project you can use Charm Time Tracker for this.

If you are using the Development Virtual Machine, Charm is pre-installed and there is a shortcut on the Desktop. Otherwise, download and install Charm Timetracker from https://github.com/KDAB/Charm#Downloads it is available for Linux, Windows, and MacOS.

Once setup and running select File->Import Task Definitions and open the /doc/CharmTaskDefintions.xml file from the project git repository. (Note that when this file is updated with new definitions simply re-run Import Task Definitions with the new file and it will update correctly without deleting your events).

From there you can select tasks from the drop down menu on the bottom of the window and submit monthly reports on time spent by selecting Window->Monthly Time Sheet and printing to a PDF.

## Useful links

[TACTIC 4.5.0 Source Distribution](http://community.southpawtech.com/sites/all/modules/pubdlcnt/pubdlcnt.php?file=http://54.205.99.138/sites/default/files/download/TACTIC%20-%20Enterprise/TACTIC-4.5.0.v01.zip&nid=9046)

