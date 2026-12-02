---
title: "Garderie Argenteuil — Politique de confidentialité"
date: 2026-12-02
lastmod: 2026-12-02
draft: false
hidden: true
summary: "Comment Garderie Argenteuil traite vos données."
# Copied from the Garderie Argenteuil repository's PRIVACY.fr.md. Keep the two in sync: edit PRIVACY.fr.md,
# then paste its body (without the "# " title line) below this front matter and bump lastmod.
---

*[English version](https://nosari20.github.io/apps/garderie/privacy/)*

*Dernière mise à jour : 2 décembre 2026*

Garderie Argenteuil est une application **non officielle**, développée par un parent. Elle n'est
pas éditée par la Ville d'Argenteuil et n'a aucun lien avec elle. **Le développeur ne reçoit
aucune donnée : l'application n'a pas de serveur, pas de compte, pas de publicité et pas de
mesure d'audience.**

## Ce que l'application envoie, et à qui

L'application échange avec un seul service : le **Portail Famille de la Ville d'Argenteuil**
(`portailfamille.argenteuil.fr`), toujours en HTTPS.

- Pour se connecter, elle envoie au portail **votre code famille et votre mot de passe**,
  comme le ferait votre navigateur.
- Elle lit ensuite la page des réservations : **noms de vos enfants, activités (cantine, étude,
  accueil du soir, mercredis) et réservations** jour par jour.

Rien n'est envoyé ailleurs. Le traitement de ces données par le portail relève de la Ville
d'Argenteuil et de sa propre politique de confidentialité.

## Ce qui reste sur le téléphone

- Le code famille et le mot de passe, **chiffrés** avec une clé du Keystore Android qui ne
  quitte jamais le téléphone.
- Les réservations lues sur le portail, les besoins que vous saisissez et vos réglages.
- La liste des rappels déjà envoyés, pour ne pas les répéter.

Ces données sont exclues des sauvegardes Android (`allowBackup="false"`) : elles ne partent pas
dans le cloud de Google.

## Notifications

Les rappels sont des notifications locales, calculées sur le téléphone. Aucun service de
notification à distance n'est utilisé.

## Supprimer vos données

**Paramètres → Se déconnecter** efface les identifiants, les besoins, les réservations
enregistrées et arrête les rappels. Désinstaller l'application efface aussi tout. Le
développeur ne détenant aucune donnée, il n'y a rien d'autre à supprimer.

## Enfants

L'application s'adresse aux parents. Les noms des enfants proviennent du portail de la ville,
restent sur le téléphone et ne sont transmis à personne.

## Contact

nosari20@gmail.com
