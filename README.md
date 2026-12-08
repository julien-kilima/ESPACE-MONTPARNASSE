ESPACE MON PARNASSE
Système informatisé de gestion de buvette et de point de vente
Projet : Espace Mon Parnasse
Version cible : V3
Base de travail fournie : mon_parnasseV2
Type d’application : Application web de gestion interne
Statut du document : Documentation de référence — initialisation de la V3
1. Présentation du projet
Espace Mon Parnasse est une application web destinée à informatiser et à centraliser les opérations quotidiennes d’une buvette / d’un bar. Elle vise à faciliter le suivi des ventes, de la caisse, des produits, des mouvements de stock et des opérations particulières, tout en améliorant la traçabilité et le contrôle des activités.

L’application est conçue pour un usage interne par le personnel de l’établissement. Elle constitue un outil de gestion opérationnelle et non une boutique de commerce électronique : les ventes sont enregistrées par les utilisateurs dans l’établissement et les paiements sont effectués en espèces.

La V3 a pour objectif de repartir d’une base documentaire et technique claire, de préserver les règles métier déjà définies, puis de moderniser progressivement l’architecture, l’interface, la sécurité et les fonctionnalités.
2. Objectifs
- Centraliser les opérations de vente et de gestion dans une seule application.
- Réduire les erreurs de calcul et de saisie.
- Suivre les entrées et sorties de stock.
- Assurer une traçabilité des opérations réalisées par les utilisateurs.
- Contrôler les ouvertures et clôtures de caisse.
- Produire des rapports utiles à la supervision de l’établissement.
- Séparer les responsabilités du gérant et du caissier.
- Préserver l’historique des opérations et faciliter les contrôles.
3. Périmètre fonctionnel connu
Les fonctionnalités ci-dessous sont documentées dans la version V2 fournie et constituent le socle fonctionnel à examiner pour la V3. Leur présence dans le projet ne remplace pas une recette complète sur une base de données de test.
3.1 Authentification et rôles
Deux rôles fonctionnels sont prévus :
Rôle	Responsabilités générales
Gérant (gerant)	Supervision, gestion des produits et des paramètres réservés à l’administration, consultation des rapports et configuration des prix de gros.
Caissier (caissier)	Opérations quotidiennes de caisse, enregistrement des ventes et opérations autorisées au comptoir.


L’application utilise une authentification par identifiant et mot de passe. La documentation V2 décrit également une conversion progressive d’anciens mots de passe stockés en clair vers un hachage sécurisé lors d’une connexion réussie.

Principe V3 : les droits doivent être vérifiés côté serveur sur chaque page et chaque action sensible. Masquer un lien dans le menu ne constitue pas une protection suffisante.
3.2 Gestion des produits
Le socle existant comprend des écrans de consultation et d’administration des produits, notamment :
- Ajout d’un produit.
- Modification des informations et du prix.
- Suppression d’un produit.
- Consultation de l’état du stock.
- Consultation d’un rapport de stock.
La gestion des produits et des prix doit rester sous le contrôle du rôle autorisé, principalement le gérant.
3.3 Ventes au détail
Le système permet l’enregistrement des ventes au détail avec prise en compte du prix du produit et de la quantité vendue.

Les règles documentées comprennent :
- Vérification de la disponibilité du stock.
- Calcul du montant total.
- Saisie du montant reçu du client.
- Calcul de la monnaie à rendre.
- Enregistrement de la vente, du mouvement de stock et du mouvement de caisse dans une transaction SQL.
- Blocage d’une vente lorsqu’aucune caisse n’est ouverte.
Les paiements sont prévus en espèces (FC).
3.4 Caisse journalière
Le module de caisse organise les journées commerciales de l’établissement.

