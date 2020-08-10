## Add an account

In order to access the Neocities API, you'll need to have some kind of authentication. Neocities.NET stores this information locally for you. Add an account to Neocities.NET with either `neocitiesnet account --addkey` or `neocitiesnet account -addpass`

#### Add an API Key

Regardless of whether or not you're a Neocities supporter (i.e., you have more than one website associated with your account), I suggest generating an API key by going to your Neocities settings, clicking "Manage Site Settings" for the website you want to interact with, and then clicking on the "API Key" tab to either generate or copy your site's API key. Once you have your site's API key, add it:

`neocitiesnet account --addkey [Name]:[ApiKey]`

#### Add a Username and Password

If for some reason you'd like to authenticate using your username and password, Neocities.NET supports this as well. Add your username and password like so:

`neocitiesnet account --addpass [Name]:[Password]`

For Neocities supporters who have access to more than one website under one account, the [Name] parameter will be the name of your Neociites website. For me, this might look like:

`neocitiesnet account --addpass jmarkman:TotallyNot_hunter2`

`neocitiesnet account --addpass test-account:hunter3`

## Switching Accounts

If you're a Neocities supporter, Neocities.NET can manage the credentials for your websites. You can switch between accounts like so: 

`neocitiesnet account --use [Name]`

"Name" in this case is whatever identifier you used for your API key. If I wanted to switch to my normal account from my test account, I would type

`neocitiesnet account --use jmarkman`

Switching back to my test account would look like 

`neocitiesnet account --use test-account`

## Get Some Data

See a list of all the files on your website by typing

`neocitiesnet get --allfiles`