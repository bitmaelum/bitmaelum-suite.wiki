The store is a encrypted data store where we can store JSON data.

We can store application-specific settings (for instance, for local clients).

Contact information could also be stored in the store.


```
blob(hash<"contacts">) ==> collection
	blob(hash<jaytaph!>) ==> "address: jaytaph!,  full name:  Joshua Thijssen..... ", ts = 120
	blob(hash<"joshua!">) ==> "full name:  Joshua Thijssen..... ", ts = 119
	blob(hash<"acalatrava!">) = "full name:  Antonio Calatrava..... ", ts = 150
	blob(hash<"antoniocalatrava!">) = "full name: Antonio Calatrava..... ", ts = 200
        ts => 200


blob(hash<"foo">) ==> collection
    blob(hash<"bar">) ==> collection
      blob(hash<config>) ==> jsonblob of config, ts = 123
      ts = 123
    ts = 123

GET /store/hash(contacts)?since=130  (also works: limit/offset)
	blob(hash<"acalatrava!">) = "full name:  Antonio Calatrava..... ", ts = 150
	blob(hash<"antoniocalatrava!">) = "full name: Antonio Calatrava..... ", ts = 200

Get /store/hash(contacts)/hash(joshua!)
	blob(hash<"joshua!">) ==> "full name:  Joshua Thijssen..... ", ts = 119
```