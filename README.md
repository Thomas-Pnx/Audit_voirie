# Pipeline d'Audit de Voirie (Lissage GPS & Discrétisation)

Ce dossier contient l'ETL (Extract, Transform, Load) complet permettant de transformer des données brutes de terrain (photos géolocalisées par smartphone et traces GPX) en une base de données cartographique certifiée et lissée.

## Objectif
Pallier les imprécisions du matériel grand public (hallucinations 4G, perte de signal, décalages horaires) pour recréer un kilométrage physiquement exact et extrapoler l'état de la voirie de manière mathématique.

---

## Ordre d'Exécution des Scripts

Pour regénérer le livrable complet depuis les données brutes, les scripts doivent être lancés dans cet ordre strict :

1. **`MasterTraitement.py`** : Croise les dossiers photos avec les fichiers GPX. Génère le fichier Excel de synthèse.
2. **`Lissage_Geometrique_GPX.py`** : Nettoie les traces GPS aberrantes et ancre l'itinéraire sur les coordonnées EXIF des photos.
3. **`Discretisation1m.py`** : Découpe la trace GPX lissée en points espacés d'exactement 1 mètre.
4. **`CreationLivrableFinal.py`** : Intègre les points photos (avec leurs chemins relatifs) dans le GeoPackage.
5. **`StyleTrafficMap.py`** : Applique les règles de notation métier (Halos de 5m et Déductions à 150m) sur les tronçons de 1m.
6. **`Generer_Statistiques_Presentation.py`** : Calcule les métadonnées globales (km réels, pourcentages d'état de la voirie).

---

## Règles Métier

Notre algorithme applique un ensemble de règles strictes pour garantir l'intégrité de l'audit CAI (Cleanliness Assessment Index).

### 1. Le Tracé Spatial ("Lissage")
* **Bouclier Anti-Hallucination :** Si la vitesse détectée dépasse 8 km/h (impossible pour un piéton en audit), la trace est mise en quarantaine temporelle jusqu'à retrouver une cohérence spatiale.
* **Ancrage Absolu :** La position EXIF de la photo fait autorité. La trace GPX est forcée de passer par ce point.
* **Mode Survie (Branche Ad-Hoc) :** En cas de gel total du capteur GPX, l'itinéraire est reconstruit chronologiquement entre les photos.

### 2. Le Tronçonnage et la Notation
Une fois l'itinéraire discrétisé au mètre près, la notation est extrapolée :
* **Le Halo Radiant (0 à 5m) :** Toute zone dans un rayon de 5m autour d'une photo hérite de sa note CAI. Si plusieurs photos se chevauchent, la moyenne est calculée.
* **L'Hypothèse de Propreté (5 à 150m) :** Tout mètre parcouru sans signalement photographique reçoit automatiquement la note de 1 (Propre / Bon état).
* **La Rupture de Continuité (> 150m) :** Au-delà de 150m sans photo, l'algorithme considère que l'auditeur est en pause ou hors zone. Le tracé est coupé et exclu des statistiques kilométriques.