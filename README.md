[Adresse Cadastre](https://apify.com/devnaz/adresse-cadastre?fpr=data)

# 🏠 Adresse Cadastre France - Géocodage + Cadastre API

**Géocodeur français automatique : convertissez n'importe quelle adresse en France en coordonnées GPS (latitude/longitude) + données cadastrales (section, parcelle, code INSEE) en une seule requête.**

Cet outil de géolocalisation utilise les APIs officielles du gouvernement français (API Adresse data.gouv.fr + IGN Cadastre) pour obtenir des données précises et fiables sur n'importe quelle adresse postale en France.

## 🎯 Cas d'usage

✅ **Géolocalisation immobilière** : Obtenir les coordonnées GPS précises d'un bien

✅ **Analyse cadastrale** : Récupérer section, parcelle, code INSEE, contenance

✅ **Applications cartographiques** : Positionner des biens sur une carte

✅ **Études de marché** : Enrichir vos données adresses avec info géographiques et cadastrales

## 📥 Input

```
{
  "adresse": "10 Rue de Rivoli, 75001 Paris"
}
```

**Champs :**

- `adresse` (requis) : Adresse française complète

## 📤 Output

```
{
  "adresse_entree": "10 Rue de Rivoli, 75001 Paris",
  "adresse_formatee": "Rue de Rivoli 75001 Paris",
  "latitude": 48.862527,
  "longitude": 2.335861,
  "ville": "Paris",
  "code_postal": "75001",
  "departement": "75",
  "score": 0.7887,
  "cadastre": {
    "code_insee": "75056",
    "commune": "Paris",
    "section": "AH",
    "feuille": 1,
    "code_dep": "75",
    "code_com": "056",
    "code_arr": "101",
    "com_abs": "000",
    "echelle": "500",
    "edition": 1
  }
}
```

**Données GPS (toujours présentes) :**

- `latitude`, `longitude` : Coordonnées GPS précises
- `adresse_formatee` : Adresse normalisée par l'API gouvernementale
- `ville`, `code_postal`, `departement` : Localisation administrative
- `score` : Score de confiance du géocodage (0-1)

**Données cadastrales (si disponibles) :**

- `code_insee` : Code INSEE de la commune (ex: 75056 = Paris)
- `commune` : Nom de la commune
- `section` : Section cadastrale (ex: AH)
- `feuille` : Numéro de feuille cadastrale
- `code_dep` : Code département (2 chiffres)
- `code_com` : Code commune (3 chiffres)
- `code_arr` : Code arrondissement (3 chiffres, pour Paris/Lyon/Marseille)
- `com_abs` : Code commune absorbée
- `echelle` : Échelle de la carte cadastrale (ex: "500" = 1:500)
- `edition` : Numéro d'édition de la feuille cadastrale
- Si `cadastre: null` → aucune section trouvée (limitation API IGN)

## ⚠️ Limitations

- **Couverture cadastrale** : L'API IGN ne couvre pas toutes les parcelles françaises
- **Zones publiques** : Places, rues, parcs n'ont pas de données cadastrales
- **Paris intra-muros** : Couverture cadastrale limitée dans certains arrondissements
- **Résultat partiel** : Si le cadastre échoue, vous obtenez quand même les données GPS

## 🚀 Performance

- **Rapidité** : ~2-3 secondes par adresse
- **Fiabilité** : 99%+ pour le géocodage, variable pour le cadastre

## 🔒 Proxy

Le proxy Apify est optionnel et généralement non nécessaire (APIs gouvernementales ouvertes).

## 🔗 Actors complémentaires

Enrichissez vos analyses immobilières :

- **[geocodeur-france](https://apify.com/devnaz/geocodeur-france)** → Géocodage adresse simple (si cadastre non nécessaire)
- **[cadastre-france](https://apify.com/devnaz/cadastre-france)** → GPS vers cadastre uniquement
- **[dvf-historique](https://apify.com/devnaz/dvf-historique)** → Historique transactions immobilières
- **[comparateur-immo](https://apify.com/devnaz/comparateur-immo)** → Comparer prix m² entre communes
- **[france-property-estimator](https://apify.com/devnaz/france-property-estimator)** → Estimer prix d'un bien

## 🔍 Mots-clés

Géocodage France, API cadastre France, adresse GPS France, géocodeur français, coordonnées GPS adresse, API adresse France, data.gouv.fr, IGN cadastre, code INSEE, géolocalisation France, convertir adresse GPS, parcelle cadastrale, section cadastrale, API gouvernement français, latitude longitude France, scraper adresse France, geocoding API France, French address geocoding, cadastral data France

---

**🇫🇷 Fait avec ❤️ pour la communauté française**