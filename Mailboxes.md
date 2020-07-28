Currently, mailboxes are plaintext.

We can change this:
  - box-info will be encrypted (description etc)
  - root boxes will get a number. 3 boxes are always present:
     - box 1: inbox
     - box 2: send
     - box 3: trash
  - sub boxes will be prefixed by box-number and additional number. So  inbox -> todo  will become  1.3

---

Download box info:

       <server>/account/<hash>/boxes
       
returns a list of all boxes available on the server:

        [ 
          {
           "box": "1.2"
           "data": "<encrypted data>"
          {
           "box": "1.2.3"
           "data": "<encrypted data>"
          },
        ]

check messages in box:
  
        <server>/account/<hash>/box/1.2.3/new?since=<timestamp>

returns a list of email IDs that are new since the last timestamp. There is a maximum number of message that are send (say: 100). When there are more another check must be done with the timestamp of the last message.
   

     {
       "meta" : {
          "found": 152,         # how many maches the query
          "returned": 100,      # how many are actually returned. If not the same as "found", more queries must be made.
          "since": 125151515,
       }, 
       "messages: [
         {
           "message id": "asdfasfsafasfasfaf",
           "header": <header>,
           "catalog": <catalog>,
         },
         .....
       ]
     }

