Organizations are the last part of an address and they have their own rules on how and when to accept new mail accounts.

For instance, an organization might prohibit creating new accounts on servers beyond their control. This for instance allows an organization to only host their email on their own servers.** Organization address can only be created with the permission of the organization private key holder.**


# Creating a new organization

@TODO: see proposal #4


# Verifications

Q: How can we be sure an address is really part of the organization:
A: an organisation address can only be added to the keyserver when it's signed with the organization private key. For this, we use the organisation token.

Q: How do we remove a user?
A: The user can remove itself (since it has its private key), or the organisation can do this: we can check if a given signature is signed with the organiation private key.


# Problems / Challenges:
