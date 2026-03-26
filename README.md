# CrowdPlay — Le Jukebox Social

**Transformez l'expérience musicale de votre bar en laissant vos clients choisir la musique.**

CrowdPlay est une solution SaaS B2B qui permet aux clients de bars et restaurants de suggérer et voter pour les prochains morceaux joués, via un simple scan de QR code. Le gérant conserve le contrôle total de l'ambiance musicale.

---

## Fonctionnalités

### Vue Client (mobile, via QR code)
- **Now Playing** — Titre en cours avec progression en temps réel
- **Recherche** — Catalogue de 30+ titres (FR & internationaux), filtré par l'ADN musical du lieu
- **Suggestion** — 2 suggestions par session de 30 min (anti-spam)
- **Vote** — Système de vote (+1) pour remonter les titres dans la file d'attente
- **Notifications** — Toast quand votre titre passe

### Dashboard Gérant (responsive, tablet/desktop)
- **Contrôle de la queue** — Veto, Skip, Boost, Pin
- **Mode DJ** — Désactiver temporairement les suggestions
- **ADN Musical** — Genres autorisés (whitelist), artistes bannis (blacklist)
- **Énergie par créneau** — Sliders pour ajuster l'intensité selon l'heure
- **Planning horaire** — Programmation des ambiances par plage horaire
- **Analytics** — Top 5 titres, activité par heure, KPIs en temps réel
- **QR Code** — Généré avec le branding CrowdPlay

### Général
- **Dark / Light mode** — Toggle avec transition fluide, persisté en localStorage
- **Synchronisation cross-tabs** — BroadcastChannel API entre vue client et gérant
- **Zéro dépendance** — Fichier HTML unique, fonts Google Fonts uniquement

---

## Stack

| Composant | Techno |
|-----------|--------|
| Frontend | HTML / CSS / JS vanilla |
| Typographie | Outfit + DM Sans (Google Fonts) |
| État | localStorage + BroadcastChannel API |
| Hébergement | Fichier statique (GitHub Pages, Vercel, etc.) |

---

## Lancer en local

```bash
# Avec Python
python3 -m http.server 3456

# Ou ouvrir directement
open index.html
```

---

## Roadmap

Ce prototype couvre le **MVP fonctionnel** (front-end). Les prochaines étapes pour un produit complet :

- [ ] Backend Node.js + WebSockets (temps réel multi-utilisateurs)
- [ ] Base de données PostgreSQL + Redis (queue persistante)
- [ ] Intégration catalogue musical B2B licencié (Soundtrack YB, Epidemic Sound)
- [ ] API Spotify (search/métadonnées uniquement)
- [ ] Authentification gérant + multi-établissements
- [ ] Paiement Stripe (abonnements Pro/Premium)
- [ ] PWA complète avec notifications push
- [ ] QR codes uniques par table (analytics granulaires)

---

## Licence

Projet confidentiel — usage interne uniquement.
