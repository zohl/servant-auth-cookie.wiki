**servant-auth-cookie** adds support for authentication via cookies into
[servant](https://github.com/haskell-servant/servant) framework. It
was inspired by Michael Snoyman's library
[client-session](https://hackage.haskell.org/package/clientsession)
and based on ideas of the paper
["A Secure Cookie Protocol"](http://www.cse.msu.edu/~alexliu/publications/Cookie/cookie.pdf)
by Alex Liu et al. Session data is stored in cookies in encrypted
form, so the client is unable to read nor forge it.


## Demo
Library comes with an example that uses the most of the API. It might
help you to understand how to use the library.

To run the example enable flag `build-examples` and run executable `example`:


```bash
cabal configure -f build-example -f servant91
cabal run example

```

(Note: it's recommended to use `>= 0.9.1.*` versions of `servant` for more features will be enabled.)

This will launch local server at `8080` port. It's a simple
three/four-paged web site that will show the private page only if a
correct cookie is presented. For valid accounts see `usersDB` list in
`example/AuthAPI.hs`.


## Getting started
### Session data
To store and manipulate data in our cookies we need to define a
datatype. We will use it to identify users and verify their authenticity:

```haskell
data Account = Account
  { accUid       :: Int
  , _accUsername :: String
  , _accPassword :: String
  } deriving (Show, Eq, Generic)

instance Serialize Account

```

Instance of `Data.Serialize.Serialize` is required as we will
transform it into binary form and vice versa.

Now we are going to say, that we will use it as a payload in our cookies:

```haskell
type instance AuthCookieData = Account
```

### Endpoints
Every endpoint that reads or modifies cookies should be wrapped in
`Cookied` type. Every endpoint that is protected by
the authentication should be prepended by `AuthProtect "cookie-auth"`
type. A protected endpoint indirectly reads and modifies cookies, so such
endpoint should **always** be wrapped in `Cookied`.

For example:

```haskell
ExampleAPI = ...
  :<|> "login" :> ReqBody '[FormUrlEncoded] LoginForm :> Post '[HTML] (Cookied Markup)
  :<|> "logout" :> Get '[HTML] (Cookied Markup)
  :<|> "private" :> AuthProtect "cookie-auth" :> Get '[HTML] (Cookied Markup)
```

#### Case for `servant < 0.9`
Every endpoint that modifies cookies should be specified with `Set-Cookie` header.
Read-only endpoints do not require any changes.
Protected endpoints do not modify cookies, so again, no changes.

```haskell
ExampleAPI = ...
  :<|> "login"
       :> ReqBody '[FormUrlEncoded] LoginForm
       :> Post '[HTML] (Headers '[Header "Set-Cookie" EncryptedSession] Markup)
  :<|> "logout"
       :> Get '[HTML] (Headers '[Header "Set-Cookie" EncryptedSession] Markup)
  :<|> "private" :> AuthProtect "cookie-auth" :> Get '[HTML] Markup

```

### Handlers
To set cookies and to read them we use functions `addSession` and
`cookied` respectively.

Both functions have the same first three arguments (they will be
explained later) and it's convenient to define shorter versions in
`where` clause, i.e.:

```haskell
addSession' = addSession settings rs sks
cookied' = cookied settings rs sks
```

`addSession'` takes two arguments -- value of type `AuthCookieData`
(that will go into cookies) and what will be returned to a client.

`cookied'` is a wrapper, that takes handler with extra argument of
type `AuthCookieData` and returns a handler. Behind the scenes it
might change cookies metadata.

They can be used like this:

```haskell
serveLogin loginData = if check loginData
  then addSession' (Account 1 "admin" "password") welcomePage
  else throwError err401

serveProfile = cookied' serveProfile'
serveProfile' (Account i u _) = return $ profilePage i u
```

#### Case for `servant < 0.9`
For earlier versions of `servant` there is no `cookied`
function. Instead `addSession` can be used (if changing the cookies is
required) or the following construction (if the handler doesn't change
the cookies):
```haskell
  serveProfile = return . serveProfile . wmData
```

### Putting all together
We still need to provide some additional parameters before we will be able to define the application.
To avoid bloating this section, let's use the simplest values:

```haskell
let settings = (def :: AuthCookieSettings) {acsCookieFlags = ["HttpOnly"]}
let sks = mkPersistentServerKey "0123456789abcdef"
rs <- mkRandomSource drgNew 1000

let app = serveWithContext
  (Proxy :: Proxy ExampleAPI)
  ((defaultAuthHandler settings sks) :. EmptyContext)
  (server settings rs sks)

```
## Advanced configuration
### Authentication handler
Default authentication handler will throw `403` error when something
goes wrong. Writing custom handler is simple: you need to read cookies
by applying `getSession` to the request and handle exceptions of type
`AuthCookieException`.

Note that handler should return `WithMetadata AuthCookieData` instead
of plain `AuthCookieData`. It's a wrapper that is used to determine
whether to update cookies.

### Random source
Encrypting cookies on one hand requires secure pseudo random number
generator. On the other hand securely generating every byte would be a
performance hit. To balance between these cases there is `RandomSource`
record with `mkRandomSource` function.

`RandomSource` consists of
* determenisic random generator (DRG) factory function
* threshold
* current DRG

Every time we ask for random bytes from `RandomSource`, it takes them
from it's current DRG. Once it takes more bytes than specified in the
threshold, it replaces DRG with new (securely generated) one.
Thus we combine secure random source with deterministic generator,
getting better performance trading off a little bit of security.

`mkRandomSource` arguments are DRG factory function and the
threshold. The factory function should return instance of
'Crypto.Random.DRG'. `cryptonite` package provides `newDrg` function
that is suitable here.

## Server keys management
To encrypt and sign cookies there is a piece of random bytes called
a server key. It is supposed to be known only to a server, otherwise a
client will be able to forge it's cookies. Changing a server key means
invalidating all existing cookies, so it is suitable for emergency
cases like compromising the key. Nevertheless it can be done in a
gracious way without affecting clients.

### `PersistentServerKey`
The simplest case is when we do not want to change the key at all:

```haskell
  let sks = mkPersistentServerKey "your key value here"
```
That's it, nothing else is required!

### `RenewableKeySet`
A key set of this type can mutate the server key and also keeps
previous server keys. This allows us to accept cookies encrypted with
an old key and reencrypt them with the current one. It's performed
transparently both for a user and for a developer.

The mechanism is supposed to work with different "backends", such as
storing keys in a folder or a database, therefore implementation of
this part is up to a developer. The function `mkRenewableKeySet` takes
few hooks and two arguments of user-defined types -- initial state and
parameters for the hooks. See haddock documentation for detailed
description of them.

In the demo there is an implementation of a key set based on a folder
with files containing keys.

### `ServerKeySet` class
Both `PersistentServerKey` and `RenewableKeySet` are instances of
`ServerKeySet`. If neither of them provides desired functionality, you
can directly create instance of `ServerKeySet`. It has only two
methods to implement (`getKeys` and `removeKey`), hence doesn't put
any strict restrictions on the implementation.

## Security considerations
**Note: the author is not a security expert, this section might not cover all the security concerns.**

### Session hijacking
For description see
[wikipedia article](https://en.wikipedia.org/wiki/Session_hijacking).

The suggested solution in the paper is to involve SSL session key into
encryption algorithm. However, it is not desirable for at least two
reasons:
* A `warp` application might be running behind a web-server,
  which solely deals with SSL. In this case we will be unable to get
  the session key.
* The default behaviour for SSL connections in major browsers is to
  time out after
  [few minutes of inactivity](https://en.wikipedia.org/wiki/HTTP_persistent_connection#Use_in_web_browsers).
  As the result we won't be able to use persistent cookies.

Nevertheless, we can mitigate the risks by using the following cookie flags:
* `Secure` -- reject cookies that were transported over insecure connection.
* `HttpOnly` -- make cookies invisible to javascript running on a client page.

The case we cannot cover is when user cookies got stolen. There is no
reliable way to detect whether it's a real user or an impersonated
one.

### Session riding (CSRF)
For description see
[wikipedia article](https://en.wikipedia.org/wiki/Cross-site_request_forgery).

One of possible ways to defend from this attack would be like this:
* Add a token field in `AuthCookieData` record.
* Fill it with random data at the login.
* Update forms and urls in pages so they pass toked as parameter.
* Write custom authentication handler that rejects request if token in
  the request and token in the cookie differ.

## Protocol specification

| Name         | Value                                          | Semantics                                                         | Implementation-specific notes                                                                                                  |
|--------------|------------------------------------------------|-------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| `session`    | `iv\|expiration\|payload\|mac`                 | Encrypted message with metadata                                   | The value goes into `acsSessionField`.                                                                                         |
| `iv`         | Fixed-length sequence of random bytes.         | Initialization vector used to encrypt the message.                | The bytes are taken from `RandomSource`. The amount is determined by `blockSize` method of `BlockCipher`.                      |
| `expiration` | Fixed-length sequence of bytes.                | Since when the cookies become expired.                            | The time is calculated as result of `getCurrentTime` plus `acsMaxAge` and formatted using `acsExpirationFormat`.               |
| `payload`    | `encrypt iv key (msg\|padding)`                | Encrypted message (possibly with paddings).                       |                                                                                                                                |
| `msg`        | Sequence of bytes.                             | Original message.                                                 | Serialized `AuthCookieData` value.                                                                                             |
| `padding`    | Sequence of random bytes.                      | Suffix to the message to make it fit the cipher's requirements.   | The bytes are takes from `RandomSource`.                                                                                       |
| `encrypt`    | A function.                                    | Encryption algorithm.                                             | Specidied by `acsEncryptAlgorithm`.                                                                                            |
| `mac`        | `hash sk (iv\|expiration\|payload)`            | Message authentication code.                                      |                                                                                                                                |
| `hash`       | A function.                                    | Hashing algorithm.                                                | Specified by acsHashAlgorithm.                                                                                                 |
| `sk`         | Fixed-length sequence of random bytes.         | A key, that is used for additional security and integrity checks. | Got from `ServerKeySet` instance.                                                                                              |
| `key`        | `hash sk (iv\|expiration)`                     | A key, that is used to encrypt the message.                       | The value is compared against `cipherKeySize` method of `Cipher`. Too long values are truncated, too short throw an exception. |
|              | `_______________________________`              |                                                                   |                                                                                                                                |
