## I got the files, now what?

You'll want to extract the files somewhere convenient. For Windows users, you can create a folder right on the `C:` drive called "NeocitiesNET" and extract the files to that folder (`C:\NeocitiesNet`).

Next, you'll want to add the program to your operating system's PATH variable. The PATH variable is a special type of operating system environment variable that holds a list of programs that can be launched from the command line without the user having to supply the entire directory path to the program on their computer. 

<details>
<summary>Adding on Windows</summary>

To add NeocitiesNET to your PATH variable on Windows, open the Start menu and type the word "Environment", which will cause the option "Edit the System Environment Variables" to appear. Clicking on that option will open the System Properties window; from that window, click the "Environment Variables..." button to open the Environment Variables window.

The Environment Variables window will have two sections: the top will be environment variables for the current user, and the bottom will be environment variables for all users on the system. You want to edit the PATH variable for the current user (you!), so click on the "Path" variable in the top box, and then click the "Edit" button associated with the top box. This will open a new window allowing you to add new or edit existing items for the PATH variable.

Click on "New" and input the path to the Neocities.NET .EXE file (`C:\NeocitiesNET\NeocitiesNET.exe`), then press enter to save it. Click "Ok" and then close all of the windows associated with the environment variables.
</details>

Now that you've added Neocities.NET to your path, open up your terminal and type `neocitiesnet --help`. If you added the program to your PATH correctly, you should see several commands appear on screen and a brief explanation of what they do.