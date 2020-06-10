How to start an organisation:

1. Make sure you have a working mail server

2. Create an organisation:

        mail-server-config allow-organisation @example!
        account create-org @example! <token> --server mailv2.example.org

3. Assign certificate proof to your organisation:

        account sign-org @example! server.crt server.key --server mailv2.example.org 

4. Invite a user to the organisation:

        mail-server-config allow-registration john@example!
        account create john@example! <token> --server mailv2.example.org