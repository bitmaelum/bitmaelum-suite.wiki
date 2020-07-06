How to start an organisation:

> Organisations are not available yet.

1. Make sure you have a working mail server

2. Create an organisation by allowing the organisation on the mailserver and creating it:

        mail-server-config allow-organisation @example!
        account create-org @example! <token> --server bitmaeulum.example.org

3. Assign certificate proof to your organisation:

        account sign-org domain-key @example! --domain example.org --server bitmaeulum.example.org 

   This will return a DNS record that must be added to the DNS of example.org as a TXT record.


4. Invite an account to the organisation and create the account:

        mail-server-config allow-registration john@example!
        account create john@example! <token> --server bitmaeulum.example.org
