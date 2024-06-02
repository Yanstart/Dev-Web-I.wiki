### Questionnaire de Révision pour les Bases de Données

#### 1. Dépendance Fonctionnelle (DF)
**Définition** : 
- Une dépendance fonctionnelle (DF) existe entre deux ensembles d'attributs dans une relation si pour chaque valeur d'un ensemble d'attributs, il existe exactement une valeur d'un autre ensemble d'attributs.

**Exemple** : 
- Dans une table `EMPLOYE(NSS, NOM, ADRESSE)`, le `NSS` détermine le `NOM` et `ADRESSE`. C'est-à-dire, pour chaque NSS unique, il y a un nom et une adresse unique.

**Conséquences** : 
- Si la DF est mal gérée, elle peut entraîner des redondances et des anomalies de mise à jour (insertion, suppression, modification).

#### 2. Indépendance Physique et Logique
**Définition** : 
- L'indépendance entre la couche physique et la couche logique signifie que les modifications apportées à la manière dont les données sont stockées physiquement n'affectent pas la manière dont les données sont accessibles ou logiquement structurées.

**Exemple** : 
- Une base de données peut passer d'un stockage sur disque à un stockage en mémoire sans que les applications utilisant cette base n'aient besoin de modifications.

**Conséquences** : 
- Permet une flexibilité accrue dans la gestion de l'infrastructure sans perturber les applications et les utilisateurs.

#### 3. Contrainte d’Intégrité Référentielle
**Définition** : 
- Une contrainte d'intégrité référentielle assure que les valeurs des clés étrangères d'une table correspondent à des valeurs de clé primaire d'une autre table, maintenant ainsi la cohérence des relations entre les tables.

**Exemple** : 
- Dans une table `COMMANDE(ID_COMMANDE, NSS_EMPLOYE)`, `NSS_EMPLOYE` doit correspondre à une valeur `NSS` existante dans la table `EMPLOYE`.

**Conséquences** : 
- Préserve l'intégrité des données en empêchant l'existence de références invalides et maintient la cohérence des relations entre les tables.

#### 4. Index
**Définition** : 
- Un index est une structure de données qui améliore la vitesse d'accès aux lignes dans une table. Il est similaire à l'index d'un livre, facilitant les recherches rapides.

**Exemple** : 
- Un index sur la colonne `NOM` de la table `EMPLOYE` permet des recherches rapides par nom.

**Conséquences** : 
- Améliore les performances des requêtes SELECT, mais peut ralentir les opérations INSERT, UPDATE et DELETE en raison des mises à jour supplémentaires nécessaires pour l'index.

#### 5. Espace de Stockage
**Définition** : 
- Un espace de stockage est une zone réservée sur le disque pour stocker les données d'une table ou d'une base de données.

**Exemple** : 
- La commande `CREATE TABLE CLIENT IN CLI_PRO_DAT` indique que la table CLIENT sera stockée dans l'espace de stockage `CLI_PRO_DAT`.

**Avantages** : 
1. Meilleure gestion de l'espace disque
2. Performances améliorées pour les opérations de lecture/écriture
3. Possibilité de répartir les données sur plusieurs disques pour une meilleure gestion des performances et de la capacité.

#### 6. Jointure Externe Totale vs UNION
**Définition** :
- Une jointure externe totale (FULL OUTER JOIN) retourne toutes les lignes quand il y a une correspondance dans une des deux tables.
- UNION combine les résultats de deux requêtes SQL distinctes en une seule.

**Exemples** :
```sql
-- Jointure Externe Totale
SELECT * FROM TABLE1 FULL OUTER JOIN TABLE2 ON TABLE1.ID = TABLE2.ID;

-- UNION
SELECT NOM FROM TABLE1 UNION SELECT NOM FROM TABLE2;
```

**Différence** :
- Une jointure externe totale inclut les lignes correspondantes et les lignes non correspondantes des deux tables, tandis que UNION combine les résultats de deux requêtes distinctes en supprimant les doublons.

#### 7. Structure Cyclique Indirecte
**Définition** : 
- Une structure cyclique indirecte se produit lorsqu'il existe une séquence de relations qui forme une boucle indirecte.

