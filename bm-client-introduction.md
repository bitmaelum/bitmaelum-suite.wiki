bm-client is the current go-to client for managing your BitMaelum account and mails. It's a command-line interface (CLI) system. It allows you to easily create accounts, read email and do all kind of maintenance.

### Vault
The vault is an encrypted store where your accounts are stored. The vault is encrypted and protected by your password.

### Messages
Currently, bm-client does not store any messages locally (it should though). This means that currently all messages are downloaded from the server on each attempt to read them.

### Commands
There are a lot of commands that bm-client can run.


     account      Account management
     api          Manage API keys
     auth         Authorization management
     config       Config management
     help         Help about any command
     message      Message management
     organisation Organisation management
     otp          Generate a OTP to authenticate to a server
     vault        Vault management
     webhook      Webhook management

Most commands have sub-commands which can be found by entering the command:

     $ bm-client account
     Account management

     Usage:
       bm-client account [command]

     Available Commands:
       create      Creates a new account
       key         Account key management
       list        List accounts
       settings    Settings management

     Flags:
       -h, --help   help for account
 
     Global Flags:
       -c, --config string     configuration file
       -p, --password string   password to unlock your account vault
           --vault string      custom vault file

     Use "bm-client account [command] --help" for more information about a command.


There are a few options that are always available:

`--config` or `-c`, which points to a configuration file. If none is given, it will search for the configuration on different paths.
`--password` or `-p`, to give the password to unlock the vault. If none is given, the bm-client will ask for a password.
`--vault` to override your vault file as found in the config.


## Account
The account allows you to easily display and manage your accounts.
    
    create      Creates a new account
    key         Account key management
    list        List accounts
    settings    Settings management


### Account create
Account create will create a new account for you. In order to create a new account, you need to have an invitation token from a mail-server.

    $ bm-client account create --account example! --name "John doe" --token "....."

### Account list
Account list will display all accounts found in the vault, or displays info of a single account when run with the `--account` option.


### Account settings
THe settings subcommand allows you to manage settings that are stored with accounts. Note that settings are experimental and might be removed in the future. They serve no purpose at the moment.

### Account key
Account key management allows you to manage the private keys of your accounts. WHen generating an account, you will 