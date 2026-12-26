# Requêtes d'extraction

Pour chaque requête : le besoin du service client, la requête exacte (MongoDB ou SQL), le résultat attendu sur le jeu actuel, et ce qu'il faut adapter pour la relancer.

## 1. Avis publiés dans une période

- Besoin : retrouver les avis reçus entre deux dates, du plus ancien au plus récent, pour préparer un suivi ou un bilan.
- Base et collection : MongoDB, base `escale`, collection `avis_normalises`.
- Requête :

```python
from datetime import datetime

debut = datetime(2016, 10, 1)
fin = datetime(2017, 1, 1)  # borne supérieure exclue

projection = {
    "_id": 0,
    "source": 1,
    "source_id": 1,
    "hotel_id": 1,
    "date": 1,
    "note": 1,
    "echelle": 1,
    "titre": 1,
    "texte": 1,
}

resultats = list(
    collection_normalisee.find(
        {"date": {"$gte": debut, "$lt": fin}},
        projection,
    ).sort("date", 1)
)
```

- Résultat sur le jeu actuel : avec l'exemple du 1er octobre 2016 inclus au 1er janvier 2017 exclu, 21 avis sont attendus.
- Pour la relancer : remplacer `debut` et `fin` par les bornes souhaitées. Dans ce jeu, les dates sont stockées comme des `datetime` MongoDB sans fuseau. Utiliser `$lte` à la place de `$lt` si la fin doit être incluse.

## 2. Avis d'un hôtel

- Besoin : afficher les avis concernant un établissement précis.
- Base et collection : MongoDB, base `escale`, collection `avis_normalises`.
- Requête :

```python
hotel_id = 1  # 1 = Escale Atlantique Centre, 2 = Escale Atlantique Océan

resultats = list(
    collection_normalisee.find(
        {"hotel_id": hotel_id},
        {
            "_id": 0,
            "source": 1,
            "source_id": 1,
            "date": 1,
            "note": 1,
            "echelle": 1,
            "texte": 1,
            "reservation_ref": 1,
        },
    ).sort([("date", -1)])
)
```

- Résultat sur le jeu actuel : 61 avis sont normalisés pour l'hôtel 1 et 61 pour l'hôtel 2.
- Pour la relancer : changer `hotel_id` (`1` ou `2`) avant d'exécuter la requête.

## 3. Avis par note

- Besoin : isoler les avis correspondant exactement à une note normalisée ou à une tranche de satisfaction.
- Base et collection : MongoDB, base `escale`, collection `avis_normalises`.
- Requête exacte pour une note entière :

```python
note_voulue = 1.0

resultats = list(
    collection_normalisee.find(
        {"note": note_voulue},
        {
            "_id": 0,
            "source": 1,
            "source_id": 1,
            "hotel_id": 1,
            "date": 1,
            "note": 1,
            "echelle": 1,
            "texte": 1,
        },
    ).sort("date", -1)
)
```

Pour une tranche sur les notes normalisées sur 5 :

```python
resultats = list(
    collection_normalisee.find(
        {
            "echelle": 5.0,
            "note": {"$gte": 1.0, "$lte": 2.0},
        },
        {
            "_id": 0,
            "source": 1,
            "source_id": 1,
            "hotel_id": 1,
            "date": 1,
            "note": 1,
            "texte": 1,
        },
    ).sort("note", 1)
)
```

- Résultat sur le jeu actuel : les notes exactement égales à `1.0`, `2.0`, `3.0`, `4.0` et `5.0` représentent respectivement 13, 15, 16, 16 et 24 avis. Les autres `note` proviennent notamment des moyennes des questionnaires.
- Pour la relancer : remplacer `note_voulue` pour filtrer une autre note exacte. Pour une plage, remplacer les bornes `$gte`/`$lte` et garder éventuellement `echelle: 5.0` pour ne pas mélanger les évaluations sur 10.

## 4. Avis sans réponse depuis plus de 48 heures

- Besoin : prioriser les avis anciens pour lesquels aucune réponse n'a encore été enregistrée.
- Base et collection : MongoDB, base `escale`, collection `avis_normalises`.
- Requête :

```python
from datetime import datetime, timedelta

avant = datetime.now() - timedelta(hours=48)

resultats = list(
    collection_normalisee.find(
        {
            "date": {"$lt": avant},
            "$or": [
                {"reponse_at": {"$exists": False}},
                {"reponse_at": None},
                {"reponse_at": ""},
            ],
        },
        {
            "_id": 0,
            "source": 1,
            "source_id": 1,
            "hotel_id": 1,
            "date": 1,
            "note": 1,
            "echelle": 1,
            "texte": 1,
        },
    ).sort("date", 1)
)
```

- Résultat sur le jeu actuel : cette requête ne peut pas être exécutée de façon fiable avec le schéma actuel, car `avis_normalises` ne contient ni champ `reponse_at` ni champ indiquant qu'une réponse existe. Tous les avis sont donc considérés comme sans réponse uniquement après ajout explicite du statut de réponse. Les données actuelles sont principalement datées de 2016-2017, elles seraient toutes antérieures à la limite calculée à partir de la date système, mais cela ne prouve pas qu'une réponse a ou n'a pas été envoyée.
- Pour la relancer : lors de l'intégration du suivi des réponses, enregistrer `reponse_at` comme date UTC dès qu'une réponse est envoyée. Conserver `reponse_at: null` pour les avis jamais traités. La variable `avant` peut être remplacée par une date de référence fixe pour obtenir un rapport reproductible.
