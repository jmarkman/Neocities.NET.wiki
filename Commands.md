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

#### --sitedatafor, -A

`neocitiesnet get --sitedatafor [website name]` will print the metadata of the website provided to the command. The information logged will be the same as when calling `--mysitedata`.

#### --apikey, -k

`neocitiesnet get --apikey` will retrieve the API key associated with your website. Mostly useful if you're using username/sitename:password authentication, because if you haven't generated an API key for your website, calling `--apikey` will signal to the Neocities API that it should generate an API key for your website. It'll then provide the newly created API key to this command, logging it to your console.

#### --json, -j

If you'd like to see the raw JSON from the Neocities API endpoint, append the `--json` or `-j` option to the GET option that you're trying to call. For example, `neocitiesnet get --allfiles --json` will return the json for all of the files on your Neocities website. The `--json` option is handy if you'd like to pipe the output of the command to a JSON file on your local computer in whichever shell scripting language you're using.

## POST Commands

#### --upload, -u

`neocitiesnet modify --upload [filepath]` will upload the item specified to your website. If a directory is specified, this command will upload all of the files and the contents of any subdirectories in the local directory to their correct remote directories.

#### --delete, -d

`neocitiesnet modify --delete [remote filepath]` will delete the specified item from your website. You can specify multiple remote files to delete by separating them with a colon (`:`).

## Account Commands

#### --addkey

`neocitiesnet account --addkey [username/sitename]:[API key]` will add the API key associated with your website/one of your websites to the account manager, with your username or site name as an identifier.

#### --addpass

`neocitiesnet account --addkey [username]:[password]` will add your account/website password to the account manager, with your username or site name as an identifier.

#### --updatekey

`neocitiesnet account --updatekey [username/sitename]:[new/updated API key]` will update the API key for the associated username/site name.

#### --updatepass

`neocitiesnet account --updatepass [username/sitename]:[new/updated password]` will update the password for the associated username/site name.

#### --use

`neocitiesnet account --use [username/sitename]` will set the provided account to be the primary account for API operations.

#### --delete

`neocitiesnet account --delete [username/sitename]` will delete the provided account from the list of accounts you have added so far.