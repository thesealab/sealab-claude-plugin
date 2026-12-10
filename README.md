# The Sealab for Claude

Use the Sealab connector to build cabinet layouts from drawings, review quotes, and update saved cabinet designs. Sign in to your own Sealab account when Claude prompts you. The connector uses the access granted to that account.

- **Build a layout from drawings** checks source dimensions, cabinet runs, openings, and attachments before creating a reviewed layout preview.
- **Edit a saved drawing** reads a specific saved revision, previews a bounded change, and verifies the saved result after approval.

## What the connector can change

The Sealab connector can create and edit saved drawings, projects and private settings. It can delete selected cabinet items from a saved cart, delete private saved settings, and delete eligible projects. Project deletion leaves the orders in order history. It can also replace authorized drawing backgrounds and update order options and project membership.

The connector can send order support messages and attachments. An order or project owner can grant, update or revoke a recipient’s access and control their price visibility. A new grant can send an email invitation to the recipient. These actions depend on your Sealab permissions and the action you authorize.

After you approve the reviewed design and price, the connector can submit a new unpaid physical cabinet order or a revision of an existing order. It returns a checkout link where you can pay on the Sealab website. The connector cannot charge a payment method or transfer money.

## Data and support

Tool calls send the relevant drawing details, selected files where file transfer is available, and saved design identifiers to Sealab. The plugin connects to `mcp.thesealab.com` and does not run local scripts or contain credentials. Native transfers require a supported Claude account and connector file access.

[The Sealab website](https://www.thesealab.com) · [Connector setup and support](https://www.thesealab.com/learning/guides/mcp) · [Contact Sealab](https://www.thesealab.com/customer-support/contact) · [Privacy policy](https://www.thesealab.com/the-sealab/legal/privacy)