**Exemple** : 
- `A` dépend de `B`, `B` dépend de `C`, et `C` dépend de `A`.

**DDL** :
```sql
CREATE TABLE A (
  id INT PRIMARY KEY,
  b_id INT,
  FOREIGN KEY (b_id) REFERENCES B(id)
);

CREATE TABLE B (
  id INT PRIMARY KEY,
  c_id INT,
  FOREIGN KEY (c_id) REFERENCES C(id)
);

CREATE TABLE C (
  id INT PRIMARY KEY,
  a_id INT,
  FOREIGN KEY (a_id) REFERENCES A(id)
);
```

#### 8. Formes Normales
**Définition** : 
- Les formes normales sont des étapes de la normalisation visant à structurer une base de données pour minimiser les redondances et les anomalies.

**Exemple** : 
- La 3NF élimine les dépendances transitoires.

**Importance** : 
1. Améliore l'intégrité et la cohérence des données
2. Réduit les anomalies de mise à jour

#### 9. Anomalies de Mise à Jour
**Définition** : 
- Les anomalies de mise à jour sont des incohérences qui peuvent survenir lors des opérations d'insertion, de mise à jour ou de suppression.

**Exemple** : 
- Si une donnée redondante est mise à jour dans une seule ligne, les autres lignes restent incorrectes.

**Conséquences** : 
1. Conduit à des données incohérentes
2. Peut entraîner des erreurs

#### 10. Clé Primaire vs Clé Étrangère
**Définition** : 
- Une clé primaire identifie de manière unique chaque enregistrement d'une table, tandis qu'une clé étrangère établit une relation avec une clé primaire d'une autre table.

**Exemple** : 
- `NSS` dans `EMPLOYE` est une clé primaire, `NSS_EMPLOYE` dans `COMMANDE` est une clé étrangère.

**Importance** : 
1. Assure l'unicité des enregistrements
2. Maintient l'intégrité référentielle entre les tables

#### 11. Contrainte CHECK
**Définition** : 
- La contrainte CHECK impose des conditions à respecter pour les valeurs d'une colonne.

**Exemple** : 
```sql
CREATE TABLE EMPLOYE (
  SALAIRE DECIMAL(10, 2),
  CHECK (SALAIRE >= 0)
);
```

**Importance** : 
- Assure la validité des données selon des règles métier spécifiques.

#### 12. Vues (Views)
**Définition** : 
- Une vue est une table virtuelle basée sur le résultat d'une requête SQL.

**Exemple** : 
```sql
CREATE VIEW Vue_Employes_Salaires AS
SELECT NOM, SALAIRE FROM EMPLOYE;
```

**Avantages** : 
1. Simplifie les requêtes complexes
2. Offre une couche de sécurité
3. Permet de présenter les données de manière personnalisée

#### 13. Transactions et ACID
**Définition** : 
- Une transaction est une séquence d'opérations réalisée comme une unité de travail. Les propriétés ACID garantissent la fiabilité des transactions.

**Exemple** : 
```sql
BEGIN TRANSACTION;
UPDATE COMPTE SET SOLDE = SOLDE - 100 WHERE ID_COMPTE = 1;
UPDATE COMPTE SET SOLDE = SOLDE + 100 WHERE ID_COMPTE = 2;
COMMIT;
```

**Importance** : 
1. Assure la cohérence des données
2. Garantit l'isolation des opérations
3. Maintient la durabilité des transactions

#### 14. Trigger (Déclencheur)
**Définition** : 
- Un trigger est une procédure stockée qui s'exécute automatiquement en réponse à certains événements sur une table.

**Exemple** : 
```sql
CREATE TRIGGER MiseAJourStock
AFTER INSERT ON COMMANDE
FOR EACH ROW
BEGIN
  UPDATE PRODUIT SET STOCK = STOCK - :NEW.QUANTITE
  WHERE ID_PRODUIT = :NEW.ID_PRODUIT;
END;
```

**Utilité** : 
1. Automatise les actions en réponse à des événements
2. Assure l'intégrité des données

