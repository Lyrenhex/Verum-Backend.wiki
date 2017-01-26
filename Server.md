_Verum's terminology is flexible, but this can be confusing. Nodes may be referred to as either 'Nodes' or 'Servers', used interchangeably._ The lack of differentiation is due to the inherent equality between the two program types, for Verum Nodes are simply decentralised terminology for a Server.

The Verum server is built to be lightweight, easy to manage, and easy to configure -- these three bases of which it does fairly well.

The codebase behind the Verum Node-base server system is entirely self-sufficient, and doesn't store unnecessary details (like 'sessions') which could **just as easily** (and _safer for the user_) be handled by the client. Therefore, each user is not treated any differently by Nodes, requiring authentication on every request for messages. There is no `auth` method.

Nodes do, however, do the following:

- Store public keys, which are mapped to their respective owners.
- Provide the public key of a particular user to a client when requested.
- Handle message sending, and **only** store messages until retrieved by the recipient.

Nodes should **never**, however, under the Verum ideology of un-identification, do the following:

- Store private keys (**at all**).
- Store details about a session, such as login details. This should be left for authentication on each sensitive command. It's noted that storing a login to a session could be used maliciously.
- Encrypt or decrypt any messages. This is trusted only to clients.
- Send messages directly to their recipient on receipt. When a Node receives a message, it should be stored until the recipient retrieves them. **The Node should not know which connection is the recipient, if any are.**

## Legal notices
We understand that the GNU Affero General Public License is permissively free -- that's why we picked it! However, you must remember that **_if you change the source code for your Node, in any way, from the original source provided by the FreeChat Project, then you MUST provide access to the modified source to ALL users of your Node, including users who don't personally use your Node usually._**

The process for compliance with this is described in [[Server: AGPL Source Broadcasts]].