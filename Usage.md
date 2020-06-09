# Tutorial on how to use this system
(still much in progress, so not everything works already)

## On a server with a public IP

Start the mail server and allow to register your account

1. Check your server configuration and make sure everything is ok

2. Obtain a server certificate and key for your given hostname (see [LetsEncrypt](LetsEncrypt) certificates)

3. Run the mail server:
  
         ./mail-server --config server-config.yml

   This will start the server on IP:2424. Make sure you can connect from the outside world to it

          curl <IP>:2424/info

   This should return global information about your mail server

4. Make sure your mail-server accepts the registration of your email account

         ./mail-server-config allow-registration <address\!>

    or

         ./mail-server-config allow-registration <address@organisation\!>

   This will result in a token which you need to use when registering your account locally.

## On your local computer

Set up your email account and connect it to your mail server

1. Check your client configuration and make sure everything is ok

2. Create a new mail account:

          ./mail-client account create <address\!> <mailserver-IP>

   This will ask all kinds of questions in order to make things work.

3. Send out a test email to the global bouncer to see if things work:

        ./mail-client send --from "<address\!>" --to "bounce\!" \
          --subject "New account created" \
          --content "text,Hello mailv2 world"

   This will actually return the message back to your address.

4. Read your email:

        ./mail-client receive 