#### 15. Schéma Entité-Association (EA)
**Définition** : 
- Le modèle entité-association est une méthode de modélisation des données utilisant des entités et des relations pour représenter les données et leurs interactions.

**Transformation** : 
- Les entités deviennent des tables, les attributs deviennent des colonnes, et les relations deviennent des clés étrangères.

**Exemple** : 
- Entité `EMPLOYE` avec attributs `NOM`, `ADRESSE` devient la table `EMPLOYE(NOM, ADRESSE)`.

#### 16. Jointure Interne vs Jointure Externe
**Définition** : 
- Une jointure interne (INNER JOIN) ne retourne que les lignes avec des correspondances dans les deux tables, tandis qu'une jointure externe (OUTER JOIN) retourne aussi les lignes sans correspondance.

**Exemple**

 : 
```sql
-- Jointure interne
SELECT * FROM EMPLOYE INNER JOIN DEPARTEMENT ON EMPLOYE.DEP_ID = DEPARTEMENT.ID;

-- Jointure externe
SELECT * FROM EMPLOYE LEFT OUTER JOIN DEPARTEMENT ON EMPLOYE.DEP_ID = DEPARTEMENT.ID;
```

**Différence** : 
1. INNER JOIN exclut les lignes non correspondantes
2. OUTER JOIN inclut les lignes non correspondantes

#### 17. Dépendances Multivaluées
**Définition** : 
- Une dépendance multivaluée existe quand un attribut multivalué dépend d'un autre attribut.

**Exemple** : 
- Dans une table `EMPLOYE`, un employé peut avoir plusieurs compétences.

**Normalisation** : 
- Créer une table séparée pour les compétences.
```sql
CREATE TABLE EMPLOYE_COMPETENCE (
  EMP_ID INT,
  COMPETENCE VARCHAR(50),
  PRIMARY KEY (EMP_ID, COMPETENCE)
);
```

#### 18. Index Clustered vs Non-Clustered
**Définition** : 
- Un index clustered détermine l'ordre physique des données dans une table, tandis qu'un index non-clustered est une structure distincte pointant vers les données.

**Exemple** : 
```sql
-- Index clustered
CREATE CLUSTERED INDEX idx_emp_id ON EMPLOYE(ID);

-- Index non-clustered
CREATE INDEX idx_emp_nom ON EMPLOYE(NOM);
```

**Utilisation** : 
1. Clustered pour les colonnes fréquemment triées
2. Non-clustered pour les recherches rapides

#### 19. Dépendance Transitive
**Définition** : 
- Une dépendance transitive existe quand un attribut dépend indirectement d'une clé primaire via un autre attribut.

**Exemple** : 
- `A → B → C` où `A` détermine `B` et `B` détermine `C`.

**Effet sur Normalisation** : 
- Nécessite la décomposition en tables plus petites pour éliminer la dépendance transitive.

#### 20. Entités Faibles
**Définition** : 
- Une entité faible ne possède pas de clé primaire propre et dépend d'une entité forte.

**Exemple** : 
- Une `FACTURE` dépendant d'un `CLIENT`.

**Utilisation** : 
- Maintient les relations et l'intégrité des données lorsque des entités n'ont pas d'identifiant unique.

#### 21. Cardinalité des Associations
**Définition** : 
- La cardinalité spécifie le nombre de relations possibles entre les entités.

**Exemple** : 
- One-to-One : Un employé a un passeport.
- One-to-Many : Un département a plusieurs employés.
- Many-to-Many : Les étudiants suivent plusieurs cours.

**Effet** : 
- Détermine la structure des tables et l'utilisation des clés étrangères.

#### 22. Requêtes SQL Avancées
**Exemple** : 
```sql
-- Trouver les employés avec le salaire le plus élevé dans chaque département
SELECT DEPARTEMENT_ID, EMPLOYE_ID, SALAIRE
FROM EMPLOYES E
WHERE SALAIRE = (
  SELECT MAX(SALAIRE)
  FROM EMPLOYES
  WHERE DEPARTEMENT_ID = E.DEPARTEMENT_ID
);
```

**Utilisation** : 
- Combine des sous-requêtes et des fonctions d'agrégation pour répondre à des questions métier complexes.
