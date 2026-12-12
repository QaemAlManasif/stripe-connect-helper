# Stripe Connect Helper

The small Windows helper for the **Stripe Connect** widget (iCUE on the CORSAIR XENEON EDGE, and Spacedash). It connects the widget to your Stripe account with your Stripe API key. The key stays encrypted on this PC; the widget never sees it.

It replaces the Stripe module of **Qaem Hub**, which is discontinued. It answers at the same address, `ws://127.0.0.1:57100/m/stripe`, so the widget you already have keeps working: there's nothing to update in iCUE.

## Install

1. **If Qaem Hub is installed, uninstall it first:** Settings > Apps > Installed apps > Qaem Hub > Uninstall. The same goes for a "… Module" app from qaemdev.com. The installer refuses to run while either is installed, because they hold the same port.
2. Download **[the latest Stripe Connect Helper installer (.msi)](https://github.com/QaemAlManasif/stripe-connect-helper/releases/latest)** from Releases.
3. Open the downloaded file. It installs for your Windows account only: no administrator rights and no restart.

Windows may say "Windows protected your PC", because the installer isn't code-signed yet. Choose **More info > Run anyway**. Each release lists the file's SHA-256, so you can check you got the file published here.

## What it does on your PC

- Installs into `%LOCALAPPDATA%\QaemDev\Stripe Connect Helper`.
- Runs in the background and starts with Windows. It has no window and no tray icon: open **Stripe Connect Helper** from the Start menu to see whether it's running, reset the widgets you allowed, or quit it.
- Listens only on this PC, on `127.0.0.1:57100`, which it shares with the other QaemDev helpers. Only widgets running in iCUE or Spacedash may connect; web pages can't. Nothing is reachable from the network.
- The first time a widget asks to use it, a small window asks you to allow it. The widget shows a 4-digit code: allow it only if the codes match.
- Keeps its data in `%LOCALAPPDATA%\QaemHub\data\stripe`, the folder Qaem Hub used, so your sign-ins and allowed widgets carry over.
- Downloads nothing and updates nothing by itself. New versions are published here as releases.

## Uninstall

Settings > Apps > Installed apps > **Stripe Connect Helper** > Uninstall. Its data and log stay in `%LOCALAPPDATA%\QaemHub\data\stripe`; delete that folder to remove them as well.

## Support

- **Setup guide:** [qaemdev.com/guides/stripe-connect-setup](https://qaemdev.com/guides/stripe-connect-setup)
- **Product page:** [qaemdev.com/products/stripe-connect](https://qaemdev.com/products/stripe-connect)
- **Help:** [qaemdev.com/support](https://qaemdev.com/support)

A copy of the setup guide is also in [SETUP.md](SETUP.md).
