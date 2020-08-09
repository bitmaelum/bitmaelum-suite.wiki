The store is a encrypted data store where we can store JSON data.

We can store application-specific settings (for instance, for local clients).

Contact information could also be stored in the store.


A store will keep data under UUIDs:
 
      GET /store/<uuid> 
      POST /store/<uuid>
 
It's possible to store data up to 2 levels

     GET /store/<uuid>/<uuid>
     POST /store/<uuid>/<uuid>

     GET /store/<uuid>/<uuid>/<uuid>
     POST /store/<uuid>/<uuid>/<uuid>

The store should have a maximum size (per server?)