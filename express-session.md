Express-session is a middleware to express thta tracks the user.

### `SESSION_SERCET`

`SESSION_SECRET` is a variable that must be defined.  It's used to encrypt session date that express-session uses.  Therefore the `SESSION_SECRET` should be a long string containing random characters.  I recommend using a password generator to make it.

You write the session secret in the `.env` file or right in the code(not recommended).  