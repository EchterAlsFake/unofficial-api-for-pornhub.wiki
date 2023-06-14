This API relies on the following OOP objects.

# Client object
It's the core object capable of interacting with PH. It has a special session that all other objects use to make requests.
It is located in `phub/core.py`.

| Attribute           | Type               | Description                                               |
|---------------------|--------------------|-----------------------------------------------------------|
| `session`           | `requests.Session` | Client session for requests.                              |
| `creds`             | `dict`             | User credentials, if any.                                 |
| `_intents_to_login` | `bool`             | Guess on wether the client will be used for loggin.       |
| `account`           | `Account`          | Client's account OOP representation.                      |
| `logged`            | `bool`             | Wether the client is logged in with the provided account. |

> ### `__init__`
> ¤ *func* `__init__( username=None, password=None, session=None, autologin=False )`
> > Initialises a new [`Client`](https://github.com/Egsagon/PHUB/wiki/Classes#client-object) object.
> > 
> > The client can be used with or without client credentials.
> > 
> > | Argument    | Type               | Description                                                                                                                                     |
> > | ----------- |------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
> > | `username`  | `str`              |Optional username of the account to connect to.                                                                                                  |
> > | `password`  | `str`              | Optional password of the account to connect to.                                                                                                 |
> > | `session`   | `requests.Session` | Optional session to base the client from. Useful if you want to recover the session from an old [`Client`](https://github.com/Egsagon/PHUB/wiki/Classes#client-object) object.                                  |
> > | `autologin` |`bool`              | If `True`, will start login directly after the client initialisation. if not, you would have to call the `login()` method if you want to login. |
> 
> ### `login`
> ¤ *func* `login( throw=True )`
> > Attempt to post the credentials precised in the `__init__()` method.
> > 
> > | Argument | Type  | Description                                                                                             |
> > |----------|-------|---------------------------------------------------------------------------------------------------------|
> > | `throw`  | `str` | If `True`, if an error occurs during the process or if the authentification fails, will raise an error. |
> > 
> > Returns whether the authentification has failed or not.
> 
> ### `from_file`
> ¤ *classmethod* `from_file( data )`
> > Get credentials from a file, dictionnary object or JSON string and creates a new [`Client`](https://github.com/Egsagon/PHUB/wiki/Classes#client-object) object.
> > Useful to hide credentials from python files.
> > 
> > | Argument | Type                          | Description                     |
> > |----------|-------------------------------|---------------------------------|
> > | `data`   | `str` | `dict` | `TextIOBase` | The data to parse or read from. |
> > 
> > Returns a [`Client`](https://github.com/Egsagon/PHUB/wiki/Classes#client-object) object.
>
> ### `get`
> ¤ *func* `get( url=None, key=None, preload=True )`
> > Attempts to get a video knowing its PH URL or its viewkey. The viewkey is the argument passed into a video URL of 13 or 14 characters,
> > e.g. in `https://www.pornhub.com/view_video.php.viewkey=abcdefg123456`, the viewkey is `abcdefg123456`.
> > 
> > | Argument  | Type   | Description                                        |
> > |-----------|--------|----------------------------------------------------|
> > | `url`     | `str`  | The URL of the video.                              |
> > | `key`     | `str`  | The viewkey of the video.                          |
> > | `preload` | `bool` | Wether to fetch and parse the video automatically. |
> > 
> > Returns a [`Video`](https://github.com/Egsagon/PHUB/wiki/Classes#video-object) object.
> 
> ### `get_user`
> ¤ *func* `get_user( url=None, name=None )`
> > Fetch a PH user, channel, model or pornstar knowing either the URL of its profile, or its name.
> > 
> > Note: Fetching from a name only is an experimental feature.
> > 
> > | Argument  | Type  | Description                  |
> > |-----------|-------|------------------------------|
> > | `url`     | `str` | The URL of the user profile. |
> > | `name`    | `str` | The name of the user.        |
> > 
> > Returns a [`User`](https://github.com/Egsagon/PHUB/wiki/Classes#user-object) object.
> 
> ### `search`
> ¤ *func* `search( query )`
> > Send a query for videos on PH.
> > 
> > | Argument | Type  | Description                     |
> > |----------|-------|---------------------------------|
> > | `query`  | `str` | Word, sentence, etc. to search. |
> > 
> > Returns a [`VideoIterator`](https://github.com/Egsagon/PHUB/wiki/Classes#videoiterator-object) object.
> 
> ### `_call`
> ¤ *func* `_call( method, func, headers={}, data=None, simple_url=True, throw=True )`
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

Note: All properties are cached. Use `refresh()` to reload them.

| Attribute | Type     | Description             |
|-----------|----------|-------------------------|
| `client`  | `Client` | [`Client`](https://github.com/Egsagon/PHUB/wiki/Classes#client-object) parent.          |
| `url`     | `str`    | URL of the video.       |
| `key`     | `str`    | URL video viewkey.      |
| `page`    | `str`    | Raw video page.         |
| `data`    | `dict`   | Unobsucated video data. |

> ### `__init__`
> ¤ *func* `__init__( client, url, preload=False )`
> > Generate a new video object, knowing its absolute URL.
> > The initialisation requires a [`Client`](https://github.com/Egsagon/PHUB/wiki/Classes#client-object) object to handle requests.
> > 
> > | Argument  | Type     | Description                                         |
> > |-----------|----------|-----------------------------------------------------|
> > | `client`  | `Client` | The client object.                                  |
> > | `url`     | `str`    | The absolute URL of the video.                      |
> > | `preload` | `bool`   | Wether to automatically fetch and parse video data. |
> 
> ### `refresh`
> ¤ *func* `refresh( )`
> > Load or refresh the page of the video by sending a new requests to PH servers.
> > Will also parse and resolve any obfuscation made on the video data.
> 
> ### `_lazy`
> ¤ *func* `_lazy( )`
> > Used internally. Same as `refresh()` but uses a cache system.
> > 
> > Returns the video clean data as `dict` object.
> 
> ### `download`
> ¤ *func* `download( path, quality, quiet=False, callback=None, max_retries=5 )`
> > Download a PH video locally.
> > 
> > | Argument      | Type       | Description                                                                                           |
> > |---------------|------------|-------------------------------------------------------------------------------------------------------|
> > | `path`        | `str`      | File path or directory path. If directory, will use the title of the video as filename.               |
> > | `quality`     | `Quality`  | Desired [`quality`](https://github.com/Egsagon/PHUB/wiki/Classes#quality-object) of the video.                                                                         |
> > | `quiet`       | `bool`     | If True, will use logging to show video downloading progress.                                         |
> > | `callback`    | `Callable` | If set, will constantly update progress by passing `current` and `total` arguents into this function. |
> > | `max_retries` | `int`      | Maximum retries for fetching one segment. If the download still fails after, segment will be skipped. |
> 
> ### `get_M3U`
> ¤ *func* `get_M3U( quality, process=True )`
> > Fetch the URL of the video M3U file containing segments for a certain [`quality`](https://github.com/Egsagon/PHUB/wiki/Classes#quality-object).
> > Optionally, process the file by fetching and parsing it.
> > 
> > This is useful if you do not want to use the `download()` method and want to download a video using a threaded downloader.
> > 
> > | Argument  | Type      | Description                             |
> > |-----------|-----------|-----------------------------------------|
> > | `quality` | `Quality` | Desired [`quality`](https://github.com/Egsagon/PHUB/wiki/Classes#quality-object) of the video.           |
> > | `process` | `bool`    | Wether to fetch and parse the M3U file. |
> > 
> > Returns the URL of the file if `process` is `False`, else a list of URLs for each video segment.
> /

> ### *prop:* `title`
>
> > The title of the video.
>
> ### *prop:* `image_url`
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
> ### *prop:* `is_vertical`
>
> > Wether the video is in vertical mode.
>
> ### *prop:* `duration`
>
> > The duration of the video as a `timedelta` object.
> > To get time as an `int` in seconds, use:
> > ```python
> > seconds = video.duration.total_seconds()
> > ```
>
> ### *prop:* `tags`
>
> > Get a list of [`Tag`](https://github.com/Egsagon/PHUB/wiki/Classes#tag-object) objects, each representing a tag of the video.
>
> ### *prop:* `like`
>
> > [`Like`](https://github.com/Egsagon/PHUB/wiki/Classes#like-object) dataclass of the video. Represent likes and dislikes of the video.
>
> ### *prop:* `views`
>
> > Number of views of the video as an `int`.
>
> ### *prop:* `hotspots`
>
> > List of each location of a hotspot on a video, in seconds.
>
> ### *prop:* `date`
>
> > The release date of the video as a `datetime` object.
>
> ### *prop:* `author`
>
> > A [`User`](https://github.com/Egsagon/PHUB/wiki/Classes#user-object) object representing the author of the video.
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

| Attribute    | Type       | Description                        |
|--------------|------------|------------------------------------|
| `client`     | `Client`   | [`Client`](https://github.com/Egsagon/PHUB/wiki/Classes#client-object) parent.                     |
| `url`        | `str`      | URL of the page the videos are on. |
| `index`      | `int`      | Current generator index.           |
| `page_index` | `int`      | Current generator page index.      |
| `videos`     | `list`     | Current generator unparsed videos. |
| `page`       | `str`      | Current generator unparsed page.   |
| `corrector`  | `Callable` | Video parsing corrector function.  |

> ### `__init__`
> ¤ *func* `__init__( client, url, corrector=None )`
> > Creates a new video iterator.
> > 
> > | Argument    | Type       | Description                          |
> > |-------------|------------|--------------------------------------|
> > | `client`    | `Client`   | [`Client`](https://github.com/Egsagon/PHUB/wiki/Classes#client-object) object to base from.          |
> > | `url`       | `str`      | URL of the page containing videos.   |
> > | `corrector` | `Callable` | Function to call to correct parsing. |
>
> ### `get`
> ¤ *func* `get( index )`
> > Get a specific video at a certian index. Can also be called using `__getitem__`.
> > 
> > | Argument | Type  | Description         |
> > |----------|-------|---------------------|
> > | `index`  | `str` | Index of the video. |
> >
> > Returns a [`Video`](https://github.com/Egsagon/PHUB/wiki/Classes#video-object) object.
> 
> ### `len`
> ¤ *func* `len( )`
> > Get the amount of videos in the iterator.
> > Works only for iterators emaning from a query.
> > May occur errors.
> > 
> > Returns an `int` object.
> 
> ### `_get_page`
> ¤ *func* `_get_page( index )`
> > Used internally to fetch and parse a single page.
> > 
> > | Argument | Type  | Description        |
> > |----------|-------|--------------------|
> > | `index`  | `str` | Index of the page. |
> 
> /

# Account object
This object regroups everything related to a PH account.
It is initialised during a [`Client`](https://github.com/Egsagon/PHUB/wiki/Classes#client-object) object initialisation.
if the [`Client`](https://github.com/Egsagon/PHUB/wiki/Classes#client-object) does not intents to login, the object will be `None`, e.g:
```python
>>> vanilla_client = phub.Client()
>>> vanilla_client.account
None

>>> login_client = phub.Client('user', 'pass')
>>> login_client.account
<phub.Core.Account name='user'>
```

| Attribute | Type     | Description               |
|-----------|----------|---------------------------|
| `client`  | `Client` | [`Client`](https://github.com/Egsagon/PHUB/wiki/Classes#client-object) parent.            |
| `name`    | `str`    | Name of the account user. |

> ### `__new__`
> > ¤ *func* `__init__( client )`
> > Checks if client intents to log in and decides whether to create the object.
> > 
> > Returns a new empty `Account` object or `None`.
> 
> ### `__init__`
> > ¤ *func* `__init__( client )`
> > Create a new `Account instance` from a [`Client`](https://github.com/Egsagon/PHUB/wiki/Classes#client-object) object.
> 
> ### *prop:* `recommended`
> 
> > PH recommendations for the account, as a [`VideoIterator`](https://github.com/Egsagon/PHUB/wiki/Classes#videoiterator-object) object.
>
> ### *prop:* `watched`
> 
> > Video watching history, as a [`VideoIterator`](https://github.com/Egsagon/PHUB/wiki/Classes#videoiterator-object) object.
> 
> ### *prop:* `liked`
> 
> > Liked videos, as a [`VideoIterator`](https://github.com/Egsagon/PHUB/wiki/Classes#videoiterator-object) object.
> 
> /

# User object
Represents a PH account. Not to be confused with an [`Account`](https://github.com/Egsagon/PHUB/wiki/Classes#account-object) object, which refers to the currently logged in [`Client`](https://github.com/Egsagon/PHUB/wiki/Classes#client-object) account.
PH users are repartited in multiple categories (from what i understood):
- `user` -- A random user, not really a content creator.
- `model` / `pornstar` -- A content creator or an actor but that does not publish himself
- `channel` -- A channel or a subchannel of a bigger channel.

| Attribute | Type  | Description                 |
|-----------|-------|-----------------------------|
| `name`    | `str` | Name of the user.           |
| `path`    | `str` | Short URL of the user page. |

> ### `from_video`
> ¤ *class* `from_video( video )`
> > Find the user in a video.
> > 
> > | Argument | Type    | Description              |
> > |----------|---------|--------------------------|
> > | `video`  | `Video` | The [`Video`](https://github.com/Egsagon/PHUB/wiki/Classes#video-object) to parse from. |
> 
> ### `get`
> ¤ *class* `get( client, url=None, name=None )`
> > Find a user on PH knowing only its channel URL or its name, basing from a [`Client`](https://github.com/Egsagon/PHUB/wiki/Classes#client-object) object.
> > 
> > | Argument | Type    | Description              |
> > |----------|---------|--------------------------|
> > | `video`  | `Video` | The [`Video`](https://github.com/Egsagon/PHUB/wiki/Classes#video-object) to parse from. |
> > | `url`    | `str`   | URL of the user channel. |
> > | `name`   | `str`   | User name.               |
> 
> ### *prop:* `videos`
> 
> > Get all videos pulished by the channel, as a [`VideoIterator`](https://github.com/Egsagon/PHUB/wiki/Classes#videoiterator-object) object.
> 
> /

# Like object
Dataclass that represents likes and disklikes for a [`Video`](https://github.com/Egsagon/PHUB/wiki/Classes#video-object).

| Attribute | Type  | Description  |
|-----------|-------|--------------|
| `up`      | `int` | Up thumbs.   |
| `down`    | `int` | Down thumbs. |

# Tag object
Dataclass that represents a [`Video`](https://github.com/Egsagon/PHUB/wiki/Classes#video-object) tag.

| Attribute | Type  | Description                           |
|-----------|-------|---------------------------------------|
| `name`    | `str` | Name of the tag.                      |
| `count`   | `int` | How many times the tag appears on PH. |

# Quality object
Frozen class representing a quality for a [`Video`](https://github.com/Egsagon/PHUB/wiki/Classes#video-object) to download.

| Attribute | Type        | Description           |
|-----------|-------------|-----------------------|
| `value`   | `str | int` | Value of the quality. |

> ### `__init__`
> ¤ *func* `__init__( value )`
> > Generate a new [`quality`](https://github.com/Egsagon/PHUB/wiki/Classes#quality-object) object. Value can either be absolute (`int`), or a preset (`BEST`, `HALF`, `WORST`).
> > 
> > | Argument | Type        | Description    |
> > |----------|-------------|----------------|
> > | `value`  | `str | int` | Quality value. |
> 
> ### `select`
> ¤ *func* `select( quals )`
> > Select the appropriate [`quality`](https://github.com/Egsagon/PHUB/wiki/Classes#quality-object) in a dictionnary.
> > 
> > | Argument | Type   | Description                                  |
> > |----------|--------|----------------------------------------------|
> > | `quals`  | `dict` | Dict linking absolute qualities to M3U URLs. |
> > 
> > Returns a `str` URL.
> 
> /

##### EOF