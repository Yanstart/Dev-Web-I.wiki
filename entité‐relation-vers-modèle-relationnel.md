	Transformez le schéma Entité-Association suivant en schéma relationnel. Identifiez clairement les tables, les colonnes, les types de clés et leurs relations, et les contraintes d’intégrité

![image](https://github.com/Yanstart/Dev-Web-I/assets/67079434/bae126da-6f99-4c31-af51-24bfdad0b26d)

### Transformation du Schéma Entité-Association en Schéma Relationnel

Nous allons transformer le schéma Entité-Association en un schéma relationnel. Chaque entité et association sera convertie en une table relationnelle avec les clés appropriées et les contraintes d'intégrité.

#### 1. Tables Relationnelles

1. **Personne**
   - NumNational (PRIMARY KEY)
   - Nom
   - Prenom
   - Adresse
   - TelephoneFixe (0..1)
   - GSM

2. **SalleEntrainement**
   - IdSalle (PRIMARY KEY)
   - Superficie
   - LocalisationSalle
   - NumBloc
   - NumEtage
   - NumSalle

3. **TypeSports**
   - IdSport (PRIMARY KEY)
   - DenominationSport
   - Description
   - Origine (0..N)
   - NombreJoueurs

4. **FederationSportive**
   - Adresse (PRIMARY KEY)
   - NomFederation
   - Num
   - Rue
   - CodePostal
   - Ville
   - DateCreation

5. **ClubSportif**
   - MatriculeClub (PRIMARY KEY)
   - NombreMembres
   - Ville
   - Id (MatriculeClub)

6. **Reservation**
   - NumNational (FOREIGN KEY REFERENCES Personne(NumNational))
   - IdSalle (FOREIGN KEY REFERENCES SalleEntrainement(IdSalle))
   - Heure
   - PRIMARY KEY (NumNational, IdSalle, Heure)

7. **PeutAccueillir**
   - IdSalle (FOREIGN KEY REFERENCES SalleEntrainement(IdSalle))
   - IdSport (FOREIGN KEY REFERENCES TypeSports(IdSport))
   - TempsPrepaSalle
   - PRIMARY KEY (IdSalle, IdSport)

8. **EstPratique**
   - IdSport (FOREIGN KEY REFERENCES TypeSports(IdSport))
   - MatriculeClub (FOREIGN KEY REFERENCES ClubSportif(MatriculeClub))
   - PRIMARY KEY (IdSport, MatriculeClub)

9. **EstAffilie**
   - MatriculeClub (FOREIGN KEY REFERENCES ClubSportif(MatriculeClub))
   - Adresse (FOREIGN KEY REFERENCES FederationSportive(Adresse))
   - PRIMARY KEY (MatriculeClub, Adresse)

10. **Match**
    - Id (PRIMARY KEY)
    - Date
    - Resultat (0..1)

11. **Controle**
    - NumNational (FOREIGN KEY REFERENCES Personne(NumNational))
    - MatriculeClub (FOREIGN KEY REFERENCES ClubSportif(MatriculeClub))
    - PRIMARY KEY (NumNational, MatriculeClub)

12. **Joue**
    - NumNational (FOREIGN KEY REFERENCES Personne(NumNational))
    - MatriculeClub (FOREIGN KEY REFERENCES ClubSportif(MatriculeClub))
    - DateDebut
    - DateFin (0..1)
    - PRIMARY KEY (NumNational, MatriculeClub, DateDebut)

13. **JoueDomicile**
    - IdMatch (FOREIGN KEY REFERENCES Match(Id))
    - MatriculeClub (FOREIGN KEY REFERENCES ClubSportif(MatriculeClub))
    - PRIMARY KEY (IdMatch, MatriculeClub)

14. **JoueDeplacement**
    - IdMatch (FOREIGN KEY REFERENCES Match(Id))
    - MatriculeClub (FOREIGN KEY REFERENCES ClubSportif(MatriculeClub))
    - PRIMARY KEY (IdMatch, MatriculeClub)

#### 2. Contraintes d'Intégrité

1. **Clé Primaire (PRIMARY KEY)**
   - Chaque table a une clé primaire unique identifiant de manière unique chaque enregistrement.

2. **Clé Étrangère (FOREIGN KEY)**
   - Les clés étrangères sont utilisées pour établir des relations entre les tables.

3. **Contrainte de Nullité (NOT NULL)**
   - Certains attributs ne peuvent pas avoir de valeurs nulles pour garantir l'intégrité des données.

4. **Contrainte d'Unicité (UNIQUE)**
   - Assure que certaines colonnes ou combinaisons de colonnes contiennent des valeurs uniques.

#### Schéma Relationnel

1. **Personne**
   ```sql
   CREATE TABLE Personne (
     NumNational CHAR(10) PRIMARY KEY,
     Nom VARCHAR(50),
     Prenom VARCHAR(50),
     Adresse VARCHAR(100),
     TelephoneFixe CHAR(10),
     GSM CHAR(10)
   );
   ```

2. **SalleEntrainement**
   ```sql
   CREATE TABLE SalleEntrainement (
     IdSalle INT PRIMARY KEY,
     Superficie DECIMAL(5,2),
     LocalisationSalle VARCHAR(100),
     NumBloc INT,
     NumEtage INT,
     NumSalle INT
   );
   ```

3. **TypeSports**
   ```sql
   CREATE TABLE TypeSports (
     IdSport INT PRIMARY KEY,
     DenominationSport VARCHAR(50),
     Description TEXT,
     Origine VARCHAR(50),
     NombreJoueurs INT
   );
   ```

4. **FederationSportive**
   ```sql
   CREATE TABLE FederationSportive (
     Adresse VARCHAR(100) PRIMARY KEY,
     NomFederation VARCHAR(50),
     Num INT,
     Rue VARCHAR(50),
     CodePostal INT,
     Ville VARCHAR(50),
     DateCreation DATE
   );
   ```

5. **ClubSportif**
   ```sql
   CREATE TABLE ClubSportif (
     MatriculeClub INT PRIMARY KEY,
     NombreMembres INT,
     Ville VARCHAR(50),
     Id INT
   );
   ```

6. **Reservation**
   ```sql
   CREATE TABLE Reservation (
     NumNational CHAR(10),
     IdSalle INT,
     Heure TIME,
     PRIMARY KEY (NumNational, IdSalle, Heure),
     FOREIGN KEY (NumNational) REFERENCES Personne(NumNational),
     FOREIGN KEY (IdSalle) REFERENCES SalleEntrainement(IdSalle)
   );
   ```

7. **PeutAccueillir**
   ```sql
   CREATE TABLE PeutAccueillir (
     IdSalle INT,
     IdSport INT,
     TempsPrepaSalle TIME,
     PRIMARY KEY (IdSalle, IdSport),
     FOREIGN KEY (IdSalle) REFERENCES SalleEntrainement(IdSalle),
     FOREIGN KEY (IdSport) REFERENCES TypeSports(IdSport)
   );
   ```

8. **EstPratique**
   ```sql
   CREATE TABLE EstPratique (
     IdSport INT,
     MatriculeClub INT,
     PRIMARY KEY (IdSport, MatriculeClub),
     FOREIGN KEY (IdSport) REFERENCES TypeSports(IdSport),
     FOREIGN KEY (MatriculeClub) REFERENCES ClubSportif(MatriculeClub)
   );
   ```

9. **EstAffilie**
   ```sql
   CREATE TABLE EstAffilie (
     MatriculeClub INT,
     Adresse VARCHAR(100),
     PRIMARY KEY (MatriculeClub, Adresse),
     FOREIGN KEY (MatriculeClub) REFERENCES ClubSportif(MatriculeClub),
     FOREIGN KEY (Adresse) REFERENCES FederationSportive(Adresse)
   );
   ```

10. **Match**
    ```sql
    CREATE TABLE Match (
      Id INT PRIMARY KEY,
      Date DATE,
      Resultat VARCHAR(50)
    );
    ```

11. **Controle**
    ```sql
    CREATE TABLE Controle (
      NumNational CHAR(10),
      MatriculeClub INT,
      PRIMARY KEY (NumNational, MatriculeClub),
      FOREIGN KEY (NumNational) REFERENCES Personne(NumNational),
      FOREIGN KEY (MatriculeClub) REFERENCES ClubSportif(MatriculeClub)
    );
    ```

12. **Joue**
    ```sql
    CREATE TABLE Joue (
      NumNational CHAR(10),
      MatriculeClub INT,
      DateDebut DATE,
      DateFin DATE,
      PRIMARY KEY (NumNational, MatriculeClub, DateDebut),
      FOREIGN KEY (NumNational) REFERENCES Personne(NumNational),
      FOREIGN KEY (MatriculeClub) REFERENCES ClubSportif(MatriculeClub)
    );
    ```

13. **JoueDomicile**
    ```sql
    CREATE TABLE JoueDomicile (
      IdMatch INT,
      MatriculeClub INT,
      PRIMARY KEY (IdMatch, MatriculeClub),
      FOREIGN KEY (IdMatch) REFERENCES Match(Id),
      FOREIGN KEY (MatriculeClub) REFERENCES ClubSportif(MatriculeClub)
    );
    ```

14. **JoueDeplacement**
    ```sql
    CREATE TABLE JoueDeplacement (
      IdMatch INT,
      MatriculeClub INT,
      PRIMARY KEY (IdMatch, MatriculeClub),
      FOREIGN KEY (IdMatch) REFERENCES Match(Id),
      FOREIGN KEY (MatriculeClub) REFERENCES ClubSportif(MatriculeClub)
    );
    ```
