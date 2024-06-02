À l’aide du langage entité-association, on vous demande de modéliser conceptuellement la base de données nécessaire à l’implémentation d’un système d’information respectant le domaine d’application suivant.
Une importante entreprise de la région namuroise, répartie en plusieurs unités d’établissements, toutes implantées géographiquement sur des communes différentes, dispose d'un comité des évènements (CE) avec un service (petite-)enfance qui gère, entre autre, les cadeaux de Saint-Nicolas ainsi que stages dans des centres de vacances qui sont destinés aux enfants du personnel de l’entreprise.

Le processus de gestion des cadeaux de Saint-Nicolas comporte les étapes suivantes.
1.	Le CE sélectionne en cours d'année un certain nombre de jouets ou cadeaux divers, auprès de plusieurs fournisseurs, et édite un catalogue qui est mis à disposition des salariés.
2.	Quelques mois avant Saint-Nicolas, le CE expédie à chaque parent salarié de l'entreprise un bulletin de réservation pour chacun des enfants. Ce bulletin de réservation est renvoyé par un des parents au CE avec le choix du cadeau. Après réception de toutes les réponses, le CE effectue les commandes aux fournisseurs. Il établit également un chiffrage prévisionnel du coût de ces cadeaux.
3.	Quelques jours avant Saint-Nicolas, les cadeaux sont répartis, pour la distribution, dans les différentes permanences du CE au sein de chaque unité d’établissement. Le salarié se rend alors dans la permanence de son établissement pour prendre possession des cadeaux choisis, avec ou sans son enfant.
Il faut souligner que certains couples sont tous deux salariés dans l'entreprise, auquel cas l'enfant ne reçoit qu'un seul cadeau, au titre d'un des deux parents. Toutefois, il est utile d'identifier les couples dans le système d’information pour faciliter la distribution des cadeaux le moment venu.

En ce qui concerne la gestion du centre de vacances pour enfants, il faut permettre de supporter avec le système d’information la réalisation des tâches suivantes. Au printemps, le CE édite un bulletin de réservation qui est envoyé aux parents. Le bulletin de réservation est renvoyé au CE avec le choix du mois et du lieu de vacances (mer, montagne ou campagne), qui sont codifiés (‘MER’, ‘MON’, ‘CAM’). Chaque enfant a théoriquement droit à un séjour. Le CE, qui dispose de plusieurs centres de vacances, effectue ensuite la répartition des enfants en fonction du choix du lieu et du mois ainsi que de la tranche d'âge de l'enfant.
La réservation définitive est renvoyée aux parents avec la facturation du séjour, calculée en fonction du tarif du centre choisi et de la tranche d'imposition des parents qui détermine éventuellement un abattement. Il est important de savoir que le paiement est réalisé grâce à une communication structurée. Il faut aussi souligner que le tarif est de 50% à partir du 3e enfant d’une même famille.





### Modélisation EA de la Base de Données

Pour modéliser conceptuellement la base de données décrite dans le scénario donné, nous allons identifier les entités, les associations, les attributs et les cardinalités. Nous allons utiliser le langage Entité-Association (EA) pour représenter la structure de la base de données.

#### 1. Identification des Entités et des Attributs

**Entités Principales :**
1. **Entreprise**
   - Nom_Entreprise

2. **Unité_Établissement**
   - ID_Unité
   - Nom_Unité
   - Commune

3. **Salarié**
   - ID_Salarié
   - Nom
   - Prénom
   - Adresse
   - Téléphone

4. **Enfant**
   - ID_Enfant
   - Nom
   - Prénom
   - Date_Naissance

5. **Couple**
   - ID_Couple
   - Salarié1
   - Salarié2

6. **Fournisseur**
   - ID_Fournisseur
   - Nom
   - Adresse
   - Téléphone

7. **Cadeau**
   - ID_Cadeau
   - Nom
   - Description
   - Prix
   - ID_Fournisseur (clé étrangère vers Fournisseur)

8. **Bulletin_Reservation**
   - ID_Bulletin
   - ID_Salarié (clé étrangère vers Salarié)
   - Date_Envoi
   - Date_Retour

9. **Choix_Cadeau**
   - ID_Choix
   - ID_Bulletin (clé étrangère vers Bulletin_Reservation)
   - ID_Enfant (clé étrangère vers Enfant)
   - ID_Cadeau (clé étrangère vers Cadeau)

10. **Centre_Vacances**
    - ID_Centre
    - Nom
    - Lieu
    - Tarif

11. **Reservation_Vacances**
    - ID_Reservation
    - ID_Centre (clé étrangère vers Centre_Vacances)
    - ID_Enfant (clé étrangère vers Enfant)
    - Mois
    - Tranche_Imposition
    - Abattement
    - Communication_Structurée

#### 2. Associations et Cardinalités

