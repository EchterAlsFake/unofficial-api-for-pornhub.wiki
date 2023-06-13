This API relies on the following OOP objects.

# Client object
It's the core object capable of interacting with PH. It has a special session that all other objects use to make requests.
It is located in `phub/core.py`.

> ### `class Client`
> > #### `__init__( username=None, password=None, session=None, autologin=False )`
> > 
> > Initialises a new Client object.
> > 
> > The client can be used with or without client credentials.
> > 
> > | Argument    | Type               | Description                                                                                             |
> > | ----------- |------------------- | ------------------------------------------------------------------------------------------------------- |
> > | `username`  | `str`              |Optional username of the account to connect to. |
> > | `password`  | `str`              | Optional password of the account to connect to. |
> > | `session`   | `requests.Session` | Optional session to base the client from. Useful if you want to recover the session from an old Client object. |
> > | `autologin` |`bool`              | If `True`, will start login directly after the client initialisation. if not, you would have to call the `login()` method if you want to login. |
> > 
> > #### `login( throw=True )`
> > 
> > Attempt to post the credentials precised in the `__init__()` method.
> > 
> > | Argument | Type  | Description                                                                                             |
> > | -------- |------ | ------------------------------------------------------------------------------------------------------- |
> > | `throw`  | `str` | If `True`, if an error occurs during the process or if the authentification fails, will raise an error. |
> > 
> > Returns whether the authentification has failed or not.

# Video object

# VideoIterator object

# Account object

# User object

# Like object

# Tag object

# Quality object