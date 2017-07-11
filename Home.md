# KitCAT: The Kit for Creative Arts Teamwork

_Initial Goal: "Herding cats made possible..."_

This is a project started by the Lunatics! animation project, with the goal of providing application-embedded support for interacting with a TACTIC project-management server. TACTIC was originally developed in a Maya shop and doesn't have much integration with free-software creative applications, such as Blender, Ardour, Audacity, Inkscape, Gimp, Krita, and so on. Our aim is to fill that gap.

The proposed architectures is to create a Python app that provides a Qt-based graphical interface via PySide. This app will provide access to basic TACTIC functionality via web API. It will also receive context information via JSON interprocess communication from supported applications. Application support will then typically be added by providing a KitCAT plugin for each.

The plugin will collect context information appropriate to the type of application and file to be managed. It will then awaken the KitCAT GUI app (either launch it or simply bring it to the front), load the context for the file to be managed, and transfer control to KitCAT. KitCAT will then query the TACTIC server to check the relationship of the file to the repo, find open tickets/messages on it, etc. KitCAT will then be able to give the artist all of the project-related information about the file to the artist:

* Is the file in the repo?
* Is the file up-to-date?
* Who has worked on the file?
* Who made the last changes?
* When was it last changed?
* Director's notes on the file?
* Dependencies for the file (e.g. linked files)
* Is it all here?
* Does it need to be updated?
* Are there any conflicts?

In this way, KitCAT will serve a similar function for creative arts projects that a good VCS client does for programming projects.

The focus is on contributing artists. It is assumed that serious TACTIC project management tasks will be conducted using the web interface. The idea here is to provide access that appears to be embedded directly in the artists' applications (in fact, the program will run standalone, with only the plugins embedded, but the effect should be similar -- with the additional advantage of keeping a consistent interface across applications).

