## GET Commands

#### --allfiles, -f

`neocitiesnet get --allfiles` will list all of the files stored on the remote server for your Neocities website. Each file listed will display the following data (if a given piece of datum is present for that file's property):

* The name of the file
* Whether or not this file is a directory
* The size of the file in kilobytes ([base 10, denoted as kB](https://en.wikipedia.org/wiki/Kilobyte#Base_10_(1000_bytes)))
* When that file was last updated
* The SHA-1 hash for this file

#### --filesin, -F

`neocitiesnet get --filesin [remote folder]` will list all of the files in the specified folder. Each file in the folder will have the same information reported for each file in the folder as in `--allfiles`.

#### --mysitedata, -a

`neocitiesnet get --mysitedata` will print the metadata associated with your website to the console window. The information reported will be:

* The name of your website
* The total number of all-time hits (visits) your website has
* The date your site was originally created
* The date your site was last updated/modified
* The custom domain for your site, if applicable
* The tags you have associated with your website