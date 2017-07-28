# KitCAT: The Kit for Creative Arts Teamwork

_Initial Goal: "Herding cats made possible..."_

This is a project started by the [Lunatics!](http://lunatics.tv) animated series project, with the goal of providing application-embedded support for interacting with a TACTIC project-management server. [TACTIC](http://community.southpawtech.com/community/) was originally developed in a Maya shop and doesn't have much integration with free-software creative applications, such as [Blender](http://blender.org), [Ardour](http://ardour.org/), [Audacity](http://www.audacityteam.org/), [Inkscape](http://inkscape.org), [Gimp](http://gimp.org), [Krita](http://krita.org), and so on. Our aim is to fill that gap in our workflow for Lunatics! production.

The proposed architecture is to create a Python app that provides a Qt-based graphical interface via [PySide](https://wiki.qt.io/PySide). This app will provide access to basic TACTIC functionality via its [Client API](http://community.southpawtech.com/tactic-developer_client-api.html). It will also receive context information via [JSON](http://json.org/) interprocess communication from supported applications. Application support will then typically be added by providing a KitCAT plugin for each.

The plugin will collect context information appropriate to the type of application and file to be managed. It will then awaken the KitCAT GUI app (either launch it or simply bring it to the front), load the context for the file to be managed, and transfer control to KitCAT. KitCAT will then query the TACTIC server to check the relationship of the file to the repo, find open tickets/messages on it, etc. KitCAT will then be able to give all of the project-related information about the file to the artist:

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

The GUI client will also be able to pull files from the TACTIC repo, find assigned files and/or notes, etc. And the artist should be able to make notes or respond to discussions (this might work by opening the web browser on the correct discussion in TACTIC, rather than chatting in the KitCAT program). This will include doing things like a "dependency pull" where not only the requested file, but any additional files it needs to render or be edited are pulled (I _think_ the TACTIC server may already be able to determine this for Blender files, but if not, we'll need to script it).

In this way, KitCAT will serve a similar function for creative arts projects that a good VCS client does for programming projects.

The focus is on contributing artists. It is assumed that TACTIC _project management_ tasks will be conducted using the web interface, and so they are out-of-scope for KitCAT (at least for now). The idea here is to provide access that appears to be embedded directly in the artists' applications (in fact, the program will run standalone, with only the plugins embedded, but the effect should be similar -- with the additional advantage of keeping a consistent interface across applications). We want to reduce the friction to the point where artists will actually enjoy using KitCAT because it makes their work easier and contribute to a "[flow experience](https://en.wikipedia.org/wiki/Flow_(psychology))" in a team project.

[How to contribute to developing on this project](https://github.com/Digitante/kitcat/wiki/Developers---Getting-Started)