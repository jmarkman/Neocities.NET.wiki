# Official Documentation

The official documentation for the Neocities API can be found here: [https://neocities.org/api](https://neocities.org/api)

# The GET Endpoints

The GET endpoints work as one would expect them to. There wasn't any struggle to get these to spit out the right data.

## /api/list

`list` will list every single file and some of its metadata on your website.

**path:** The filename and its extension as a string. If the file is in a directory, the path to the file will precede the filename and its extension.

**is_directory:** Whether or not the file on the website is a folder. This is a bool value, i.e., either `true` or `false`.

**size:** The file's size in bytes.

**updated_at:** When the file was last updated. This is a date and time that adheres to RFC 2822; if you're developing with C#, `DateTime` can parse it.

**sha1_hash:** The SHA1 hash for the file in question. I wouldn't really upload anything truly sensitive to Neocities in the first place, but know that they're using SHA1.

## /api/list?path

`list?path=foo` will list every single file and some of its metadata from the specified directory on your website. It will return the same data from the `list` call.

## /api/info

`info` will return metadata about your website.

**sitename:** The name of your website.

**hits:** The number of times users have clicked on the link to your website and landed there.

**created_at:** When your website was officially set up on Neocities. Adheres to RFC 2822.

**last_updated:** The last time your website received an update (i.e., a new file was uploaded, a file was deleted, content edited). Adheres to RFC 2822.

**domain:** This is an assumption as there's no documentation on what will be returned: if your website has a custom domain, it'll be shown here.

**tags:** The tags associated with your websites on Neocities itself.

## /api/info?sitename

`info?sitename=cool-web` will return metadata about the website `cool-web.neocities.org`. It will return the same data defined in the regular `info` call.

## /api/key

`key` will return the API key associated with your site. Not entirely useful if you're already authenticating with an API key, but if your site doesn't already have an API key associated with it (i.e., you're using `username/sitename:password` to authenticate with the API), it'll generate an API key for you and return it.

# The POST Endpoints

## /api/upload

The `upload` endpoint accepts a single file for uploading. Since this is a POST request, you'll need to create a [MultipartFormDataContent](https://docs.microsoft.com/en-us/dotnet/api/system.net.http.multipartformdatacontent?view=netcore-3.1) in C# or equivalent in other languages and attach your file to the request that way. Standard.

However, what's unique about the `upload` endpoint is that the `name` you provide to the file will be the file's location on your website's filesystem. For uploading single files right to your website, you can just specify the filename and extension (i.e., `foo.webm`) and it'll push it right to the root of your website's filesystem. If you want to send your file to a certain directory, you need to specify the directory as part of the name when adding the data to your `MultipartFormDataContent` or even a `cURL` request, so the name property would look something like `./baz/bar/foo.webm`.

## /api/delete

The `delete` endpoint documentation is deceiving because the way the url parameters are formed isn't what one would normally expect. There's a `filenames` argument that says it takes an array of filenames, but it's not really in the way one would normally expect. Instead of something like

`/api/delete?filenames[]=file1.png,file2.jpg,file3.wav`

or

`/api/delete?filenames=[file1.png,file2.jpg,file3.wav]` 

it's all done up as a POST request. Because of that, it can be wrapped up in a [FormUrlEncodedContent](https://docs.microsoft.com/en-us/dotnet/api/system.net.http.formurlencodedcontent?view=netcore-3.1) object in C# and that object can receive an array of filenames, each with the key `filenames[]`. Dynamically typed languages can simply just pass a dictionary.

Singular deletions look like

`/api/delete?filenames[]=file1.png`