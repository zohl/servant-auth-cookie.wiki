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

## Resources
* [Getting started](Getting-started)
* [Advanced configuration](Advanced-configuration)
* [Server keys management](Server-keys-management)
* [Security considerations](Security-considerations)
* [Protocol specification](Protocol-specification)
* [Hackage documentation](https://hackage.haskell.org/package/servant-auth-cookie-0.5.0.2/docs/Servant-Server-Experimental-Auth-Cookie.html)

## References
* ["A Secure Cookie Protocol"](http://www.cse.msu.edu/~alexliu/publications/Cookie/cookie.pdf)
  paper by Alex Liu et al.
* [client-session](https://hackage.haskell.org/package/clientsession),
  framework-agnostic haskell library with similar concepts, by Michael
  Snoyman.
* [Session::Storage::Secure](http://search.cpan.org/~dagolden/Session-Storage-Secure-0.010/lib/Session/Storage/Secure.pm),
  perl library with the same concepts, by David Golden.
