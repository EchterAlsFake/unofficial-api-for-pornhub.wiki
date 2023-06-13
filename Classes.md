This API relies on the following OOP objects.

# Client object
It's the core object capable of interacting with PH. It has a special session that all other objects use to make requests.
It is located in `phub/core.py`.

> ### [function](https://github.com/Egsagon/PHUB/blob/master/assets/func.png) `__init__( username=None, password=None, session=None, autologin=False )`
> 
> > Initialises a new Client object.
> > 
> > The client can be used with or without client credentials.
> > 
> > | Argument    | Type               | Description                                                                                                                                     |
> > | ----------- |------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
> > | `username`  | `str`              |Optional username of the account to connect to.                                                                                                  |
> > | `password`  | `str`              | Optional password of the account to connect to.                                                                                                 |
> > | `session`   | `requests.Session` | Optional session to base the client from. Useful if you want to recover the session from an old Client object.                                  |
> > | `autologin` |`bool`              | If `True`, will start login directly after the client initialisation. if not, you would have to call the `login()` method if you want to login. |
> 
> ### [function](https://github.com/Egsagon/PHUB/blob/master/assets/func.png) `login( throw=True )`
> > 
> > Attempt to post the credentials precised in the `__init__()` method.
> > 
> > | Argument | Type  | Description                                                                                             |
> > |----------|-------|---------------------------------------------------------------------------------------------------------|
> > | `throw`  | `str` | If `True`, if an error occurs during the process or if the authentification fails, will raise an error. |
> > 
> > Returns whether the authentification has failed or not.
> 
> ### [function](https://github.com/Egsagon/PHUB/blob/master/assets/func.png) `from_file( data )`
> 
> > Get credentials from a file, dictionnary object or JSON string and creates a new `Client` object.
> > Useful to hide credentials from python files.
> > 
> > | Argument | Type                          | Description                     |
> > |----------|-------------------------------|---------------------------------|
> > | `data`   | `str` | `dict` | `TextIOBase` | The data to parse or read from. |
> > 
> > Returns a `Client` object.
>
> ### [function](https://github.com/Egsagon/PHUB/blob/master/assets/func.png) `get( url=None, key=None, preload=True )`
> 
> > Attempts to get a video knowing its PH URL or its viewkey. The viewkey is the argument passed into a video URL of 13 or 14 characters,
> > e.g. in `https://www.pornhub.com/view_video.php.viewkey=abcdefg123456`, the viewkey is `abcdefg123456`.
> > 
> > | Argument  | Type   | Description                                        |
> > |-----------|--------|----------------------------------------------------|
> > | `url`     | `str`  | The URL of the video.                              |
> > | `key`     | `str`  | The viewkey of the video.                          |
> > | `preload` | `bool` | Wether to fetch and parse the video automatically. |
> > 
> > Returns a `Video` object.
> 
> ### [function](https://github.com/Egsagon/PHUB/blob/master/assets/func.png) `get_user( url=None, name=None )`
> 
> > Fetch a PH user, channel, model or pornstar knowing either the URL of its profile, or its name.
> > 
> > Note: Fetching from a name only is an experimental feature.
> > 
> > | Argument  | Type  | Description                  |
> > |-----------|-------|------------------------------|
> > | `url`     | `str` | The URL of the user profile. |
> > | `name`    | `str` | The name of the user.        |
> > 
> > Returns a `User` object.
> 
> ### [function](https://github.com/Egsagon/PHUB/blob/master/assets/func.png) `search( query )`
> 
> > Send a query for videos on PH.
> > 
> > | Argument | Type  | Description                     |
> > |----------|-------|---------------------------------|
> > | `query`  | `str` | Word, sentence, etc. to search. |
> > 
> > Returns a `VideoIterator` object.
> 
> ### [function](https://github.com/Egsagon/PHUB/blob/master/assets/func.png) `_call( method, func, headers={}, data=None, simple_url=True, throw=True )`
> 
> > Send a custom request to PH servers.
> > 
> > | Argument     | Type   | Description                                                        |
> > |--------------|--------|--------------------------------------------------------------------|
> > | `method`     | `str`  | Request method to use (GET, POST, PUT, etc.).                      |
> > | `func`       | `str`  | Relative or absolute URL to send the request to.                   |
> > | `headers`    | `dict` | Additional headers to send with the request.                       |
> > | `data`       | `dict` | Optionnal payload of the request.                                  |
> > | `simple_url` | `bool` | Precise wether the `func` argument should be relative or absolute. |
> > | `throw`      | `bool` | If an error occurs or the request fails, raises an error.          |
> > 
> > Returns a `request.Response` object.
> >
> /

# Video object
Represents a PH video.

Note: All *cached properties* 

