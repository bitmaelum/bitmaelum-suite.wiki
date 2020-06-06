# API calls 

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

        POST    /account/<hash>/message/<uuid>/flag/<flag>
            Set flag for this specific message

        DELETE  /account/<hash>/message/<uuid>/flag/<flag>
            Unset flag for this specific message
    
        GET     /account/<hash>/message/<uuid>/header
            retrieve the header of a specific message

        GET     /account/<hash>/message/<uuid>/catalog    
            retrieve the catalog of a specific message
    
        GET     /account/<hash>/message/<uuid>/block/<id>
            retrieve the given block of a specific message
    
        GET     /account/<hash>/message/<uuid>/attachment/<id>
            retrieve the given attachment of a specific message


# TODO:

   mailinglists
    /mailinglist/<mailinglistid>/enroll