---
title: Billing systems
description: "What each server needs so that a billing system such as WHMCS can create, suspend and delete accounts over the server API: an admin user for it, a key with all:readwrite, the operations it calls, and the Elpan module for WHMCS with its hosting plans, AI Site Builder's settings and top-ups, its Reseller products, which make providers, a key of the default provider for your Account products, and a provider's own WHMCS."
sidebar:
  order: 6
---

A billing system creates an account when an order is paid, suspends it when
an invoice is overdue, and deletes it when the service is cancelled. It does
that over the [Server API](docset:admin/integrations/server-api) with a server API key
([API Keys](docset:admin/integrations/api-keys)), and it hands the new account holder the setup
link the server answers with. Nothing is installed on the server for it.
For WHMCS there is a module, described [below](#whmcs); another billing
system calls the operations in [What it calls](#what-it-calls) itself.

Each server has an API, admin users and keys of its own. Do the setup below on
every server you sell from, and add each to the billing system as a server of
its own.

## What the billing system needs

On each server, an admin user of its own, and a key that acts as it:

```bash
elpanctl server admin-user create <admin>
elpanctl server api-key create <admin> whmcs --scope=all:readwrite
```

The installer's closing message names these two commands as the way to link
to WHMCS. A billing system that only sells accounts can use a narrower key
instead, one of the [default provider](#a-key-of-the-default-provider). `--scope=all:readwrite` is needed because the default scope is
read-only and creating an account is a write ([API Keys](docset:admin/integrations/api-keys)).
Give the system:

- the server's admin host, by default `https://admin.<server hostname>/`,
  which is where `/api/v1` is (the bare hostname serves it too, see [Server
  API](docset:admin/integrations/server-api));
- the token, `espat_…`, which the command prints once.

:::tip[An admin user per system]
A key acts as its admin user, and what the key does is recorded against the
key (a deletion's `requestedBy` is `api:<key id>`). An admin user that
exists only for the billing system keeps its actions apart from yours, and
deleting that user revokes its keys in one step. `server admin-user create`
makes it passwordless; the API checks the key, not whether anyone finished
that user's setup link, so its keys work as they are.
:::

## What it calls

| Step in the billing system | Server API operation |
| --- | --- |
| Order paid: create the account | `POST /api/v1/accounts` with the `username`, the limits of the product (`storageLimit`, `memoryLimit`, `cpuQuota`, the mailing list and webhook limits, …) or its [hosting plan](docset:admin/accounts/hosting-plans) (`plan`), and the ordered `domain`, which gets the domain's services: identity, mail, website and the `www` alias. The name is checked before the account is made. The response carries the account's single-use setup link and PIN. |
| Add another domain | `POST /api/v1/accounts/{username}/domains` with the `domain`, with the same services. |
| Change of product | `PATCH /api/v1/accounts/{username}` with the limits that change, or the new `plan`. |
| Invoice overdue | `POST /api/v1/accounts/{username}/suspension`. Sign-in, mail, FTP, websites and databases stop; nothing is deleted. |
| Invoice paid | `DELETE /api/v1/accounts/{username}/suspension`. |
| Service cancelled | `DELETE /api/v1/accounts/{username}`: once to terminate, which starts the grace period, and again to purge once it has elapsed, or with `immediate=true`. |
| Cancellation withdrawn | `DELETE /api/v1/accounts/{username}/termination`. The account comes back suspended. |
| The holder lost their password | `POST /api/v1/accounts/{username}/setup-links` for a new setup link. |
| Sign in as the holder | `POST /api/v1/accounts/{username}/impersonations` for a one-shot URL. |
| AI Site Builder top-up paid | `POST /api/v1/accounts/{username}/site-builder/grants` with the `tokens`, `"source": "top_up"` and, for credits that expire, `expiresAt`. |

[Suspend, terminate and delete an account](docset:admin/accounts/suspend-terminate-delete)
explains the states, the grace period and what a purge removes;
[Limits](docset:admin/accounts/limits) explains each limit and its default.

### The setup link

A new account has no password. The `POST /api/v1/accounts` response carries
a `setupLink` with a `url` the holder opens, a `claimUrl` with a `pin` for a
hand-off over the phone, and an `expiresAt`. It is shown in this response
only. The billing system's welcome message is where it belongs; if it is
lost, `POST /api/v1/accounts/{username}/setup-links` issues a new one and
invalidates the old.

:::danger[Usernames are never reused]
A username that belonged to a deleted account is refused with `409`. A
billing system that derives the username from the order must not expect to
recreate an account under the same name after a purge.
:::

### What it gets back

The server's [Webhooks](docset:admin/integrations/webhooks) tell the billing system what happened
without polling. The `account.*` family is the one to subscribe:
`account.created`, `account.suspended`, `account.unsuspended`,
`account.terminated`, `account.restored` and `account.removed`, and
`account.purge.succeeded` or `account.purge.failed` when a deletion ends.
`quota.threshold_crossed` says that an account reached 80 %, 95 % or 100 %
of its storage or its [bandwidth
limit](docset:admin/operations/bandwidth#limit-an-accounts-bandwidth), and
`bandwidth.limit_lifted` that it has bandwidth again.

```bash
elpanctl webhook endpoint create "WHMCS" https://billing.kerinci-data.test/elpan-hook --event="account.*" --event="quota.*"
```

## WHMCS

The Elpan module for WHMCS is
[elpan-whmcs](https://github.com/elpan-panel/elpan-whmcs); its README has
the setup in full. It is a provisioning module: unpack it in WHMCS's root,
add the server in WHMCS with its hostname and the key in the **Access
Hash**, and give a product the module **Elpan**. **Test Connection** checks
the key.

- **The product's module settings are the account's limits**: storage,
  processes, memory, CPU, I/O weight, persistent services, the AI budget,
  the domain, mailing list and webhook endpoint limits, the shared IP
  address group, and AI Site Builder's allowance and starting credits
  ([below](#ai-site-builder)). A blank one leaves the server's default. A
  custom field `override_<setting>` on the product sets one for a single
  service. The number of app servers and their idle time have no module
  setting: sell or set them with a configurable option or custom field, as
  the README says. Storage and memory are
  [sizes](docset:admin/accounts/limits#sizes): `10Gi` is 10 GiB, `10G` is 10 GB.
- **Create** makes the account with the order's domain and gives it the
  password WHMCS made for the service, which the product's welcome email
  carries, as with any other panel. A product can hand off the setup link
  and PIN instead, sent by a product email template of yours that the
  module fills in.
- **Suspend**, **Unsuspend**, **Change Package** and **Change Password**
  do what they say. **Terminate** terminates the account: the purge
  follows the server's grace period and its automatic purges. **Restore
  terminated account** takes one back before then, and **Send setup link**
  issues a new link, both as buttons on the service.
- **Log in to Elpan** signs a WHMCS administrator in to the account panel
  as the account, which the account's records show as an impersonation
  ([Act in an account](docset:admin/accounts/acting-in-an-account)). A customer
  who uses it gets the account panel's sign-in page.
- WHMCS's daily usage update records each account's bandwidth of the
  calendar month (UTC; incoming and outgoing together unless
  [you set one of them](docset:admin/operations/bandwidth#what-bandwidth-is)), and
  its storage use and limit, and its bandwidth limit when that is one of a
  month ([`anchored:100G/P1M`](./rate-limit-notation.md)),
  and its **Server Sync** lists the server's accounts to import.

### Plans

The module setting **Plan** names one of your
[hosting plans](docset:admin/accounts/hosting-plans). A product with one puts
its accounts on that plan: **Create** and **Change Package** send the
plan's name and none of the product's limits, and when you change the
plan on the server, its accounts change with it, so the limits are
changed on the server, not in WHMCS. When several servers sell the product,
each needs a plan of that name. A configurable option `plan` lets the
customer choose the plan. A product without a plan sends its limits as
before.

The number of git servers, Matrix servers and mailboxes can only be sold
through a plan: the module has no settings for them.

### The language of an account

A configurable option `locale`, or the custom field `override_locale`, gives
a new account its language, as a code such as `id_ID`. Without it, the
account starts in its provider's language ([White
label](docset:admin/providers/white-label#brand)).

### AI Site Builder

Three module settings sell [AI Site Builder](docset:admin/ai-features/site-builder/):

| Module setting | What |
| --- | --- |
| **AI Site Builder allowance** | The account's [allowance](docset:admin/ai-features/site-builder/allowance-and-credits#the-allowance), in the [rate limit notation](./rate-limit-notation.md), such as `anchored:4M/P1M` (4 MTOK each calendar month), `fixed:4M/P30D` (4 MTOK in 30 days from the first use), `4M/P30D` (4 MTOK in any 30 days) or `200k/PT1H/4M` (4 MTOK saved up, 200 kTOK more each hour); `none` for none. |
| **AI Site Builder starting credits (tokens)** | Credits the account is given once, such as `3M`; `0` for none. |
| **AI Site Builder top-up validity** | Days a top-up's credits stay valid, 90 by default; blank for credits that never expire. |

An amount in these settings, and every amount in the allowance and the
AI budget (a window's amount, a token bucket's refill and burst), is in
tokens, written as the panel shows it or shorter: `3000000`, `3,000,000`,
`3M` and `3 MTOK` are the same, `500k` and `500 kTOK` are 500,000, and
`1.5M` is 1,500,000. The module sends the whole number in every part
(`fixed:1.5M/PT5H` goes as `fixed:1500000/PT5H`, `200k/PT1H/4M` as
`200000/PT1H/4000000`) and refuses an amount that is not a whole number
of tokens, such as `1.5`, before it sends anything.

The first two are sent at **Create** and **Change Package**, like the
other limits, and can be overridden per service
(`override_builderAllowance`, `override_builderStartingCreditTokens`) or
ordered as configurable options (`builderAllowance`,
`builderStartingCreditTokens`). On a product with a **Plan**, the plan's
own AI Site Builder settings apply. Starting credits are given once per
account, so a move to a product with more gives nothing more: sell more
as a top-up.

A *top-up* is a product addon with the billing cycle **One Time**, named
with "AI Site Builder" and an amount in tokens, such as `3 MTOK AI Site
Builder credits` or `AI Site Builder: 500 kTOK`, applicable to the Elpan
account products, with no module of its own. When the addon becomes
active (on payment, or set Active by an administrator), the module grants
credits of that many tokens as a `top_up` grant, once per addon line.

:::caution[A name that counts credits grants nothing]
Credits are the balance, not a unit: an addon named
`300 AI Site Builder credits` is granted nothing, and WHMCS's activity
log says to rename it. Rename it with an amount in tokens, then press the
service's **Grant AI Site Builder top-ups**.
:::

If a grant fails (the account does not exist yet, the server cannot be
reached), WHMCS's activity log says so and the service's
**Grant AI Site Builder top-ups** button grants it once the cause is fixed.
A recurring addon is granted once, not at each renewal, and cancelling
or refunding one does not take the credits back. The grants are on the
account's **AI Site Builder** tab, as **Bought**.

The module's README has the addon's fields and the offers it was made
for; [Size an offer](docset:admin/ai-features/site-builder/size-an-offer) has the
arithmetic.

### Reseller products

A product whose module setting **Product type** is **Reseller** sells a
[hosting provider](docset:admin/providers/): it creates one on your
server with your key, as an Account product creates an account.

- **Its settings** are the provider's [allowance](docset:admin/providers/allowance).
  The account limits (storage, memory, processes and the others) are read
  as its per-account ceilings, the IP address group as its one allowed
  and default group, the AI budget as whether its accounts get AI and
  up to how much, and the two AI Site Builder settings as its AI Site Builder
  ceilings (an AI budget of `none` also means no AI Site Builder).
  **Reseller: accounts**, **Reseller: storage**,
  **Reseller: domains**, **Reseller: mailboxes** and **Reseller:
  overselling** are its pools, and **Reseller: switched off** lists the
  permissions it does not get (`ownPlans`, `offeredPlans`,
  `signInAsAccounts`, `ownHostnames`, `apiKeys`); `operatorPlans`, its
  earlier name, is still read as `offeredPlans`. The defaults WHMCS fills
  in for a new product are an account's, which make tight ceilings: set
  them to what the provider may give.
- **Create** makes the provider and its first staff user, both named after
  the service's username (lowercased, other characters a hyphen), and
  hands the staff user the service's password or a setup link, as for an
  account. **Change Package** sends the allowance; **Change Password** and
  **Send setup link** act on the staff user.
- **Suspend** suspends the provider with WHMCS's reason, and **Unsuspend**
  lifts only that suspension
  ([Suspend, terminate and move](docset:admin/providers/suspend-terminate-move)).
- **Terminate** is refused while the provider owns accounts, and the module
  says so: you decide in the admin app, or with `elpanctl provider
  accounts move|terminate`, whether they move or are terminated, then run
  Terminate again. A billing event alone never takes a provider's
  customers down.
- **Log in to Elpan** signs a WHMCS administrator in to the provider panel
  as the staff user; the customer gets the provider panel's sign-in page.
- The daily usage update records the bandwidth of the provider's accounts
  together, and the storage they use
  against its storage and bandwidth pools. Its accounts, domains and mailboxes have no
  place in WHMCS: they are on the provider's page.

### A key of the default provider

Your own Account products can use a provider API key of the [default
provider](docset:admin/providers/default-provider#a-key-for-your-own-whmcs) instead
of a server key with `all:readwrite`. Such a key reaches your own customers'
accounts and nothing else. In WHMCS, the server's **Hostname** is then the
provider panel's (by default `provider.<server hostname>`) and its **Access
Hash** the key, `erpat_…`, made by a staff user of the default provider with
**Read and manage your accounts**; **Test Connection** names the provider.

The Account products work as with a server key, with what a provider's
WHMCS lacks ([below](#a-providers-own-whmcs)):

- **Suspend** places the provider's hold, not yours, which the default
  provider's staff can lift too;
- the default provider's allowance applies, when you give it one, with no
  way past it;
- a domain added to an existing service, AI Site Builder top-ups and
  [an account's own keys](#inside-the-account) need a server key, and so
  do Reseller products.

### A provider's own WHMCS

A provider sells its own customers' accounts from a WHMCS of its own with
the same module and **Account** products. Its server in WHMCS is the
provider panel, by default `provider.<server hostname>`, and its Access Hash
a provider API key, `erpat_…`, made on the provider panel with **Read and
manage your accounts**; the provider's **API keys** permission must be on.
Everything works as on your WHMCS, on the provider's accounts and within its
allowance, except what is yours: adding a domain to an existing account, AI
Site Builder top-ups, which are grants of yours, and Reseller products. The
provider's side is in [WHMCS](docset:provider/automation/whmcs) in the
provider docs.

## Inside the account

The server API stops at the account's border: it creates the account and
its first domain, but it does not create a mailbox or a database inside it.
A billing system that provisions more than that creates a key for the
account with `POST /api/v1/accounts/{username}/api-keys` and uses the
[account API](docset:account/integrations/api)
with it, as the account holder would.
