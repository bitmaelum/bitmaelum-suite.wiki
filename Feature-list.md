### Main features:
- fully e2e encrypted mail system

  All emails and meta-data are encrypted on the sending client, and can only be decrypted at the recipient's client. This means that nobody, not even the mail service you use, can read any of your emails or meta-data. The only exposed data is the sender and recipient HASH (not even their actual addresses).

- ownership of your address

  Regular addresses are yours and yours alone. Even though technically we can still remove addresses, our aim is to have a self-controlled system that does not rely on a single central point. Legally however, it might be possible that others can claim your address (for instance, when registering a famous brand for instance). However, it will NEVER be possible for new owners to read old emails.

- organizational addresses

  If you are an organization or company, you can setup an organizational account. This allows users to sign up with your organizational address. Unlike regular addresses, organizational addresses are owned by the organization, although it's never possible to read any mail from the addresses itself.

- send to multiple recipients
 
  Just like regular email, you can send mail to one or more recipients.

- send mail in multiple formats (mobile, HTML, text etc)

  BitMaelum allows you to send mails in different formats, dedicated to specific targets like mobile phones, tables, desktops or even simple text readers. BitMaelum only needs to download the correct formats from the mail-server.

### Additional features:
- Allows for easy backup of keys through mnemonic phrases
 
  Your private key keeps all messages secure so you don't want to lose it. Instead of backing it up, you can easily write down a set of words that allows you to simply recreate the key(s) in case of emergency.

- send mail on behalf of others (for instance: automated tooling etc)

  BitMaelum can easily be automated to send mails directly from tooling. This can only be done with the authorization of the sender and only for that particular tool/private key. `bm-send` is a simple tool that allows you to send mail via a single one-liner.

### Planned features
  * Newsletters / mailing lists
    
    Easily create newsletters where people can subscribe to. Note that subscribers are ALWAYS in charge of subscription. You can create private mailing-lists where users are invited to, and you can remove users from a mailing list. But you cannot add them directly yourself. A user must ACTIVELY add themselves to a list. Once removed, it's not possible to send email to that user from the mailing-list.

  * Calendars

    Send special message blocks that define calendar events. These can be automatically added to a calendar system.

  * One-Time-Password

    Create one-time-passwords based on your address. Each one-time-password is valid for a specific site and for a specific amount of time. This way, you can easily log into a site without registering, while still proving that you are you.
