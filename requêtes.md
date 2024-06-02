### Cours SQL avec Hacks et Tips

#### Introduction au SQL
SQL (Structured Query Language) est le langage standard utilisé pour interagir avec les bases de données relationnelles. Ce cours se concentrera sur les requêtes SQL, y compris les commandes SELECT, FROM, WHERE, GROUP BY, HAVING, les fonctions d'agrégation et les sous-requêtes, avec des hacks et tips pour optimiser vos requêtes.

#### 1. Création et Insertion de Données

##### 1.1 Création de Table
Pour créer une table, utilisez la commande `CREATE TABLE`.

```sql
CREATE TABLE Employe (
    ID INT PRIMARY KEY,
    Nom VARCHAR(50),
    Prenom VARCHAR(50),
    Salaire DECIMAL(10, 2),
    DepartementID INT
);
```

##### 1.2 Insertion de Données
Pour insérer des données dans une table, utilisez la commande `INSERT INTO`.

```sql
INSERT INTO Employe (ID, Nom, Prenom, Salaire, DepartementID)
VALUES (1, 'Dupont', 'Jean', 3000.00, 1);
INSERT INTO Employe (ID, Nom, Prenom, Salaire, DepartementID)
VALUES (2, 'Martin', 'Paul', 3200.00, 1);
```

#### 2. Sélection des Données

##### 2.1 SELECT et FROM
La commande `SELECT` est utilisée pour lire ou récupérer des données dans une table.

```sql
SELECT * FROM Employe;  -- Sélectionner toutes les colonnes de la table Employe
SELECT Nom, Prenom FROM Employe;  -- Sélectionner uniquement les colonnes Nom et Prenom
```

**Hack** : Utilisez `SELECT *` avec parcimonie. Privilégiez les colonnes spécifiques pour des raisons de performance et de clarté.

#### 3. Filtrage des Données

##### 3.1 WHERE
La clause `WHERE` est utilisée pour filtrer les enregistrements.

```sql
SELECT * FROM Employe WHERE Salaire > 3000;  -- Sélectionner les employés dont le salaire est supérieur à 3000
SELECT Nom, Prenom FROM Employe WHERE DepartementID = 1;  -- Sélectionner les employés du département 1
```

**Hack** : Pour les comparaisons de texte, utilisez `LIKE` avec des jokers (`%`).

```sql
SELECT * FROM Employe WHERE Nom LIKE 'Du%';  -- Sélectionner les employés dont le nom commence par 'Du'
```

**Tip** : Utilisez des index sur les colonnes fréquemment utilisées dans les clauses WHERE pour améliorer les performances.

#### 4. Tri des Données

##### 4.1 ORDER BY
La clause `ORDER BY` est utilisée pour trier les résultats.

```sql
SELECT * FROM Employe ORDER BY Salaire DESC;  -- Trier les employés par salaire décroissant
SELECT Nom, Prenom FROM Employe ORDER BY Nom ASC;  -- Trier les employés par nom croissant
```

**Hack** : Pour des tris multiples, utilisez plusieurs colonnes dans `ORDER BY`.

```sql
SELECT * FROM Employe ORDER BY DepartementID, Salaire DESC;  -- Trier par département puis par salaire décroissant
```

#### 5. Agrégation des Données

##### 5.1 Fonctions d'Agrégation
Les fonctions d'agrégation permettent de réaliser des calculs sur les données.

```sql
SELECT COUNT(*) FROM Employe;  -- Compter le nombre total d'employés
SELECT AVG(Salaire) FROM Employe;  -- Calculer le salaire moyen des employés
SELECT MAX(Salaire) FROM Employe;  -- Trouver le salaire maximum
SELECT MIN(Salaire) FROM Employe;  -- Trouver le salaire minimum
SELECT SUM(Salaire) FROM Employe;  -- Calculer le total des salaires
```

**Hack** : Utilisez les fonctions d'agrégation avec `DISTINCT` pour éliminer les doublons.

```sql
SELECT COUNT(DISTINCT DepartementID) FROM Employe;  -- Compter le nombre de départements uniques
```

#### 6. Regroupement des Données

##### 6.1 GROUP BY
La clause `GROUP BY` est utilisée pour regrouper les lignes ayant des valeurs communes.

```sql
SELECT DepartementID, COUNT(*) FROM Employe GROUP BY DepartementID;  -- Compter le nombre d'employés par département
SELECT DepartementID, AVG(Salaire) FROM Employe GROUP BY DepartementID;  -- Calculer le salaire moyen par département
```

**Tip** : Chaque colonne dans `SELECT` qui n'est pas dans une fonction d'agrégation doit être dans `GROUP BY`.

##### 6.2 HAVING
La clause `HAVING` est utilisée pour filtrer les groupes après avoir appliqué les fonctions d'agrégation.

```sql
SELECT DepartementID, AVG(Salaire) FROM Employe GROUP BY DepartementID HAVING AVG(Salaire) > 3000;  -- Sélectionner les départements où le salaire moyen est supérieur à 3000
```

**Hack** : Utilisez `HAVING` pour filtrer sur les résultats des agrégations.

#### 7. Sous-Requêtes

##### 7.1 Sous-Requête Simple
Une sous-requête est une requête imbriquée à l'intérieur d'une autre requête.

```sql
SELECT Nom, Prenom FROM Employe WHERE Salaire > (SELECT AVG(Salaire) FROM Employe);  -- Sélectionner les employés dont le salaire est supérieur au salaire moyen
```

##### 7.2 Sous-Requête avec IN
La clause `IN` permet de spécifier plusieurs valeurs dans une clause `WHERE`.

```sql
SELECT Nom, Prenom FROM Employe WHERE DepartementID IN (SELECT ID FROM Departement WHERE Nom = 'Informatique');
```

**Tip** : Utilisez des sous-requêtes pour éviter les jointures complexes.

#### 8. Exemples de Requêtes Complexes

##### 8.1 Combinaison de GROUP BY, HAVING et ORDER BY
```sql
SELECT DepartementID, COUNT(*) AS NombreEmployes, AVG(Salaire) AS SalaireMoyen
FROM Employe
GROUP BY DepartementID
HAVING AVG(Salaire) > 3000
ORDER BY SalaireMoyen DESC;
```

##### 8.2 Utilisation de Fonctions d'Agrégation avec Conditions
```sql
SELECT DepartementID, SUM(Salaire) AS TotalSalaries
FROM Employe
WHERE Salaire > 2500
GROUP BY DepartementID
ORDER BY TotalSalaries DESC;
```

**Hack** : Pour des requêtes plus lisibles, utilisez des alias pour les tables et les colonnes.

```sql
SELECT e.Nom, e.Prenom, d.Nom AS Departement
FROM Employe e
JOIN Departement d ON e.DepartementID = d.ID;
```

#### Conclusion
Avec ces commandes de base et avancées, vous serez capable d'écrire des requêtes SQL efficaces pour manipuler et analyser les données dans une base de données relationnelle. Pratiquez ces requêtes régulièrement et utilisez ces hacks et tips pour optimiser vos requêtes et améliorer votre maîtrise du SQL.