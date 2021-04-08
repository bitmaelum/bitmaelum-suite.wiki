BitMaelum supports OneTimePassword / single sign-on systems. This means you can easily log into any site without registering first with simply your BitMaelum address, and a one time password generated from your mail client.

[[img/login.png]]



# Prerequisites
Before a website can offer BitMaelum OTP, it must generate a keypair and expose the public key. This key is used for exchanging secrets between the BitMaelum client generating the OTP and the website. The key itself is exposed through DNS, it a TXT record called `_bitmaelum`. This allows any client to easily fetch the public key from the website.

Secondly, the website must have a library for actually validating the OTP password. Currently there are none available.

# Logging in from a user perspective:

 - User enters their bitmaelum address in the login field.
 - The user will open their bitmaelum client, and generates a new OTP password. The dialog will ask for which mail address and for which website.
 - The client will return a 10 digit password that is only valid for the given mail-address/website combination AND only for 30 seconds.


# Technical

The mail client will fetch the public key of the website through DNS. The users private key and the website's public key will be used for a diffie-helman key exchange to generate a shared secret.

The current "timeblock" is calculated (basically the current time rounded to the low 30 seconds). This timeblock is fed in a hmac/sha256, together with the shared secret. This results in a 20byte sha256 digest.

From this 20byte hash, it will generate a 32-bit number:
  - it will take the first byte and mask with 0xF to fetch a number between 0 and 15
  - it will take this number as the offset in the 20byte hash to fetch the 4 bytes that will make up the 32bit number.
  - the MSB will be set to 0 (in order to deal with negative numbers)
  - The number will be modulo 10^length, where length is normally 8. Resulting in a number between 0 and 99999999.


# Things to figure out
 - Is an OTP "safe" enough?
 - Can we have multiple login forms (with multiple public keys) on a single site?
 - Doesn't the "_bitmaelum" key not collide with the regular DNS validation for organisations?