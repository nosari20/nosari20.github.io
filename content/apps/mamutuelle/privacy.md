---
title: "MaMutuelle — Privacy Policy"
date: 2026-11-28
lastmod: 2026-11-28
draft: false
hidden: true
summary: "How MaMutuelle handles your data."
# Copied from the MaMutuelle repository's PRIVACY.md. Keep the two in sync: edit PRIVACY.md,
# then paste its body (without the "# " title line) below this front matter and bump lastmod.
---

*[Version française](/apps/mamutuelle/confidentialite/)*

*Last updated: 28 November 2026*

MaMutuelle keeps your health-insurance (*mutuelle*) card and your pharmacies' email addresses
on your phone, so you can email the card to a pharmacy. **It collects nothing, sends nothing
by itself, and has no servers.** The developer has no access to any data you enter.

## What the app stores, and where

- your card files (PDF documents or photos) and the names you give your cards;
- your pharmacies: name, email address, optional note, and when you last sent to each;
- your settings: app lock on or off, email subject and message, language, theme, colour.

All of it is stored **only in the app's private storage on your device**. Card files and the
database are excluded from Android cloud backups and from device-to-device transfers, so they
never leave the phone that way either. If you move to a new phone, you add your card again.

The app is installed without the `INTERNET` permission, so it cannot transmit anything over a
network. There is no account, no sign-in, no analytics, no advertising, no crash reporting,
and no third-party SDK that collects data.

## When data leaves the device

Only when you send your card to a pharmacy. MaMutuelle then opens **your own email app**
with the pharmacy's address, a subject, a message and your card files attached. You review
the email and press Send there. From that point, the email is handled by your email provider
and received by the pharmacy, and their privacy policies apply. MaMutuelle never sends an
email itself and never receives a copy.

## Reading the pharmacy's sticker

When you scan a pharmacy's sticker, the camera image is read **on the phone** by Google's ML
Kit text recognition, using a model bundled inside the app. Images are not saved and not sent
anywhere. Only the email address you confirm is stored.

## Permissions the app requests, and why

| Permission | Why |
|---|---|
| Camera | to read the email address on a pharmacy's sticker, and to photograph your card if you choose to |
| Biometrics / screen lock (no permission prompt) | only if you turn on the app lock |

There is no location, contacts, microphone, storage or network permission. Files you pick
(a PDF, a photo) are opened through Android's system picker, which gives the app access to
that one file only.

## Children

The app is meant for adults managing their own and their family's cards. It is not directed
at children.

## Deleting your data

Delete a card or a pharmacy in the app to remove it and its files at once. Uninstalling the
app deletes everything it stored. Emails you sent remain in your email app's Sent folder and
with the pharmacy.

## Changes

Any change to this policy will appear in this file, with the date above updated.

## Contact

nosari20@gmail.com