Règles métier documentées :
1. Une seule caisse peut être ouverte à la fois.
2. L’ouverture commence avec un solde de 0 FC.
3. Une nouvelle journée ne peut pas être ouverte tant que la précédente n’est pas clôturée.
4. Les ventes sont rattachées à la journée commerciale de la caisse ouverte, même si l’heure réelle dépasse minuit.
5. À la clôture, le caissier saisit le montant physiquement compté.
6. Le système calcule et conserve l’écart entre le montant théorique et le montant compté.
7. La totalité du montant physiquement compté est enregistrée comme remise au gérant.
8. Les clôtures précédentes restent consultables.
Le fuseau horaire applicatif documenté est Africa/Lubumbashi.
3.5 Échanges de produits
Le module d’échange prend en charge les retours et remplacements de produits.

Règles métier documentées :
- Un échange peut comporter plusieurs produits retournés et plusieurs produits remis au client.
- Aucun ticket de caisse n’est exigé dans le processus décrit par la V2.
- Les prix de référence sont relus depuis la base de données côté serveur.
- La valeur des produits remis doit être supérieure ou égale à celle des produits retournés.
- Aucun remboursement, crédit client ou reliquat n’est prévu.
- Un éventuel complément est encaissé immédiatement.
- Un produit retourné ne réintègre le stock revendable que s’il est déclaré intact et revendable.
- Les produits remis au client sont retirés du stock.
- Les mouvements sont journalisés et associés à une référence d’échange.
- Les écritures sont réalisées dans une transaction SQL.
Règle métier à conserver et à vérifier dans la V3 : seuls les produits effectivement vendus par l’établissement peuvent être acceptés en retour. Chaque produit retourné doit pouvoir être rapproché d’une vente enregistrée avant validation de l’échange.
3.6 Ventes en gros
Le module de vente en gros utilise le stock principal de l’établissement.

Règles métier documentées :
- Vente d’un demi-casier de 10 bouteilles ou d’un casier complet de 20 bouteilles.
- Les quantités sont calculées sur l’ensemble de la vente : plusieurs marques peuvent être mélangées.
- Les ventes autres que 10 ou 20 bouteilles au total doivent être refusées.
- Le gérant configure le conditionnement et le prix du casier complet.
- Le prix du demi-casier correspond à 50 % du prix du casier complet.
- Le stock principal est diminué bouteille par bouteille.
- Le caissier peut effectuer une vente en gros, mais ne peut pas modifier les prix.
- Les changements de prix de gros sont historisés avec l’ancien prix, le nouveau prix, le gérant et la date.
- Les ventes en gros sont payées au comptant et utilisent la caisse ouverte.
La migration V2 prévoit un conditionnement de 20 bouteilles pour certains produits identifiés dans la base (notamment 33 Export, Doppel/Dopel et Peak 55). Les prix doivent être configurés par le gérant.
3.7 Rapports et historique
Le projet contient des pages liées aux rapports de ventes, aux archives et à la consultation du stock. La V3 devra préciser les indicateurs, filtres, périodes, exports et droits d’accès attendus pour chaque rapport.
4. Technologies identifiées dans la base V2
Élément	Technologie / composant
Langage serveur	PHP
Accès aux données	PDO
Base de données	MariaDB / MySQL selon compatibilité
Interface CSS	Bootstrap
Icônes	Font Awesome (présence à confirmer selon les pages)
Interactivité	JavaScript
Environnement local courant	XAMPP
Serveur web	Apache
Gestion de la base	phpMyAdmin


