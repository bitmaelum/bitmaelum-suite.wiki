Currently, mailboxes are plaintext.

We can change this:
  - box-info will be encrypted (description etc)
  - root boxes will get a number. 3 boxes are always present:
     - box 1: inbox
     - box 2: send
     - box 3: trash
  - sub boxes will be prefixed by box-number and additional number. So  inbox -> todo  will become  1.3