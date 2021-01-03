This is a quickstart for BitMaelum. Depending on your situation, there can be two different ways of starting:

  * A) setup your own BitMaelum mail server
  * B) get invited onto another BitMaelum mail server

For option A, please take a look at [mailserver quickstart](Quickstart---mailserver).


## How to start with an invitation

### Download the bm-client software
You need to download the bm-suite packages, which should contain at least the `bm-client` and `bm-config` apps. Alternatively, you can compile the suite yourself as well.

### Get an invitation
Get an invitation from a mail-server if you don't want to set up your own mail server. A list of (free) mail servers:

   - https://signup.bitmaelum.org

On most of these servers, you need to enter your wanted bitmaelum address, and you will receive a (long) invitation token.

### Setup your client
You need to set up your account. This is basically generating a configuration file:

     bm-config init-config --client

This will generate a `client-config.yml` file. You can manually edit this file but often it's not needed.

### Create your account
Next, you will need to create your account. For this, we need the invitation token.

       bm-client account create \
                 --name "Your name" \
                 --address '<your bitmaelum address!' \
                 --token <your token>

Make sure you use the correct information. The address MUST be the same as the address you used for getting the invitation token. BitMaelum will now generate your account locally, create the account on the BitMaelum server, and announce you to the world. From this point on, you can send and receive mail on your new account.

### Send and receive your first email
In order to check if everything is ok, you can send an email to `hello!`. This is an automated system that will send back an automated message.

      bm-client message compose --from 'yourname!' --to 'hello!' --subject "My first bitmaelum mail"

Now you can read back messages:

      bm-client message read --account 'yourname!'



# Warning
> <img width="40" alt="alert" align=left src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/4e/OOjs_UI_icon_alert_destructive.svg/1024px-OOjs_UI_icon_alert_destructive.svg.png"> BitMaelum is still every experimental. Lots of things have and will change in the near future. This includes the handling of accounts and emails, making decryption of earlier send emails impossible. Until we reach a stable system, we cannot guarantee this will not happen. The most important thing is to make sure you keep your account name and key-pair safe. With this, you will always be able to regenerate your accounts if needed.