La documentation d’installation de la V2 recommande PHP 8.0 ou supérieur, PDO et pdo_mysql, ainsi que MariaDB 10.4 ou supérieur. Les migrations SQL fournies utilisent des constructions propres à MariaDB : elles ne doivent pas être exécutées telles quelles sur une autre variante de MySQL sans adaptation et tests préalables.
5. Organisation du projet fourni
La structure observée dans l’archive mon_parnasseV2 est la suivante :
mon_parnasseV2/
│
├── css/
│   └── theme.css
│
├── database/
│   └── migrations/
│       ├── 001_fondation_gestion_v2.sql
│       └── 002_ventes_gros.sql
│
├── docs/
│   ├── ETAT_MISE_A_JOUR.md
│   ├── PHASE_2_CAISSE_JOURNALIERE.md
│   ├── PHASE_3_ECHANGES.md
│   ├── PHASE_4_VENTES_EN_GROS.md
│   └── RECETTE_FINALE.md
│
├── images/
│
├── js/
│   └── theme.js
│
├── php/
│   ├── db.php
│   ├── login.php
│   ├── dashboard.php
│   ├── dashboard_admin.php
│   ├── dashboard_boss.php
│   ├── cash_register.php
│   ├── cash_helpers.php
│   ├── add_product.php
│   ├── update_product.php
│   ├── stock_report.php
│   ├── process_sale.php
│   ├── sales_report.php
│   ├── sales_archive.php
│   ├── exchanges.php
│   ├── wholesale_prices.php
│   ├── wholesale_sale.php
│   └── autres pages et traitements PHP
│
├── espace_parnasse (1).sql
└── README_INSTALLATION.md
Cette arborescence décrit l’archive examinée. Elle ne constitue pas encore l’architecture cible définitive de la V3.
6. Base de données
L’archive contient :
- Un export SQL historique : espace_parnasse (1).sql.
- Une migration de fondation : 001_fondation_gestion_v2.sql.
- Une migration dédiée aux ventes en gros : 002_ventes_gros.sql.
Les tables rencontrées dans la documentation et le projet comprennent notamment les utilisateurs, produits, ventes, archives de ventes, mouvements de stock, sessions et mouvements de caisse, rapports journaliers, échanges et historiques de prix de gros.

Attention : l’export SQL historique ne doit pas être importé sur une base déjà utilisée sans analyse préalable. Les migrations doivent être exécutées dans l’ordre prévu, après sauvegarde et sur une copie de test.
7. Installation locale — environnement de développement
Cette procédure résume l’installation de la base V2 fournie. Elle doit être adaptée et validée avant tout déploiement de la V3.
1. Installer et démarrer Apache et MariaDB avec XAMPP.
2. Copier le dossier du projet dans htdocs.
3. Créer ou sélectionner une base de données de développement.
4. Faire une sauvegarde avant toute intervention sur une base existante.
5. Vérifier les paramètres de connexion dans php/db.php : serveur, nom de base, utilisateur et mot de passe.
6. Sur une copie de la base, exécuter les migrations dans cet ordre :
   - database/migrations/001_fondation_gestion_v2.sql
   - database/migrations/002_ventes_gros.sql
