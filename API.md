# API calls 
There seems like API calls that we have. All non-public endpoints are called with authentication (see below).

        GET     /info
            PUBLIC: information about the server.

        POST    /account/<hash>
            creates a new account (if registration is open)

        GET     /account/<hash>
            PUBLIC: Finger account. Get information about the given account or organization.
    
        GET     /account/<hash>/keys
            PUBLIC: retrieves the public keys for this account 

        GET     /account/<hash>/boxes
            retrieves a list of all mailboxes available
    
        GET     /account/<hash>/box/<box>
            retrieves a (paginated) list of mail uuids and flags for this box

        GET     /account/<hash>/box/<box>?flags=unseen
            retrieves a (paginated) list of mail uuids and flags for this box, where the flag "unseen" has been set.

        POST    /account/<hash>/message/box/<box>/<uuid>/flag/<flag>
            Set flag for this specific message

        DELETE  /account/<hash>/message/box/<box>/<uuid>/flag/<flag>
            Unset flag for this specific message
    
        GET     /account/<hash>/message/box/<box>/<uuid>/header
            retrieve the header of a specific message

        GET     /account/<hash>/message/box/<box>/<uuid>/catalog    
            retrieve the catalog of a specific message
    
        GET     /account/<hash>/message/box/<box>/<uuid>/block/<id>
            retrieve the given block of a specific message
    
        GET     /account/<hash>/message/box/<box>/<uuid>/attachment/<id>
            retrieve the given attachment of a specific message

## Authentication
Authentication works via JWT tokens added to the `Authorization` header on each request.

      Authorization: Bearer <jwttoken>

The JWT token is generated as follows:
  
      {
         "Sub": <address hash>
         "Exp": <expiry time, max 1 hour>
      }

And should be signed with RSA256 with your PRIVATE account key. This key must match the public key on the server for the given account.


## Maybe we should add:

        mailinglists
           /account/<id>/mailinglists
           /account/<id>/mailinglist/<mailinglistid>/subscribe
           /account/<id>/mailinglist/<mailinglistid>/unsubscribe