> ### [function](https://github.com/Egsagon/PHUB/blob/master/assets/func.png) `__init__( client, url, preload=False )`
>
> > Generate a new video object, knowing its absolute URL.
> > The initialisation requires a `Client` object to handle requests.
> > 
> > | Argument  | Type     | Description                                         |
> > |-----------|----------|-----------------------------------------------------|
> > | `client`  | `Client` | The client object.                                  |
> > | `url`     | `str`    | The absolute URL of the video.                      |
> > | `preload` | `bool`   | Wether to automatically fetch and parse video data. |
> 
> ### [function](https://github.com/Egsagon/PHUB/blob/master/assets/func.png) `refresh( )`
> 
> > Load or refresh the page of the video by sending a new requests to PH servers.
> > Will also parse and resolve any obfuscation made on the video data.
> 
> ### [function](https://github.com/Egsagon/PHUB/blob/master/assets/func.png) `_lazy( )`
> 
> > Used internally. Same as `refresh()` but uses a cache system.
> > 
> > Returns the video clean data as `dict` object.
> 
> ### [function](https://github.com/Egsagon/PHUB/blob/master/assets/func.png) `download( path, quality, quiet=False, callback=None, max_retries=5 )`
> 
> > Download a PH video locally.
> > 
> > | Argument      | Type       | Description                                                                                           |
> > |---------------|------------|-------------------------------------------------------------------------------------------------------|
> > | `path`        | `str`      | File path or directory path. If directory, will use the title of the video as filename.               |
> > | `quality`     | `Quality`  | Desired quality of the video.                                                                         |
> > | `quiet`       | `bool`     | If True, will use logging to show video downloading progress.                                         |
> > | `callback`    | `Callable` | If set, will constantly update progress by passing `current` and `total` arguents into this function. |
> > | `max_retries` | `int`      | Maximum retries for fetching one segment. If the download still fails after, segment will be skipped. |
> 
> ### [function](https://github.com/Egsagon/PHUB/blob/master/assets/func.png) `get_M3U( quality, process=True )`
> 
> > Fetch the URL of the video M3U file containing segments for a certain quality.
> > Optionally, process the file by fetching and parsing it.
> > 
> > This is useful if you do not want to use the `download()` method and want to download a video using a threaded downloader.
> > 
> > | Argument  | Type      | Description                             |
> > |-----------|-----------|-----------------------------------------|
> > | `quality` | `Quality` | Desired quality of the video.           |
> > | `process` | `bool`    | Wether to fetch and parse the M3U file. |
> > 
> > Returns the URL of the file if `process` is `False`, else a list of URLs for each video segment.
> 

> ### [property](cached-property) `title`
>
> > The title of the video.
>
> ### [property](cached-property) `image_url`
> 
> > The image URL of the video.
> > To fetch, use something like:
> > ```python
> > url = video.image_url
> > image = video.client._call('GET', url, simple_url = False)
> > 
> > # Do something, e.g. save the image
> > with open('image.png', 'wb') as file:
> >     file.write(image.content)
> > ```
>
> ### [property](cached-property) `is_vertical`
>
> > Wether the video is in vertical mode.
>
> ### [property](cached-property) `duration`
>
> > The duration of the video as a `timedelta` object.
> > To get time as an `int` in seconds, use:
> > ```python
> > seconds = video.duration.total_seconds()
> > ```
>
> ### [property](cached-property) `tags`
>
> > Get a list of `Tag` objects, each representing a tag of the video.
>
> ### [property](cached-property) `like`
>
> > `Like` dataclass of the video. Represent likes and dislikes of the video.
>
> ### [property](cached-property) `views`
>
> > Number of views of the video as an `int`.
>
> ### [property](cached-property) `hotspots`
>
> > List of each location of a hotspot on a video, in seconds.
>
> ### [property](cached-property) `date`
>
> > The release date of the video as a `datetime` object.
>
> ### [property](cached-property) `author`
>
> > A `User` object representing the author of the video.
>
> /


# VideoIterator object
This object is a representation of a scrollable PH page that contains multiple videos, possiblyu within multiple pages.
The object is capable of acting as a list or as a generator. E.g.:
```python
record = VideoIterator(...)

# Get a specific video at a certain index
video = record[i]

# Iterate through videos
for video in record:
    print(video.title)

# Note: Be careful with that kind of iteration,
# it will fetch indefinitely until it reaches the end.
```

> ### [function](https://github.com/Egsagon/PHUB/blob/master/assets/func.png) `__init__( client, url, corrector=None )`
>
> > ...
>
> ### [function](https://github.com/Egsagon/PHUB/blob/master/assets/func.png) `get( index )`
>
> > ...
>
> ### [function](https://github.com/Egsagon/PHUB/blob/master/assets/func.png) `len( )`
>
> > ...
>
> ### [function](https://github.com/Egsagon/PHUB/blob/master/assets/func.png) `_get_page( index )`
>
> > ...
>
> /

# Account object

# User object

# Like object

# Tag object

# Quality object