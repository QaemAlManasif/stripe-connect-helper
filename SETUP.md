# Set up Stripe Connect with the Stripe Connect Helper

> The latest version of this guide is at **[qaemdev.com/guides/stripe-connect-setup](https://qaemdev.com/guides/stripe-connect-setup)**.

Stripe Connect shows your Stripe sales on the XENEON EDGE: revenue today, this week and this month, new sales as they happen, MRR and subscriptions, your balance and next payout. It reads your account with a **restricted key** that you make in Stripe and set to **Read only**. You paste the key once, and that's the whole setup.

Widgets you imported before the helpers came out may still say **Qaem Hub** in their messages; they mean this helper.

> **Your key stays on your PC**
>
> The key is kept on your PC, encrypted for your Windows account. Stripe Connect talks to Stripe directly. Nothing goes to Qaem: no key, no sales figures, no customer details. The widget can only read. It refuses any key that could change something in your Stripe account.

## Before you start

> **What you need**
>
> - **A Stripe account** where you can make API keys (an owner, administrator or developer role).
> - **One of these:**
>   - **Spacedash Premium**, where Stripe Connect is a built-in widget, or
>   - **iCUE 5.45 or newer** with the Stripe Connect widget and the **Stripe Connect Helper**, QaemDev's free Windows helper that keeps the key. Step 1 installs it.

## Step 1: Install the Stripe Connect Helper (iCUE only)

Skip this step in Spacedash.

1. **If Qaem Hub is installed, uninstall it first:** Settings > Apps > Installed apps > Qaem Hub > Uninstall. Do the same for a "… Module" app from qaemdev.com. The installer refuses to run while either is installed.
2. Download the latest **Stripe Connect Helper** installer (`.msi`) from [Releases](https://github.com/QaemAlManasif/stripe-connect-helper/releases/latest).
3. Open the downloaded file. It installs for your Windows account only: no administrator rights and no restart.

> **Expect a SmartScreen warning**
>
> The installer isn't code-signed yet, so Windows may say **Windows protected your PC**. Choose **More info**, then **Run anyway**. Each release lists the file's SHA-256, so you can check you got the file published there.

The helper starts with Windows and runs in the background, with no window and no tray icon: open **Stripe Connect Helper** from the Start menu to see whether it's running, reset the widgets you allowed, or quit it.

If you used Stripe Connect in iCUE before, your keys and settings carry over: they live in `%LOCALAPPDATA%\QaemHub\data\stripe`, and the helper uses the same folder.

Then import the widget: get the `.icuewidget` file from the Elgato Marketplace (or [Account → Downloads](https://qaemdev.com/account/downloads) if you bought it on qaemdev.com), double-click it, and drag **Stripe Connect** onto your EDGE's layout in iCUE. If double-clicking does nothing, open iCUE, go to the **Widgets** panel, use the **+** button and choose the file.

## Make a read-only key

### Step 2: Open Stripe's key page

The quickest way is **Create key in Stripe**:

- **In Spacedash:** it's on **Settings → Integrations → Stripe**.
- **In the iCUE widget:** it's on the **Add key** screen.

It opens Stripe's **Create restricted key** page with the name and the Read permissions already chosen. If Stripe doesn't fill them in, open [dashboard.stripe.com/apikeys](https://dashboard.stripe.com/apikeys) and click **Create restricted key** yourself.

> **Try it in test mode first**
>
> Turn on Stripe's test mode (or use a sandbox) and make the key there. A test key starts with `rk_test_` and shows your test payments, with a **TEST** tag on the widget. When it looks right, make a live key the same way.

### Step 3: Set the permissions

Give the key a name you'll recognise, like `Spacedash Stripe Connect`. Then set these resources to **Read** and leave everything else at **None**:

| Resource | Why the widget needs it |
| --- | --- |
| Balance | Revenue per day, fees for net revenue, your balance |
| Charges | Sales, refunds and failed payments |
| Events | The live feed: new sales the moment it checks |
| Customers | New customers |
| Subscriptions | MRR and active subscriptions |
| Payouts | Your next payout |
| Disputes | Open disputes |
| PaymentIntents, Invoices, Products, Plans and Prices | Details on a sale |
| Account | Your account's name on the widget |

![An illustration of the restricted key settings: Balance, Charges, Customers, Disputes, Events, PaymentIntents, Payouts, Products, Plans and Prices, Subscriptions, Invoices and Account set to Read, everything else None](https://qaemdev.com/guides/stripe-connect-setup/permissions.png)

*An illustration of what to choose. Never choose Write.*

Only Balance and Charges are required. Without the others, the widget leaves out what it can't read and says which permission is missing.

> **Never paste your secret key**
>
> Your **secret key** (`sk_live_…`) can do anything in your account, including refunds and payouts. Stripe Connect refuses it. It also refuses any restricted key that has **Write** on anything, so a key it accepts can only read.

### Step 4: Create and copy the key

Click **Create key** and confirm with Stripe's two-step check. Stripe shows the key, starting `rk_live_` (or `rk_test_`), only once. Copy it now.

### Step 5: Paste it

- **Spacedash:** open **Settings → Integrations → Stripe**, paste the key and click **Connect**.
- **iCUE:** tap **Add key** on the widget, paste the key and tap **Connect**.

You'll see **Connected to** followed by your account's name. To show another Stripe account, add its key the same way. Each tile picks which account it shows.

### Step 6: Allow the widget (iCUE only)

The first time the widget connects, a small window from the Stripe Connect Helper asks whether **Stripe Connect** may use it, with a 4-digit code. The widget shows its code too.

1. Check that the two codes match.
2. Click **Allow**.

You do this once: copies of the same widget share the approval.

> **iCUE 5.51 and newer**
>
> If iCUE asks, allow the widget to reach `127.0.0.1` under **Settings → Widget Access** in iCUE. That's the Stripe Connect Helper on your own PC.

![Stripe Connect on a XENEON EDGE in four designs, showing a sample store's revenue today, a chart of daily revenue, recent sales and its balance](https://qaemdev.com/guides/stripe-connect-setup/widget-designs.png)

*Ledger, Feed, Figure and Strip, shown with sample data.*

## How often it checks

Stripe counts every read of your account. It allows at least 10,000 reads a month, and more as you take more payments. Stripe Connect reads slowly to stay well inside that, and it reads nothing while no widget is on screen:

- **New sales:** every 5 minutes by default. You can choose 2 to 30 minutes in **Settings → Integrations → Stripe**.
- **Totals and balance:** every 2 hours, and right after a sale comes in.
- **Subscriptions, customers and disputes:** every 6 hours.

It also keeps what it has read, so restarting doesn't read it all again. The settings show how many reads it has used this month.

## Sale alerts

In Spacedash, a new sale shows in the bell in the app's top bar. You can also turn on Windows notifications and a short chime under **Settings → Integrations → Stripe**. The tile's edge flashes for a few seconds on a new sale (**Flash on a new sale** in the widget's settings).

## Remove or revoke the key

- **Remove it from Stripe Connect:**
  - **Spacedash:** **Settings → Integrations → Stripe**, then the bin next to the account.
  - **iCUE:** the widget's settings, then remove the account.

  This deletes the key from your PC.
- **Switch the key off for good:** in Stripe, open [API keys](https://dashboard.stripe.com/apikeys), click **⋯** next to the key, then **Delete key**. The widget then says the key was refused, until you paste a new one.

If you think a key was copied somewhere it shouldn't be, delete it in Stripe and make a new one. A read-only key can't move money, but it does show your sales and customers.

## Troubleshooting

| The widget says | What to do |
| --- | --- |
| That's a secret key | Make a restricted key with Read permissions, as above. |
| This key can change things in your Stripe account | Edit the key in Stripe and set every permission to Read or None, or make a new one. |
| Stripe doesn't accept this key any more | The key was deleted, rolled or expired. Make a new one and paste it. |
| Can't read Subscriptions (or another resource) | Edit the key in Stripe and set that resource to Read. |
| Stripe asked to slow down | Something else is reading the same account a lot. The widget waits and tries again by itself. |

In iCUE, if the widget can't reach the helper, open **Stripe Connect Helper** from the Start menu to start it, or install it as in Step 1. If the widget isn't allowed, open **Stripe Connect Helper** from the Start menu and reset the allowed widgets, so the widget asks again.
