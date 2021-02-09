BitMaelum tends to fix a few problems with current email systems. Many of the problems originate from the fact that mail should be backward compatible and thus the proposed solutions are often bandages instead of real solutions.

## How does it differ from regular email ##

- All mail is transported encrypted and stored encrypted at rest on each mail server (or proxy) it passes through. Only the recipient can decrypt the message.
- BitMaelum messages cannot be spoofed or tampered with.
- BitMaelum cannot be used to send spam to a large number of addresses, yet it's possible to set up large mailing lists.
- Users are in control of their own bitmaelum address. It cannot be taken away by others (unlike regular email address like Gmail or Hotmail). BitMaelum's organizational addresses do have more restrictions.
- You can move to another mail server without losing your address. It will always stay with you, no matter which email server you use.

## How does it differ from matrix.org

This chapter needs to be filled in

## How does it differ from protonmail

[Protonmail](https://protonmail.com/) is an end-to-end encrypted mail service like BitMaelum. Mails stored on their servers are not visible for third parties (including protonmail itself). Protonmail uses its own servers to store mail. They are not directly compatible with regular email, but supply a (paid) IMAP/SMTP bridge.

## How does it differ from hey.com

[hey.com](hey.com) allows you to easily manage and filter messages on your hey.com address. It still uses the same underlying email infrastructure since it is just that. Emails are not [sent or stored with e2e encryption](https://hey.com/faqs/#how-s-hey-s-security). Hey.com owns your email address, and owns the private keys that are used to encrypt the mail on their servers.

## How does it differ from signal 

Signal is an end-to-end messaging service that allows you to safely communicate with others. It is not compatible with regular email.
