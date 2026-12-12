# Demandes NONAME

Outil gratuit pour noter, suivre et partager les demandes de NONAME AGENCY SA (studio, label, services artistes).

- **Hébergement :** GitHub Pages (gratuit)
- **Base de données + connexion :** Supabase (offre gratuite)
- **Accès :** seules les personnes que tu invites peuvent se connecter et modifier

Le site est une seule page (`index.html`), sans installation ni build.

---

## Fonctionnalités

- **Tableau des demandes** : nom du client, demande, sessions studio, date de contact, statut et dernière modification
- **Plusieurs sessions studio par demande** : choisis autant de dates que nécessaire (chaque date devient une pastille). Clic sur une pastille = modifier la date, × = la retirer
- **Statut modifiable directement dans le tableau** : Nouvelle → En cours → En attente → Confirmée → Terminée / Annulée (pastilles de couleur)
- **Date de fin** : quand une demande passe en « Terminée », la date du jour est notée automatiquement (modifiable dans la fiche, champ « Date de fin »). Elle s'affiche sous le statut (« ✓ le 12.10 »), apparaît dans le calendrier (point vert) et dans le récap
- **Responsable obligatoire** : Johan, Michael, Arnaud, William ou **« 🔑 Pas de responsable »** (session sans ingénieur : comptée comme assignée, mais tout le montant va à NoName, hors parts et hors remboursements), chacun avec sa couleur (pastille dans le tableau, modifiable directement). Une demande sans responsable est signalée « ⚠ À assigner » ; filtre par responsable
- **Prix & paiements** (depuis la fiche) : prix total, barre de progression, reste à payer. Chaque encaissement (« + Encaisser » : montant, date, mode TWINT / espèces / virement / carte) est inscrit dans un **registre des paiements** (table `paiements`) ; le « Déjà payé » est recalculé par la base à partir de ce registre et ne peut pas être modifié à la main. Seul l'admin peut supprimer une ligne du registre. Colonne « Paiement » (Non payé / Acompte / Payé), filtre « À encaisser », carte « Paiements » et section « À encaisser » dans le récap
- **Frais de paiement en ligne (3 %)** : sur les paiements par **carte** et **lien de paiement** (nouveau mode « En ligne (lien de paiement) »), NoName paie 3 % du montant encaissé. Ces frais sont retirés du montant de la session **avant** le partage : les parts des responsables (30 / 40 / 50 %) et les remboursements sont calculés sur le reste. Visibles dans le détail par session et dans la Comptabilité ; taux réglable dans Admin → 🧾 Factures
- **TVA 8,1 % toujours ajoutée** : le prix saisi (et le total des prestations) est **hors TVA**. Le montant que le client doit payer = prix + TVA : c'est lui qui est utilisé pour « Payé / Acompte / Reste à payer », la facture (Total HT, TVA, Total TTC) et la QR-facture. Taux réglable dans Admin → 🧾 Factures. Case **« Sans TVA »** dans la fiche pour une demande dont le prix est final (pas de TVA facturée). Les prestations, le tableau « ce que chacun a rapporté » et les remboursements sont toujours **hors TVA**
- **Prestations** (fiche, section « Prestations, prix & paiement ») : Enregistrement (100.-/h) et Enregistrement heures creuses (60.-/h), quantité = heures des sessions, Mix basique (150.-), Mix Pro (200.-), Master (80.-), Master prix préférentiel (60.-), Prod sur mesure (250.-), Beatmaking (250.-), Vocal tuning / coaching (150.-), Direction artistique (170.-), Projet sur devis et Projet EP (prix libre, comptés en formule complète 40 %), **Session sans ingénieur** (prix à l'heure à saisir ; comme la vidéo, facturée au client mais hors parts des responsables et hors remboursements), Vidéo (tarif à définir ; **secteur vidéo** : facturée au client, mais hors parts des responsables, hors « ce que chacun a rapporté » (ligne « 🎬 Secteur vidéo » à part) et hors remboursements, car l'équipe ne s'occupe que de la musique) et « Autre » (prix libre, ou négatif pour une remise). Pour chaque ligne : quantité, prix unitaire modifiable et **« Fait par »** (le responsable qui a fait la prestation). Le prix total est calculé automatiquement ; la facture détaille chaque ligne. Tarifs modifiables dans Admin → 🧾 Factures
- **Ce que chacun a rapporté (Admin → Comptabilité)** : par responsable, heures d'enregistrement, mix, masters, prods, autres, facturé, encaissé et part du total, sur l'année ou les 12 semaines affichées, avec export CSV du détail
- **🔁 Remboursements (panel admin)** : dettes des responsables envers NoName (ex. « Heures offertes à TIF », 24 h × 50.- = 1'200.-). **Prioritaire** (par défaut) : le revenu encaissé des sessions des responsables rembourse d'abord la dette (la plus ancienne en premier) ; les parts 30 / 40 / 50 % ne sont calculées que sur ce qui reste. **Au choix** : on coche les prestations qui servent à rembourser (ex. les 1'130.- de Johan avec Tanya), avec un montant compté réductible ; une prestation déjà comptée dans une autre dette est signalée. **Automatique** : tout le revenu des sessions des responsables à partir d'une date (part en %, revenu encaissé ou facturé), la plus ancienne dette en premier. Répartition commune ou à parts égales. En mode prioritaire, l'admin peut **exclure** une session d'une dette (bouton « Exclure », puis « ↩ Remettre »). Option **« Rembourse avec »** : 100 % du montant des prestations, ou seulement **la part du responsable** (30 / 40 / 50 %) — NoName garde alors sa part normale. Versements à la main possibles. Pour chaque dette : barre de progression, contribution de chaque responsable, liste des sessions qui ont remboursé, export CSV
- **✅ Tâches** (page à part, adresse `#taches`, pour toute l'équipe) : **Dossiers → Listes (projets) → Tâches**. Chaque projet a un statut (Idée, En cours, En pause, Terminé), un responsable, une échéance, une description et une **barre d'avancement** (tâches faites / total). Chaque tâche : statut (À faire, En cours, Fait), priorité, qui, échéance, notes, déplaçable dans une autre liste. Vues « Tous les projets » (tableau + chiffres), « Mes tâches », « En retard / 7 jours », « Toutes les tâches ». Mises à jour en direct (tables `taches_dossiers`, `taches_listes`, `taches`)
- **👥 Suivi clients** (page à part, adresse `#suivi`, visible et modifiable par toute l'équipe) : uniquement les clients ajoutés à la main (champ « Ajouter un client » qui propose les clients existants ou accepte un nouveau nom, ou « ➕ Ajouter au suivi » dans la fiche client), avec un **statut** (À contacter, Attente de réponse, En discussion, Veut revenir, Client fidèle, Pas intéressé), des **actions** (Veut revenir, Relancer, Envoyer un devis…), la **prochaine action** avec une **date de relance** (🔔 en retard / aujourd'hui), qui s'en occupe, le contact et un **fil de commentaires** daté et signé. Filtres (À relancer, par statut, par responsable) et recherche. Le statut apparaît aussi en haut de la fiche client (table `suivi_clients`)
- **💸 Parts & remboursements** (page à part, onglet en haut à côté de « 📅 Réservations », adresse `#parts`, visible par toute l'équipe, modifiable seulement par l'admin) :
  - **Parts des responsables** : **30 % / 70 % uniquement pour un enregistrement seul de 2 h maximum** ; **40 % / 60 % dans tous les autres cas** (plusieurs prestations, projet, mix, coaching, prestation « Autre », prestations pas encore détaillées) ; exception **prod sur mesure et beatmaking = 50 % / 50 %** (le beatmaker a toujours sa moitié) (réglable dans Admin → 🧾 Factures). Calcul sur le prix hors TVA de chaque prestation, pour la personne « Fait par ». Les montants qui remboursent une dette vont entièrement à NoName. Pour chacun : généré, versé, reste à lui verser. **Versements par mois** : un tableau mois × responsable (part du mois, ✓ versé / à verser / en attente du client) avec le total généré, le total versé et le reste à verser ; l'admin clique « Verser » pour enregistrer le paiement du mois (table `versements_parts`, colonne `mois`)
  - **Ce que chacun a rapporté** (depuis le début), visible par tous
  - **Remboursements** en lecture seule (modification dans Admin → 🔁 Remboursements)
  - **Contrôles** (Admin → 🔎 Contrôles, réservé à Michael) : liste automatique des incohérences (terminée sans prix, prestations ≠ prix, heures facturées ≠ calendrier, factures en double ou périmées, sessions passées non clôturées, etc.) ; l'admin peut marquer un point « ✓ Vérifié » pour le ranger. Les explications sont masquées par défaut : bouton « ℹ️ Aide » (page Parts et panel admin) pour les afficher
- **Coordonnées client & CRM** : dans la fiche, champs « E-mail du client », « Adresse du client » et « Lien CRM » (lien https:// vers la fiche du client dans votre CRM). Le lien apparaît aussi en « CRM ↗ » dans le tableau, et les coordonnées en haut de la fiche client
- **🧾 Générer la facture** (dans la fiche, section Prix & paiement) : enregistre la fiche, crée une facture numérotée automatiquement par la base (2026-001, 2026-002…) dans la table `factures`, puis l'affiche au format A4 : coordonnées NONAME, client, sessions, total, acomptes déjà payés, montant à payer, échéance et **QR-facture suisse** (section paiement avec code QR scannable par les apps bancaires). Boutons « 🖨 Imprimer / PDF » et « ✉ Envoyer par e-mail » (message prérempli à l'adresse du client ; joindre le PDF). Chaque facture reste consultable telle qu'elle a été émise. Coordonnées de l'entreprise, IBAN, TVA et délai de paiement : **Admin → 🧾 Factures** (modifiables par l'admin uniquement), avec la liste des factures émises (suppression des anciennes factures par l'admin ; le numéro n'est pas réutilisé) et un export CSV
- **Comptabilité (panel admin)** : rendement **par mois ou par semaine** (facturé, encaissé, écart, sessions, heures de studio), graphique facturé / encaissé avec détail au survol, tableau par période, répartition par mode de paiement, liste de ce qui reste à encaisser. Exports CSV du registre des paiements et de la synthèse (à garder en sauvegarde)
- **Vue d'ensemble enrichie (panel admin)** : chiffres du mois et de la semaine, « ⚠ À surveiller » (sans prix, sans date, sessions passées non clôturées, impayés anciens…), meilleurs clients, activité par profil
- **Sur téléphone** : même mise en page que sur ordinateur (on zoome avec deux doigts) ; bouton « 📱 Vue mobile » pour passer à une version empilée, « 🖥 Vue ordinateur » pour revenir (mémorisé sur l'appareil)
- **Titre de chaque session** : champ « Titre de la session (facultatif) » sous les horaires (ex. « Voix titre 2 »), appliqué à la date ajoutée ; modifiable avec 🕐 sur la pastille. Affiché dans les calendriers, les sessions du mois, les prochaines sessions, la fiche client, les récaps et la facture
- **Horaires des sessions** : menus « 🕐 de … à … » à côté du champ date (ex. 14h–16h, 18h30–19h) ; bouton 🕐 sur chaque pastille pour changer l'horaire. Affichés dans le tableau, les calendriers, la fiche client et les récaps
- **Saisie des dates fiable** : une date tapée (jj/mm/aaaa) est enregistrée même sans appuyer sur Entrée ; une date impossible (ex. 45/13/2026) est refusée avec un message
- **Profils** : à la connexion, chacun choisit son profil (Johan, Michael, Arnaud, William) ou **« ➕ Nouveau profil… »** : une barre permet d'écrire le nom voulu. Après connexion (bon mot de passe), ce profil s'ajoute à la liste pour tout le monde (table `profils`). Michael peut supprimer un profil créé depuis le panel admin
- **Panel admin (Michael uniquement)** : profil « Michael » + mot de passe **admin** (compte Supabase séparé `michael-admin@noname-calendar.app`). Bouton « 🛡️ Admin » : personnes connectées en ce moment, chiffres par responsable (demandes, sessions à venir, facturé / encaissé / reste), activité récente, export CSV. Avec le mot de passe d'équipe, Michael est connecté normalement, sans panel admin
- **Logs (panel admin)** : chaque création, modification et suppression de demande / profil est enregistrée **par la base de données elle-même** (déclencheur PostgreSQL, table `journal`) avec la date, le profil, le compte (Admin / Équipe, vérifié) et le détail « avant → après ». Lecture réservée au compte admin, aucune écriture possible depuis le site. Filtres, recherche, export CSV, bouton « ↩ Restaurer » pour une demande supprimée
- **Connexions & comptes (panel admin)** : historique des connexions au site (profil, compte, appareil), comptes Supabase et dernière connexion, rappel des règles de sécurité
- **Sessions du mois** listées sous le mini calendrier (date, client, horaire, couleur du responsable)
- **Catégories** (Toutes, Actives, statuts…) repliées derrière le bouton « ☰ Catégorie »
- **Bouton ☀️ Clair / 🌙 Sombre** en haut (mémorisé sur l'appareil ; sinon suit le réglage de l'appareil)
- **Grille horaire (vue « Semaine », par défaut dans le grand calendrier)** : 7 jours × heures, chaque session calée sur son horaire par crans de 30 min. **Glisser-déposer** une session pour changer son jour / son horaire (sa durée est gardée) ; glisser une session de la ligne « Sans horaire » dans la grille pour lui donner un horaire ; clic sur un créneau vide = nouvelle session à ce jour et cette heure ; clic sur un jour = journée
- **Journée heure par heure** : clic sur un jour du grand calendrier, ou bouton « 🕐 Voir la journée » dans le détail du jour du mini calendrier → planning de 8h à 22h (élargi si besoin) avec chaque session à sa place, couleur du responsable, sessions qui se chevauchent côte à côte, ligne rouge = heure actuelle, jours précédent / suivant
- **Quand la session a été placée** : chaque nouvelle session enregistre la date, l'heure et le profil qui l'a ajoutée (« placée le 09/10/2026 14:53 par Michael »), visible dans la journée, le détail du jour, la fiche client et au survol des pastilles. Pour les sessions plus anciennes : « ≈ » date de création de la demande
- **Calendriers = toutes les sessions placées** : le mini calendrier, le grand calendrier et la journée affichent toutes les sessions (quel que soit le statut, sauf « Annulée »), uniquement aux dates des sessions — pas la date de contact, de saisie ou de modification. La vue « Tout » masque en plus les demandes terminées. Chaque jour de session est surligné dans le mini calendrier (plus foncé s'il y a plusieurs réservations)
- **Effets visuels** : à chaque ajout ou modification (par toi ou un autre membre en direct), la ligne s'illumine et le jour concerné « pulse » dans le calendrier
- **Grand calendrier** — affiche sessions, contacts et fins ; vue « Mois » ou « Tout » (tous les événements passés et à venir), alerte des demandes sans date de session (bouton « 📅 Grand calendrier » en haut, ou « Ouvrir le grand calendrier » sous le mini calendrier) : mois entier en plein écran, nom de chaque session écrit dans la case, couleur du responsable ; fins (✓) et contacts (☎) affichables ; clic sur une session = fiche, clic sur un jour = nouvelle session. Sur téléphone : vue agenda jour par jour
- **Fiche client** : clic sur le nom d'un client dans le tableau (ou bouton « 👤 Fiche client » dans une fiche) → toutes ses demandes, un calendrier de ses sessions uniquement, la liste de ses sessions, ce qu'il/elle doit (facturé / payé / reste) et un bouton « Copier son récap » à lui envoyer
- Clic sur un jour : détail du jour, tableau filtré sur cette date, bouton « + Réservation ce jour »
- Compteurs : demandes actives, réservations sous 7 jours, réservations du mois, en attente
- Colonne latérale : prochaines réservations et dernières modifications
- Fiche détaillée : coordonnées, type, responsable, budget (CHF), notes, **updates datées et signées**, suppression
- Filtres par statut via le bouton « ☰ Catégorie » (« Toutes » par défaut), recherche, tri (réservation, modification, contact, client)
- Bouton « Copier le récap » : résumé à coller dans WhatsApp ou un mail
- **Dates au format jj/mm/aaaa** partout, avec un calendrier de saisie en français (on peut aussi taper la date au clavier, ex. 15/10/2026)
- **FR / EN** : bouton en haut à droite pour passer tout le site en anglais (mémorisé sur chaque appareil). Les noms et notes saisis ne sont pas traduits
- Accès par **un seul mot de passe d'équipe**, synchronisation en temps réel, mode clair / sombre, utilisable sur mobile

---

## Installation (≈ 15 minutes)

### 1. Créer le projet Supabase

1. Crée un compte sur [supabase.com](https://supabase.com) et un **nouveau projet** (région Europe, ex. Frankfurt).
2. Va dans **SQL Editor** → **New query**, colle le script ci-dessous et clique **Run** :

```sql
-- Table des demandes
create table public.demandes (
  id         uuid primary key default gen_random_uuid(),
  titre      text not null,
  client     text default '',
  type       text default 'Autre',
  priorite   text default 'normale' check (priorite in ('basse','normale','haute','urgente')),
  statut     text default 'nouvelle' check (statut in ('nouvelle','en-cours','en-attente','confirmee','terminee','annulee')),
  echeance   date,
  date_reservation date,          -- première session (compatibilité / tri)
  sessions   date[] not null default '{}',  -- toutes les dates de session studio
  date_fin   date,                          -- date à laquelle la demande s'est terminée
  horaires   jsonb not null default '{}',   -- horaires par session : {"2026-10-15": {"d": "14:00", "f": "16:00"}}
  prix       numeric(10,2) check (prix is null or prix >= 0),  -- prix total (CHF)
  paye       numeric(10,2) not null default 0 check (paye >= 0),  -- montant déjà payé (CHF)
  date_contact     date,
  contact    text default '',
  notes      text default '',
  resp       text default '',
  budget     text default '',
  cree_le    timestamptz default now(),
  maj_le     timestamptz default now(),
  cree_par   uuid default auth.uid() references auth.users(id)
);

-- Sécurité : seules les personnes connectées peuvent lire et écrire
alter table public.demandes enable row level security;

create policy "Membres : lecture"     on public.demandes for select to authenticated using (true);
create policy "Membres : ajout"       on public.demandes for insert to authenticated with check (true);
create policy "Membres : modification" on public.demandes for update to authenticated using (true) with check (true);
create policy "Membres : suppression" on public.demandes for delete to authenticated using (true);

-- Temps réel
alter publication supabase_realtime add table public.demandes;
```

### 2. Fermer les inscriptions publiques

Dans **Authentication** → **Sign In / Providers** :

- Laisse **Email** activé.
- Désactive **Allow new users to sign up**.

Ainsi, personne ne peut se créer un compte seul : seuls les membres invités accèdent à l'outil.

### 3. Récupérer les clés

Dans **Project Settings** → **API** (ou **Data API**), copie :

- **Project URL** → ex. `https://abcdxyz.supabase.co`
- **anon / publishable key** (la clé publique)

Ouvre `index.html` et remplace en haut du script :

```js
const SUPABASE_URL = "https://VOTRE-PROJET.supabase.co";
const SUPABASE_ANON_KEY = "VOTRE_CLE_ANON_PUBLIQUE";
```

### 4. Mettre en ligne sur GitHub Pages

1. Crée un dépôt sur GitHub, ex. `NoName-Calendar` (public, car Pages est gratuit sur les dépôts publics).
2. Ajoute `index.html` et `README.md` (bouton **Add file → Upload files**).
3. Va dans **Settings** → **Pages** → **Source : Deploy from a branch** → branche `main`, dossier `/ (root)` → **Save**.
4. Après 1–2 minutes, le site est en ligne sur :
   `https://TON-PSEUDO.github.io/NoName-Calendar/`

### 5. Autoriser l'adresse du site dans Supabase

Dans **Authentication** → **URL Configuration** :

- **Site URL** : `https://TON-PSEUDO.github.io/NoName-Calendar/`
- **Redirect URLs** : ajoute la même adresse.

Sans ça, le lien de connexion reçu par e-mail ne ramènera pas sur le site.

---

## Partager avec l'équipe (un seul mot de passe)

Le site demande uniquement **un mot de passe commun** à toute l'équipe (pas d'e-mail à saisir).
En coulisses, il se connecte à un compte Supabase partagé : `equipe@noname-calendar.app` (défini par `EQUIPE_EMAIL` dans `index.html`).

**Créer le compte équipe (une seule fois) :**
1. Supabase → **Authentication** → **Users** → **Add user** → **Create new user**.
2. E-mail : `equipe@noname-calendar.app` · Mot de passe : celui de l'équipe · coche **Auto Confirm User**.

Envoie ensuite le lien du site et le mot de passe à l'équipe. Chacun peut indiquer son prénom à la connexion : il signe ses updates (mémorisé sur son appareil).

**Créer le compte admin de Michael (une seule fois)** : **Authentication** → **Users** → **Add user** → **Create new user** → e-mail `michael-admin@noname-calendar.app`, mot de passe admin choisi par Michael, coche **Auto Confirm User**. Le mot de passe n'est jamais écrit dans `index.html` (le dépôt est public) : c'est Supabase qui le vérifie.

**Changer le mot de passe** (ex. quelqu'un quitte l'équipe) : **Authentication** → **Users** → clic sur `equipe@noname-calendar.app` → **Reset password** / changer le mot de passe. Les sessions déjà ouvertes restent actives jusqu'à déconnexion ; pour éjecter tout le monde, supprime l'utilisateur et recrée-le.

---

## Modifier l'outil

Tout se trouve dans `index.html`. Modifie le fichier directement sur GitHub (icône crayon) : le site se met à jour en 1–2 minutes après le commit.

| Ce que tu veux changer | Où |
|---|---|
| Liste des types de demandes | `const TYPES = [...]` dans le script |
| Priorités | `const PRIOS = [...]` (+ contrainte `check` dans la table si tu ajoutes une valeur) |
| Statuts | `const STATUTS = [...]` (+ contrainte `check` dans la table) ; `const CLOS` = statuts considérés comme fermés |
| Responsables (noms et couleurs) | `const RESPS = [...]` dans le script + variables `--r-johan`, etc. dans `:root` |
| Traductions anglaises | dictionnaire `const EN = {...}` (texte français → anglais) et `const RULES` (phrases avec chiffres) en haut du script |
| Couleurs | variables `--accent`, `--bg`, etc. dans `:root` en haut du `<style>` |
| Titre et sous-titre | balises `<h1>` et `<p class="sub">` |

Pour ajouter un champ (ex. « lieu ») :

1. Dans Supabase SQL Editor : `alter table public.demandes add column lieu text default '';`
2. Dans `index.html` : ajoute un `<input id="e-lieu">` dans le tiroir d'édition, puis `lieu: $("e-lieu").value` dans l'enregistrement et `$("e-lieu").value = i.lieu || ""` à l'ouverture.

---

## Limites de l'offre gratuite

- **Supabase Free :** 500 Mo de base de données, largement suffisant pour des milliers de demandes. Un projet sans activité pendant 7 jours est mis en pause : il suffit de le relancer depuis le tableau de bord (les données sont conservées).
- **E-mails de connexion :** le service d'e-mail intégré de Supabase est limité à quelques envois par heure. C'est suffisant pour une petite équipe. Pour plus de volume, configure un SMTP (ex. Brevo ou Resend, gratuits) dans **Authentication** → **Emails** → **SMTP Settings**.
- **GitHub Pages :** gratuit sur un dépôt public. Le code est visible, pas les données (protégées par la connexion).

---

## Dépannage

| Problème | Solution |
|---|---|
| Bandeau « Configuration manquante » | Les clés Supabase ne sont pas remplies dans `index.html` |
| « Mot de passe incorrect » alors qu'il est bon | Le compte `equipe@noname-calendar.app` n'existe pas ou n'est pas confirmé (étape Partager) |
| Le lien e-mail ouvre une page vide ou localhost | Vérifie la **Site URL** et les **Redirect URLs** (étape 5) |
| « Liste indisponible » | Le projet Supabase est en pause → relance-le depuis le tableau de bord |
| Les autres ne voient pas les changements en direct | Relance la ligne `alter publication supabase_realtime add table public.demandes;` |

---

## Confidentialité

- Les données (demandes, prix, paiements) ne sont envoyées par la base **qu'après connexion** (règles RLS) ; le panel admin et les logs uniquement au compte admin.
- Le site n'est pas indexé par les moteurs de recherche (`noindex` + `robots.txt`).
- Pour cacher aussi le **code** : passer le dépôt GitHub en privé. GitHub Pages ne publie un dépôt privé qu'avec un abonnement payant (GitHub Pro) ; sinon, héberger le site sur Cloudflare Pages ou Netlify (gratuits, compatibles dépôts privés). Penser alors à mettre la nouvelle adresse dans Supabase → Authentication → URL Configuration.
