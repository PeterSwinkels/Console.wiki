[About]

This program acts like rudimentary cmd shell. The commands are basic but do really work. Avoid exiting the program through its main window system menu, this will instantly terminate Microsoft Visual Basic which will result in a loss of any unsaved code.

[Tips]

Add the following section to the project (*.vbp) file:

[VBCompiler]

LinkSwitches=/SUBSYSTEM:CONSOLE

This will create an executable that fully runs as a console program instead of a GUI program that happens to have a console window.