1. **Association ENTREPRISE-UNITE_ÉTABLISSEMENT**
   - Une entreprise possède plusieurs unités d'établissement.
   - Cardinalité : 1:N (Une entreprise - Plusieurs unités d'établissement)

2. **Association UNITE_ÉTABLISSEMENT-SALARIE**
   - Une unité d'établissement a plusieurs salariés.
   - Cardinalité : 1:N (Une unité d'établissement - Plusieurs salariés)

3. **Association SALARIE-ENFANT**
   - Un salarié peut avoir plusieurs enfants.
   - Cardinalité : 1:N (Un salarié - Plusieurs enfants)

4. **Association COUPLE-SALARIE**
   - Un couple est formé de deux salariés.
   - Cardinalité : 1:2 (Un couple - Deux salariés)

5. **Association CADEAU-FOURNISSEUR**
   - Un fournisseur peut fournir plusieurs cadeaux.
   - Cardinalité : 1:N (Un fournisseur - Plusieurs cadeaux)

6. **Association BULLETIN_RESERVATION-SALARIE**
   - Un salarié reçoit un bulletin de réservation.
   - Cardinalité : 1:N (Un salarié - Plusieurs bulletins de réservation)

7. **Association CHOIX_CADEAU-BULLETIN_RESERVATION**
   - Un bulletin de réservation peut avoir plusieurs choix de cadeaux pour différents enfants.
   - Cardinalité : 1:N (Un bulletin de réservation - Plusieurs choix de cadeaux)

8. **Association CHOIX_CADEAU-CADEAU**
   - Un choix de cadeau correspond à un cadeau sélectionné.
   - Cardinalité : N:1 (Plusieurs choix de cadeaux - Un cadeau)

9. **Association CENTRE_VACANCES-RESERVATION_VACANCES**
   - Un centre de vacances peut avoir plusieurs réservations.
   - Cardinalité : 1:N (Un centre de vacances - Plusieurs réservations)

10. **Association RESERVATION_VACANCES-ENFANT**
    - Un enfant peut avoir plusieurs réservations de vacances.
    - Cardinalité : 1:N (Un enfant - Plusieurs réservations de vacances)

#### 3. Diagramme Entité-Association (EA)

Voici la représentation graphique du modèle entité-association pour la base de données :

1. **Entreprise** (1)-----(N) **Unité_Établissement**
2. **Unité_Établissement** (1)-----(N) **Salarié**
3. **Salarié** (1)-----(N) **Enfant**
4. **Salarié** (2)-----(1) **Couple**
5. **Fournisseur** (1)-----(N) **Cadeau**
6. **Salarié** (1)-----(N) **Bulletin_Reservation**
7. **Bulletin_Reservation** (1)-----(N) **Choix_Cadeau**
8. **Choix_Cadeau** (N)-----(1) **Cadeau**
9. **Centre_Vacances** (1)-----(N) **Reservation_Vacances**
10. **Enfant** (1)-----(N) **Reservation_Vacances**

#### 4. Diagramme EA Illustré

```plaintext
[Entreprise] --1--<Possède>--N-- [Unité_Établissement]
[Unité_Établissement] --1--<Emploie>--N-- [Salarié]
[Salarié] --1--<Parent_de>--N-- [Enfant]
[Salarié] --2--<Partenaire_de>--1-- [Couple]
[Fournisseur] --1--<Fournit>--N-- [Cadeau]
[Salarié] --1--<Reçoit>--N-- [Bulletin_Reservation]
[Bulletin_Reservation] --1--<Contient>--N-- [Choix_Cadeau]
[Choix_Cadeau] --N--<Sélectionne>--1-- [Cadeau]
[Centre_Vacances] --1--<A>--N-- [Reservation_Vacances]
[Enfant] --1--<Participe>--N-- [Reservation_Vacances]
```

### Explication du Modèle EA

- **Entreprise** et **Unité_Établissement** : L'entreprise est répartie en plusieurs unités géographiquement distinctes. Chaque unité est identifiée par son nom et sa commune.
- **Salarié** et **Enfant** : Les salariés de l'entreprise peuvent avoir des enfants qui sont éligibles aux cadeaux de Saint-Nicolas et aux stages dans les centres de vacances.
- **Couple** : Il est important de modéliser les couples salariés pour éviter la duplication des cadeaux pour leurs enfants.
- **Fournisseur** et **Cadeau** : Les fournisseurs fournissent des cadeaux, qui sont listés dans un catalogue pour le choix des salariés.
- **Bulletin_Reservation** et **Choix_Cadeau** : Chaque salarié reçoit un bulletin de réservation pour chaque enfant, où ils peuvent sélectionner des cadeaux.
- **Centre_Vacances** et **Reservation_Vacances** : Le CE gère plusieurs centres de vacances et les enfants peuvent être inscrits pour des séjours selon leurs préférences et leur tranche d'âge.
