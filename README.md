<a href=""><img src="images/veolialogo.png"></a>

[![GitHub Release][releases-shield]][releases]
[![hacs][hacsbadge]][hacs]
[![CI][ci-shield]][ci]
[![Hassfest][hassfest-shield]][hassfest]
[![License][license-shield]](LICENSE)
[![Project Maintenance][maintainer-shield]][maintainer]

_Intégration Home Assistant pour Veolia Eau (compatible avec https://www.eau.veolia.fr)._

> ### Portails compatibles : voir [Portails Veolia supportés](#portails-veolia-supportés)
>
> ### N'est PAS compatible avec : https://service.eau.veolia.fr & https://espace-client.vedif.eau.veolia.fr

---

## Informations disponibles

**Cette intégration configurera les plateformes suivantes.**

| Plateforme      | Description                                         |
| --------------- | --------------------------------------------------- |
| `sensor`        | Affiche les informations de l'API Veolia            |
| `switch`        | Switch d'activation/désactivation des alertes conso |
| `text`          | Saisie des valeurs de réglages des alertes          |
| `binary_sensor` | Indique si les alertes conso sont activées           |

### Données disponibles

- Consommation d'eau (journalière, mensuelle)
- Index de consommation d'eau
- Seuils d'alertes de consommation d'eau
- État des alertes de consommation d'eau
- Date de la dernière relève de consommation d'eau

> #### **Note :** Les données de l'intégration sont mises à jour toutes les 6h par défaut (intervalle configurable de 1 à 24h dans les options de l'intégration).

### Capteurs

<a href=""><img src="images/capteurs.png" alt="Capteurs Veolia dans Home Assistant"></a>

### Contrôles

<a href=""><img src="images/controles.png" alt="Contrôles des alertes Veolia"></a>

### Configuration des alertes

L'intégration Veolia permet de configurer des alertes de consommation d'eau pour surveiller votre utilisation
quotidienne et mensuelle, et même pour détecter une fuite si vous n'êtes pas chez vous.

Les alertes sont activées ou désactivées en renseignant les champs seuils d'alertes (0 = désactivé, >0 = activé).

Il existe 3 types d'alertes :

- Alerte journalière
  - L'alerte journalière se déclenche si votre consommation d'eau quotidienne dépasse un certain seuil **cette valeur est en litres, le minimum est de 100 litres.**
- Alerte mensuelle
  - L'alerte mensuelle se déclenche si votre consommation d'eau mensuelle dépasse un certain seuil **cette valeur est en mètres cubes, le minimum est de 1 m³**.
- Alerte logement « vide »
  - L'alerte logement vide se déclenche si une consommation d'eau est détectée alors que vous n'êtes pas chez vous.

Informations supplémentaires :

> Les entités binaires indiquent si une alerte est **activée** (seuil supérieur à 0), pas si un dépassement est en cours : Veolia gère le déclenchement et les notifications.

> Les notifications d'alerte sont envoyées par Veolia directement par email et par SMS (aux coordonnées de contact renseignées dans votre compte Veolia).

> Il n'est pas possible de désactiver les notifications d'alerte par email, mais vous pouvez choisir d'activer ou non les notifications par SMS, uniquement si un seuil est renseigné.

### Visualisation des données de consommation

L'intégration Veolia permet de visualiser les données de consommation d'eau en natif dans Home Assistant. Elle re-télécharge l'historique du mois en cours depuis Veolia et met à jour la base de données Home Assistant.

> Veolia publie les données avec ~2 jours de retard : pour que chaque journée soit visualisée **à sa vraie date**, l'intégration publie des **statistiques externes datées** (`veolia:xxx_daily_consumption`, `veolia:xxx_monthly_consumption`, `veolia:xxx_index`, `veolia:xxx_cost`) au jour de relevé réel. Ce sont elles qu'il faut utiliser dans le dashboard Énergie et les cartes statistiques — pas les capteurs, qui ne changent qu'au moment de l'actualisation.

> [!IMPORTANT]
>
> **Migration statistiques (changement cassant)** : les statistiques long-terme sont désormais publiées sous les identifiants `veolia:..._daily_consumption`, `veolia:..._monthly_consumption` et `veolia:..._index` (au lieu des statistiques des entités `sensor.veolia_*`). Re-sélectionnez la source d'eau dans `Paramètres` → `Tableaux de bord` → `Énergie`, et purgez les anciennes séries via `Outils de développement` → `Statistiques` (« Corriger le problème » sur les entités listées).

#### 1. Ajout au dashboard énergie de Home Assistant

<a href=""><img src="images/dashboard_eau.png" alt="Dashboard énergie eau"></a>

Pour ajouter la consommation d'eau au dashboard énergie de Home Assistant, allez dans `Énergie` -> crayon en haut à droite -> `Eau` -> `Ajouter une consommation d'eau` -> Dans le champ `Consommation d'eau` choisissez la statistique `Veolia consommation journalière xxx` (identifiant `veolia:xxx_daily_consumption`)

<a href=""><img src="images/consommation.png" alt="Consommation d'eau"></a>

#### 2. Ajout d'une carte de consommation d'eau journalière

> [!NOTE]
>
> Le sensor `veolia_xxx_conso_journaliere` affiche la **dernière journée disponible**
> (généralement la veille), avec la date du relevé dans l'attribut `reading_date`.
> La consommation du **jour même** est dans l'attribut `today` : elle reste vide tant
> que Veolia ne l'a pas publiée.
>
> C'est une contrainte technique de Veolia, PAS UN BUG : Veolia publie les données de
> consommation avec un délai de minimum 24 h, parfois beaucoup plus selon la fréquence
> de collecte de la zone. L'intégration ne peut retourner que ce que l'API Veolia expose.
>
> Pour l'historique, utilisez une carte graphique comme décrit ci-dessous :

<a href=""><img src="images/historique.png" alt="Historique de consommation"></a>

Pour ajouter la carte de consommation d'eau journalière, sur votre dashboard, cliquez sur `Ajouter une carte` puis sélectionnez `Graphique des statistiques` et choisissez la statistique `veolia:xxx_daily_consumption`, configurez la carte comme l'exemple ci-dessous :

<a href=""><img src="images/config_carte.png" alt="Configuration de la carte"></a>

> #### **Note :** La carte Graphique des statistiques ne fonctionne qu'avec les statistiques externes `veolia:xxx_*` — les capteurs `sensor.veolia_*` n'enregistrent plus de statistiques long-terme (leurs valeurs seraient datées de l'heure d'actualisation, pas du jour de relevé réel).

La statistique `veolia:xxx_cost` (coût cumulé de l'eau en euros) s'utilise de la même façon dans une carte `Graphique des statistiques` : elle est dérivée de la consommation journalière au prix du m³ configuré dans les options de l'intégration (par défaut 3,81 €/m³ TTC). Un changement de prix ne s'applique qu'aux journées importées ensuite — l'historique déjà importé garde le prix en vigueur au moment de son import.

## Vérifier l'éligibilité de votre commune

Avant d'installer l'intégration, vous pouvez vérifier si votre commune est prise en charge en interrogeant l'API Veolia depuis votre navigateur ou avec `curl` :

```text
https://prd-ael-sirius-refcommunes.istefr.fr/communes-nationales?q=VOTRE_CODE_POSTAL
```

Dans le résultat JSON, cherchez votre commune et examinez le champ `type_commune` :

| Valeur `type_commune`         | Éligibilité                                  |
| ----------------------------- | -------------------------------------------- |
| `NON_REDIRIGE`                | ✅ Compatible — portail `eau.veolia.fr`      |
| `REDIRIGE` (hostname connu)   | ✅ Compatible — portail alternatif supporté  |
| `REDIRIGE` (hostname inconnu) | ❌ Non supporté — portail non encore intégré |
| `NON_DESSERVIE`               | ❌ Veolia ne dessert pas cette commune       |

## Portails Veolia supportés

| Hostname                                | Description                             |
| --------------------------------------- | --------------------------------------- |
| `eau.veolia.fr`                         | Veolia France (national)                |
| `eaudetm.monespace.eau.veolia.fr`       | Eau de Toulouse Métropole               |
| `atlantic-eau.monespace.eau.veolia.fr`  | Atlantic'eau (Loire-Atlantique)         |
| `valyo.monespace.eau.veolia.fr`         | Valyo (Seine-et-Marne)                  |
| `eaux-de-dinan.monespace.eau.veolia.fr` | Eaux de Dinan                           |
| `odici.monespace.eau.veolia.fr`         | Odici (Villefranche Beaujolais Saône)   |
| `sobass.monespace.eau.veolia.fr`        | SOBASS (Bassin d'Arcachon Sud)          |
| `www.ea-pm.fr`                          | Eau de Perpignan Méditerranée Métropole |

Votre portail n'est pas géré ? Voir [CONTRIBUTING.md](CONTRIBUTING.md#ajouter-un-portail)


## Portails derrière l'authentification adaptative (fork)

Sur certains portails — Eau de Toulouse Métropole notamment — Cognito répond à
une connexion par mot de passe par un challenge `SMS_MFA` dès qu'il ne reconnaît
pas le contexte de l'appelant. Sur les comptes migrés, l'attribut `phone_number`
du pool est un bouchon non vérifié (`+33600000000`) : le code n'arrive jamais et
le challenge ne peut pas aboutir. Le compte n'a pourtant aucune MFA configurée.

**Code de vérification.** Quand le code arrive — Veolia l'envoie souvent par
e-mail, dans un message signalant une « activité suspecte », même si le challenge
s'appelle `SMS_MFA` —, l'intégration le demande dans une étape « Code de
vérification » à l'ajout, à la reconfiguration ou à la ré-authentification. Il
est valable 15 minutes ; passé ce délai, l'intégration se reconnecte et Veolia en
envoie un nouveau. La connexion ainsi validée fournit un jeton de rafraîchissement,
enregistré à côté du mot de passe : l'intégration renouvelle son accès par ce jeton
et ne repasse par le mot de passe qu'à son expiration. Si Veolia redemande alors
un code, Home Assistant propose une ré-authentification pour le saisir.

**Jeton de rafraîchissement (si le code n'arrive jamais).** `REFRESH_TOKEN_AUTH` n'est pas un flux de connexion : Cognito ne l'évalue pas au
risque. Un jeton obtenu depuis un contexte déjà connu authentifie donc depuis
n'importe quelle adresse.

**Procédure :** lancez `scripts/get-refresh-token.sh` depuis un poste habituel,
puis choisissez « Jeton de rafraîchissement » à l'ajout de l'intégration, ou via
Reconfigurer sur une entrée existante.

Le score de risque de Cognito se réchauffe : une adresse qui présente des jetons
valides finit par être acceptée, et le mode identifiant/mot de passe redevient
utilisable. Le jeton, plafonné à une heure sur ce pool et sans rotation, est
l'outil d'amorçage à froid — pas le régime permanent.

Comptez une heure de service, une seule : le jeton d'accès et le jeton de
rafraîchissement sont émis en même temps et expirent ensemble, donc aucun
renouvellement ne peut aboutir. Passée cette heure, l'intégration demande une
ré-authentification ; revenez alors à l'identifiant et au mot de passe par
Reconfigurer, l'adresse étant désormais connue de Cognito.

## Installation

### Via [HACS](https://hacs.xyz/) (recommandé)

**Cliquez ici :**

[![Open your Home Assistant instance and open the repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg?style=flat-square)](https://my.home-assistant.io/redirect/hacs_repository/?owner=foXaCe&repository=homeassistant_veolia&category=integration)

**ou suivez ces étapes :**

1. Ouvrez HACS (Home Assistant Community Store)
2. Cliquez sur les trois points en haut à droite
3. Cliquez sur `Dépôts personnalisés`
4. Dans le champ `Dépôt` entrez https://github.com/foXaCe/homeassistant_veolia/
5. Dans le champ `Type` sélectionnez `Intégration`
6. Cliquez sur `Ajouter`
7. Recherchez `Veolia` dans la liste des intégrations
8. Installez l'intégration
9. Redémarrez Home Assistant
10. Ouvrez Paramètres -> Intégrations -> Ajouter une intégration -> recherchez `Veolia`
11. Suivez les instructions pour configurer l'intégration

### Manuellement

1. Copiez le dossier `custom_components/veolia` dans le dossier `custom_components` de votre configuration Home Assistant.
2. Redémarrez Home Assistant
3. Ouvrez Paramètres -> Intégrations -> Ajouter une intégration -> recherchez `Veolia`
4. Suivez les instructions pour configurer l'intégration

## Exemples d'automatisations

Notification de surconsommation, mode logement vide pendant les vacances,
seuils saisonniers, rappel de prélèvement : voir
[docs/automations.md](docs/automations.md).

## Bug et demande de fonctionnalités

- [Ouvrir une issue](https://github.com/foXaCe/homeassistant_veolia/issues)

## API Veolia

Cette intégration utilise le client API Python [veolia-api-foxace](https://github.com/foXaCe/veolia-api) (fork de [veolia-api](https://github.com/Jezza34000/veolia-api)).

## Contribuer

Voir [CONTRIBUTING.md](CONTRIBUTING.md).

## Credits

- [@Jezza34000](https://github.com/Jezza34000) — auteur original de cette intégration et du client [veolia-api](https://github.com/Jezza34000/veolia-api).
- [@Ludeeus](https://github.com/ludeeus) — le modèle de code de cette intégration a principalement été tiré de son blueprint.

## License

[MIT](LICENSE)

<!-- Badges links -->

[releases-shield]: https://img.shields.io/github/v/release/foXaCe/homeassistant_veolia.svg?style=for-the-badge
[releases]: https://github.com/foXaCe/homeassistant_veolia/releases
[hacsbadge]: https://img.shields.io/badge/HACS-Custom-orange.svg?style=for-the-badge
[hacs]: https://hacs.xyz
[ci-shield]: https://img.shields.io/github/actions/workflow/status/foXaCe/homeassistant_veolia/ci.yml?branch=main&style=for-the-badge&label=CI
[ci]: https://github.com/foXaCe/homeassistant_veolia/actions/workflows/ci.yml
[hassfest-shield]: https://img.shields.io/github/actions/workflow/status/foXaCe/homeassistant_veolia/hassfest.yml?branch=main&style=for-the-badge&label=hassfest
[hassfest]: https://github.com/foXaCe/homeassistant_veolia/actions/workflows/hassfest.yml
[license-shield]: https://img.shields.io/github/license/foXaCe/homeassistant_veolia.svg?style=for-the-badge
[maintainer-shield]: https://img.shields.io/badge/maintainer-%40foXaCe-blue.svg?style=for-the-badge
[maintainer]: https://github.com/foXaCe
