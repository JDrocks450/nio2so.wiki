# TSOView2
TSOView2 is a program that is used to research different file types used by The Sims Online: Pre-Alpha

## UI Script (*.uis) Viewer
Visiting File... Open... The Sims Online UI Script File... will allow you to use this editor.

### Visual Editor
![image](https://github.com/JDrocks450/nio2so/assets/16988651/58ca3435-30c1-4c10-abca-625e33fa76b1)

This view will visually show you what the UI Object could look like. It will require some tinkering to get it just right.

You can click on any control to bring up a context menu. From there, you can hide a component if it's in your way. (Buttons can be Enabled/Disabled)

Additionally, you can also select from the listing on the right to make controls Visible/Invisible.

(UI States is a planned feature)

### Document Object Model Viewer
![image](https://github.com/JDrocks450/nio2so/assets/16988651/fa38e7e6-de81-41f3-ba36-e07673f86437)

A UI Script file is interpreted by TSOView2 into a Document Object Model. The model is laid out on the left.

Clicking any Document Object will bring up information about it including what properties it has applied and which are inherited.

### Asset References
![image](https://github.com/JDrocks450/nio2so/assets/16988651/3cea258e-8889-400e-a72c-15667644ef39)

CST files are used by TSO to store String Tables (left)

On the right, are the file names of the images used to compose the UI Object. Any missing references can be manually applied here.