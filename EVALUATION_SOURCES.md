# Évaluation des sources du flux d'avis

Binôme : …

## Vue d'ensemble

| | VoyaNote | StayScore | Questionnaires |
|---|---|---|---|
| Nombre d'enregistrements | 41 | 31 | 57 au total (25 hôtel 1 + 32 hôtel 2) |
| Format et structure | JSON : liste de 41 objets avec champs imbriqués (`rating`, `author`, `content`) | JSON Lines : 31 objets, un avis par ligne | JSON : deux fichiers, chacun contenant un tableau `reponses` (25 et 32 réponses) |
| Échelle de note | Entier de 0 à 5 ; champ `rating.overall`, échelle dans `rating.scale = 5` | Décimale de 0 à 10 ; champ `score` | Entiers de 1 à 5 pour accueil, chambre et propreté ; recommandation oui/non/peut-être |
| Format de date | ISO 8601 UTC : champ `published` | `JJ/MM/AAAA` : champ `date` | ISO `AAAA-MM-JJ` : champ `date_depart` |
| Lien avec une réservation (présence, format) | Champ `booking_ref` : 21 valeurs présentes dont 18 non vides ; formats mixtes (`49133`, `RES-058346`, `res 41961`) | Aucun champ de référence de réservation ; références seulement parfois présentes dans le texte | Champ `n_reservation` : 57 valeurs présentes, sans doublon ni valeur manquante |
| Langues | Français : 37 ; anglais : 4 | Français : 29 ; portugais : 2 | Aucun champ de langue |
| Doublons | 4 lignes dupliquées exactement ; 4 doublons sur `review_id` | Aucun doublon exact ni doublon sur `id` | Aucun doublon exact ni doublon sur `n_reservation` |
| Incohérences relevées (nombre et exemples) | 0 date invalide, 0 note hors 0-5 ; 4 avis dupliqués, ex. `VN-300896`, `VN-556732` | 1 date invalide (`31/02/2016`) ; 1 note hors échelle (`85/10`) | 1 valeur de chambre invalide (`q_chambre = -1`) dans l'hôtel 1 ; les 57 dates sont valides |

## Contraintes d'utilisation et de confidentialité

| | VoyaNote | StayScore | Questionnaires |
|---|---|---|---|
| Usage autorisé | Analyse et amélioration des services, réponse aux clients ; pas de réutilisation commerciale ou revente | Gestion interne de la qualité et relation client ; analyse automatisée autorisée en interne | Utilisation interne pour aider le service client |
| Durée de conservation | Tant que le partenariat est actif ; avis supprimé à retirer sous 30 jours | Maximum 24 mois après publication | Maximum 24 mois |
| Champs à ne pas conserver ou à masquer | Ne pas chercher à réidentifier l'auteur ; masquer noms, coordonnées et numéros de chambre dans les textes analysés | Ne pas republier les textes hors des outils internes ; masquer données personnelles dans les textes analysés | Ne pas recopier les adresses e-mail ; rechercher le client via `n_reservation` ; masquer données personnelles dans les textes |
| Obligation de suppression | Supprimer les avis signalés comme supprimés par l'auteur dans les 30 jours | Appliquer la limite de conservation de 24 mois | Supprimer selon la politique interne de conservation de 24 mois |

## Champs utiles au service client

Pour chaque champ conservé : pourquoi il sert au besoin. Pour chaque champ écarté : pourquoi.

| Source | Champs utiles à conserver | Champs à écarter ou masquer |
|---|---|---|
| VoyaNote | `review_id` (identifiant/tracabilité), `hotel`, `rating.overall` et `rating.scale` (niveau de satisfaction), `published` (ancienneté), `lang` (langue de réponse), `booking_ref` (liaison avec une réservation), titre et texte masqués (contenu de la réclamation) | `author.pseudo` et `author.country` sauf besoin précis ; données personnelles présentes dans le texte |
| StayScore | `id` (identifiant/tracabilité), `property_code` (hôtel), `score` (niveau de satisfaction), `date` (ancienneté), `language`, `traveller_type` et texte masqué (contexte et réclamation) | `reviewer` si l'identité n'est pas nécessaire à la réclamation |
| Questionnaires | `n_reservation` (liaison principale), `date_depart`, les trois notes, `q_recommande` et commentaire masqué | `email_client` (retrouver l'adresse dans le système de réservation si nécessaire) |

## Points à remonter à Karim

* 129 avis/réponses au total : 41 VoyaNote, 31 StayScore et 57 réponses aux questionnaires.
* VoyaNote contient 4 doublons sur `review_id`.
* StayScore contient une date invalide (`31/02/2016`) et une note à `85` alors que l'échelle est 0-10.
* Les questionnaires ont 57 références de réservation valides sans doublon ; hotel 1 contient une valeur `q_chambre = -1` à rejeter.
* Les références VoyaNote sont facultatives et leur format est hétérogène ; elles ne doivent pas être considérées comme une clé fiable sans normalisation.
