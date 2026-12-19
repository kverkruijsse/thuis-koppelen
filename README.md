# thuis-koppelen

A static relay page for linking a home screen to a Spotify account by scanning a QR code with a
phone. Spotify only redirects to https addresses (or 127.0.0.1), so after signing in the phone
lands here, and this page forwards `code` and `state` to the screen on the home network (its
address travels inside `state`, and only private addresses and `.local` names are accepted).

Nothing is stored or logged by the page. The authorization code is useless on its own: the
screen uses PKCE and keeps the verifier.
