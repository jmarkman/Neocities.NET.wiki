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

## Where does a "shell scripting language" come in?

It's feasible to upload single files by hand-typing `neocitiesnet modify --upload path/to/my/cool/file.webm`, but wouldn't it be great if you could upload batches of files and/or folders to your Neocities website by just typing a command name? That's where a shell scripting language comes in handy. Two well-known shell scripting languages are Bash and PowerShell. 

For Windows users, I would recommend carving out a few afternoons to [learn about PowerShell](https://docs.microsoft.com/en-us/powershell/scripting/learn/ps101/01-getting-started?view=powershell-5.1) and experiment with making your own scripts to use from your PowerShell profile.

An example of how I use Neocities.NET and PowerShell is to synchronize my [Hugo blog](https://gohugo.io/) from my local PC to my Neocities website. I have something similar to the following script that generates my blog using Hugo's CLI and then uploads the output to my Neocities website using Neocities.NET:

```powershell
function Update-Neocities 
{
    Write-Output "Updating blog..."
    Set-Location C:\Users\jon\Documents\MyBlog
    Push-Location

    Write-Output "Calling 'hugo' to build website"
    hugo.exe

    Set-Location .\public

    NeocitiesNET.exe modify --upload Get-Location
}
```

Whenever I write a post and want to update my blog, I can simply type `Update-Neocities` (or `update-neocities`) from the command line and it'll automagically build my website with its new content and push it to Neocities!

---

Now you're ready to start using the CLI for real. Head on over to the regular [Getting Started](https://github.com/jmarkman/Neocities.NET/wiki/Getting-Started) page to get a look at the commands offered by Neocities.NET.