---
title: "Garderie Argenteuil — Privacy Policy"
date: 2026-12-02
lastmod: 2026-12-02
draft: false
hidden: true
summary: "How Garderie Argenteuil handles your data."
# Copied from the Garderie Argenteuil repository's PRIVACY.md. Keep the two in sync: edit PRIVACY.md,
# then paste its body (without the "# " title line) below this front matter and bump lastmod.
---

*[Version française](https://nosari20.github.io/apps/garderie/confidentialite/)*

*Last updated: 2 December 2026*

Garderie Argenteuil is an **unofficial** app made by a parent. It is not published by, or
affiliated with, the City of Argenteuil. **The developer receives no data: the app has no
server, no account, no ads and no analytics.**

## What the app sends, and to whom

The app talks to one service only: the **City of Argenteuil's Portail Famille**
(`portailfamille.argenteuil.fr`), always over HTTPS.

- To sign in, it sends the portal **your family code and password**, as your browser would.
- It then reads the bookings page: **your children's names, activities (canteen, study,
  after-school care, Wednesdays) and bookings**, day by day.

Nothing is sent anywhere else. How the portal handles this data is up to the City of Argenteuil
and its own privacy policy.

## What stays on the phone

- The family code and password, **encrypted** with an Android Keystore key that never leaves
  the phone.
- The bookings read from the portal, the needs you enter, and your settings.
- The list of reminders already sent, so they are not repeated.

This data is excluded from Android backups (`allowBackup="false"`), so it does not go to
Google's cloud.

## Notifications

Reminders are local notifications, worked out on the phone. No push service is used.

## Deleting your data

**Paramètres → Se déconnecter** erases the credentials, needs and stored bookings and stops the
reminders. Uninstalling the app also erases everything. The developer holds no data, so there is
nothing else to delete.

## Children

The app is meant for parents. Children's names come from the city's portal, stay on the phone
and are passed to no one.

## Contact

nosari20@gmail.com