7. Vérifier les comptes utilisateurs, leurs rôles et leur état actif.
8. Définir des mots de passe robustes pour les comptes de test.
9. Configurer les prix et conditionnements de gros avec un compte gérant.
10. Ouvrir l’application dans le navigateur, en adaptant l’URL au nom réel du dossier installé.
Exemple d’URL locale si le dossier est mon_parnasseV2 :
http://localhost/mon_parnasseV2/php/login.php
Ne pas copier les identifiants de connexion de développement vers un serveur public. Les paramètres sensibles doivent être protégés et exclus du dépôt de code.
8. Sécurité et bonnes pratiques
Avant toute utilisation réelle ou exposition sur Internet :
- Utiliser des mots de passe robustes et hachés avec les fonctions adaptées de PHP.
- Vérifier les autorisations côté serveur pour chaque page et action sensible.
- Utiliser des requêtes préparées PDO.
- Protéger les formulaires sensibles contre les attaques CSRF.
- Valider les données côté serveur ; ne jamais faire confiance aux montants calculés uniquement dans le navigateur.
- Encadrer les opérations financières et de stock dans des transactions SQL cohérentes.
- Protéger les fichiers de configuration et les identifiants de base de données.
- Activer HTTPS sur tout environnement accessible depuis Internet.
- Mettre en place des sauvegardes régulières et tester leur restauration.
- Journaliser les opérations importantes et limiter la modification des historiques.
- Tester les rôles gerant et caissier séparément.
Cette liste constitue un socle de bonnes pratiques et non une attestation que tous ces contrôles ont déjà été audités dans chaque fichier de la V2.
9. Principes de conception à respecter pour la V3
La modernisation devra suivre les principes suivants :
1. Préserver les données : aucune migration destructive sans sauvegarde, plan de retour arrière et validation.
2. Séparer les responsabilités : interface, logique métier, accès aux données et configuration doivent être organisés clairement.
3. Centraliser les règles métier : les calculs de caisse, de stock, de vente et d’échange ne doivent pas être dupliqués dans plusieurs pages.
4. Sécuriser par défaut : authentification, autorisations, validation serveur, CSRF et transactions SQL.
5. Tracer les opérations : chaque mouvement financier ou de stock doit être explicable et relié à une opération.
6. Soigner l’expérience utilisateur : interface moderne, cohérente, responsive et entièrement en français.
7. Faciliter la maintenance : code documenté, conventions de nommage, migrations versionnées et tests reproductibles.
10. Feuille de route proposée pour la V3
Cette feuille de route est une proposition de travail ; elle ne signifie pas que les éléments sont déjà développés.
Étape	Chantier	Résultat attendu
1	Audit de la V2	Inventaire du code, des tables, des règles et des anomalies
2	Conception V3	Architecture, diagrammes, rôles, flux et modèle de données validés
3	Fondation technique	Configuration, connexion DB, authentification et autorisations centralisées
4	Interface générale	Tableau de bord et composants visuels harmonisés
5	Produits et stock	Catalogue, inventaire, mouvements et alertes
6	Ventes et caisse	Vente au détail, encaissement, ouverture et clôture
7	Échanges et gros	Règles métier reprises et tests complets
8	Rapports	Rapports journaliers, historiques et impressions
9	Sécurité et qualité	Tests fonctionnels, contrôle des accès et audit
10	Déploiement	Sauvegarde, migration contrôlée, documentation utilisateur


11. Tests de validation indispensables
Avant de déclarer une version prête à l’exploitation, effectuer au minimum les tests suivants sur une base de test :
- Connexion et déconnexion des deux rôles.
- Refus d’accès aux pages et actions non autorisées.
- Ouverture de caisse à 0 FC et blocage d’une seconde ouverture.
- Vente au détail, calcul de monnaie, mise à jour du stock et de la caisse.
- Refus d’une vente lorsque le stock est insuffisant.
- Clôture de caisse avec et sans écart.
- Vérification de la remise et de l’historique des clôtures.
- Échange de valeur égale et échange avec complément.
- Refus d’un retour sans vente correspondante.
- Gestion correcte des produits retournés revendables ou non revendables.
- Vente en gros de 10 et 20 bouteilles, y compris avec plusieurs marques.
- Refus des quantités non autorisées et des stocks insuffisants.
- Vérification des droits de modification des prix de gros.
- Vérification des rapports, archives et impressions.
- Test de sauvegarde et de restauration de la base.
La fiche détaillée de recette existante se trouve dans docs/RECETTE_FINALE.md.
12. Limites et statut de cette documentation
Ce README est établi à partir de l’archive mon_parnasseV2.zip et des documents qu’elle contient. Il décrit le socle et les règles documentées de cette version, puis propose une orientation pour la V3.

L’archive ne prouve pas à elle seule que toutes les fonctionnalités sont exemptes d’erreurs ni que tous les scénarios ont été testés sur la base réelle. La V2 doit donc être auditée avant de décider précisément ce qui sera conservé, corrigé, remplacé ou ajouté dans la V3.
13. Licence et propriété du projet
Projet interne : Espace Mon Parnasse.

Les droits de distribution, de réutilisation et de publication doivent être définis par le propriétaire du projet avant toute diffusion externe.
Espace Mon Parnasse — Une gestion plus simple, plus fiable et mieux contrôlée.
