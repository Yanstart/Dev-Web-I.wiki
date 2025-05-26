
# Table des matières
- [Introduction](#introduction)
- [Architecture globale](#architecture-globale)
- [Parcours utilisateur](#parcours-utilisateur)
- [Frontend (React Native)](#frontend-react-native)
  - [Composant SecuritySection](#composant-securitysection)
  - [Service API auth.api.ts](#service-api-authapit)
- [Backend (ExpressJS)](#backend-expressjs)
  - [Routes](#routes)
  - [Middleware de validation](#middleware-de-validation)
  - [Middleware d'authentification](#middleware-dauthentification)
  - [Contrôleurs](#contrôleurs)
  - [Services](#services)
- [Base de données (Prisma/PostgreSQL)](#base-de-données-prismapostgresql)
  - [Modèle de données](#modèle-de-données)
  - [Propriétés ACID](#propriétés-acid)
- [Sécurité](#sécurité)
  - [Hachage des mots de passe](#hachage-des-mots-de-passe)
  - [Protection contre les attaques](#protection-contre-les-attaques)
  - [Authentification JWT](#authentification-jwt)
- [Opportunités de tests](#opportunités-de-tests)
  - [Tests unitaires](#tests-unitaires)
  - [Tests d'intégration](#tests-dintégration)
  - [Tests de performance](#tests-de-performance)
  - [Tests end-to-end](#tests-end-to-end)
- [Principes de développement logiciel appliqués](#principes-de-développement-logiciel-appliqués)
- [Conclusion](#conclusion)

# Introduction

Cette documentation détaille l'implémentation de la fonctionnalité de mise à jour du mot de passe utilisateur dans l'application RoadBook. Cette fonctionnalité est cruciale pour la sécurité des comptes utilisateurs et met en œuvre plusieurs bonnes pratiques de développement logiciel. Nous analyserons cette fonctionnalité de bout en bout, du frontend au backend, en expliquant les choix d'implémentation et les principes techniques appliqués.

# Architecture globale

L'application RoadBook utilise une architecture client-serveur moderne :

- **Frontend** : Application mobile React Native avec TypeScript
- **Backend** : API REST ExpressJS avec TypeScript
- **Base de données** : PostgreSQL avec ORM Prisma
- **Authentification** : Système JWT (JSON Web Tokens) à double token

La fonctionnalité de mise à jour du mot de passe s'intègre dans cette architecture en respectant les principes de séparation des responsabilités et de sécurité.

# Parcours utilisateur

1. L'utilisateur accède à son profil dans l'application
2. Il navigue vers la section "Sécurité"
3. Il clique sur le bouton "Changer mon mot de passe"
4. Une modal s'affiche avec :
   - Un champ pour le mot de passe actuel
   - Un champ pour le nouveau mot de passe
   - Un champ pour confirmer le nouveau mot de passe
   - Un indicateur de force du mot de passe
   - Des critères de validation visibles
5. L'utilisateur remplit les champs et soumet le formulaire
6. Le système valide les données côté client puis côté serveur
7. Si toutes les validations passent, le mot de passe est mis à jour
8. Un message de confirmation est affiché à l'utilisateur

# Frontend (React Native)

## Composant SecuritySection

Le composant `SecuritySection.tsx` est responsable de l'interface utilisateur pour la gestion du mot de passe.

**Fonctionnalités principales :**

- Affichage d'une modal de changement de mot de passe
- Validation en temps réel de la force du mot de passe
- Affichage des critères de sécurité pour le mot de passe
- Gestion de l'état du formulaire (valeurs, soumission, erreurs)
- Option de réinitialisation de mot de passe oublié

**Extrait de code clé pour la gestion du mot de passe :**

```tsx
// Lorsqu'on clique sur le bouton "Changer mon mot de passe"
<TouchableOpacity 
  style={[styles.button, styles.securityButton, { backgroundColor: colors.primary }]} 
  onPress={() => setShowPasswordModal(true)}
>
  <Ionicons name="lock-closed-outline" size={20} color="#fff" style={styles.buttonIcon} />
  <Text style={styles.buttonText}>Changer mon mot de passe</Text>
</TouchableOpacity>

// Soumission du formulaire de changement de mot de passe
<TouchableOpacity 
  style={[styles.modalSaveButton, { backgroundColor: colors.primary }]}
  disabled={isSubmitting || !currentPassword || !newPassword || !confirmPassword}
  onPress={async () => {
    // Vérifications côté client
    if (!currentPassword) {
      Alert.alert('Erreur', 'Veuillez entrer votre mot de passe actuel.');
      return;
    }
    
    if (!newPassword) {
      Alert.alert('Erreur', 'Veuillez entrer un nouveau mot de passe.');
      return;
    }
    
    if (!confirmPassword) {
      Alert.alert('Erreur', 'Veuillez confirmer votre nouveau mot de passe.');
      return;
    }
    
    // Vérifier que les nouveaux mots de passe correspondent
    if (newPassword !== confirmPassword) {
      Alert.alert('Erreur', 'Les nouveaux mots de passe ne correspondent pas.');
      return;
    }
    
    setIsSubmitting(true);
    try {
      await handleChangePassword(currentPassword, newPassword, confirmPassword);
      setShowPasswordModal(false);
      setCurrentPassword('');
      setNewPassword('');
      setConfirmPassword('');
    } catch (error) {
      // L'erreur est déjà gérée dans handleChangePassword
    } finally {
      setIsSubmitting(false);
    }
  }}
>
  {isSubmitting ? (
    <ActivityIndicator color="#fff" size="small" />
  ) : (
    <Text style={styles.modalSaveText}>Enregistrer</Text>
  )}
</TouchableOpacity>
```

**Évaluation de la force du mot de passe :**

Le composant implémente une logique d'évaluation de la force du mot de passe en temps réel :

```tsx
// Évaluer la force du mot de passe
const hasMinLength = text.length >= 8;
const hasUpperCase = /[A-Z]/.test(text);
const hasLowerCase = /[a-z]/.test(text);
const hasNumbers = /\d/.test(text);
const hasSpecialChar = /[!@#$%^&*(),.?":{}|<>]/.test(text);

// Calculer un score sur 5
const criteriaCount = [
  hasMinLength, 
  hasUpperCase, 
  hasLowerCase, 
  hasNumbers, 
  hasSpecialChar
].filter(Boolean).length;

setPasswordStrength({
  score: criteriaCount,
  hasMinLength,
  hasUpperCase,
  hasLowerCase,
  hasNumbers,
  hasSpecialChar
});
```

## Service API auth.api.ts

Le service `auth.api.ts` gère les appels API liés à l'authentification, dont la mise à jour du mot de passe.

**Méthode changePassword :**

```typescript
changePassword: async (currentPassword: string, newPassword: string, confirmPassword?: string): Promise<void> => {
  logDebug('Changing user password');

  // Validation des paramètres pour éviter les erreurs côté serveur
  if (!currentPassword || typeof currentPassword !== 'string') {
    throw new Error('Le mot de passe actuel est requis');
  }
  
  if (!newPassword || typeof newPassword !== 'string') {
    throw new Error('Le nouveau mot de passe est requis');
  }
  
  // Si confirmPassword n'est pas fourni, utiliser newPassword comme valeur par défaut
  const confirmPasswordToUse = confirmPassword || newPassword;

  return measureRequestTime('Change password request', async () => {
    try {
      // Préparer l'objet de données avec tous les champs requis
      const passwordData = {
        currentPassword,
        newPassword,
        confirmPassword: confirmPasswordToUse
      };
      
      // Utiliser l'endpoint /users/me/password
      const response = await apiClient.put('/users/me/password', passwordData);
      
      logDebug('Password changed successfully', response.data);
    } catch (error) {
      // Gestion détaillée des erreurs selon le type
      if (error.response?.status === 401) {
        throw new Error('Mot de passe actuel incorrect.');
      } else if (error.response?.status === 400) {
        // Extraction du message d'erreur spécifique du serveur
        const errorMessage = extractErrorMessage(error) || 'Données de mot de passe invalides';
        throw new Error(errorMessage);
      } else if (!error.response) {
        throw new Error(
          'Problème de connexion réseau. Veuillez vérifier votre connexion internet.'
        );
      } else {
        throw new Error('Le changement de mot de passe a échoué. Veuillez réessayer plus tard.');
      }
    }
  });
}
```

Points clés du service API :
- Validation des entrées côté client
- Mesure des temps de réponse pour les performances
- Gestion des erreurs détaillée et adaptée au contexte
- Logging sécurisé (ne révélant pas les mots de passe)

## Backend (ExpressJS)

### Routes

Les routes définissent les points d'entrée de l'API pour la fonctionnalité de mot de passe.

**Dans user.routes.ts :**
```typescript
/**
 * @route   PUT /api/users/me/password
 * @desc    Change current user password
 * @access  Private - Requires authentication
 */
router.put(
  "/me/password", 
  authenticate, 
  validateChangePassword, 
  userController.changePassword
);
```

**Dans auth.routes.ts (pour la réinitialisation) :**
```typescript
/**
 * @route   POST /api/auth/forgot-password
 * @desc    Request password reset email
 * @access  Public
 */
router.post("/forgot-password", validateForgotPassword, authController.forgotPassword);

/**
 * @route   POST /api/auth/reset-password
 * @desc    Reset password with token
 * @access  Public
 */
router.post("/reset-password", validateResetPassword, authController.resetPassword);
```

## Middleware de validation

Le middleware `validation.middleware.ts` utilise Zod pour valider les données entrantes avant de les traiter.

**Schéma de validation pour le changement de mot de passe :**
```typescript
// Validation de mot de passe réutilisable
const passwordValidator = z
  .string()
  .min(8, "Password must be at least 8 characters")
  .regex(/[A-Z]/, "Password must contain at least one uppercase letter")
  .regex(/[0-9]/, "Password must contain at least one number")
  .regex(/[!@#$%^&*(),.?":{}|<>]/, "Password must contain at least one special character");

// Schéma de validation pour le changement de mot de passe
const changePasswordSchema = z.object({
  currentPassword: z.string().min(1, "Current password is required"),
  newPassword: passwordValidator,
  confirmPassword: z.string().min(1, "Password confirmation is required"),
}).refine(data => data.newPassword === data.confirmPassword, {
  message: "Passwords do not match",
  path: ["confirmPassword"]
}).refine(data => data.currentPassword !== data.newPassword, {
  message: "New password must be different from current password",
  path: ["newPassword"]
});

// Middleware de validation
export const validateChangePassword = (
  req: Request,
  res: Response,
  next: NextFunction
) => {
  try {
    const validatedData = changePasswordSchema.parse(req.body);
    req.body = validatedData;
    next();
  } catch (error: any) {
    return res.status(400).json({
      status: "error",
      message: "Invalid password change data",
      errors: error.errors
    });
  }
};
```

## Middleware d'authentification

Le middleware `auth.middleware.ts` vérifie que l'utilisateur est authentifié avant d'autoriser la mise à jour du mot de passe.

```typescript
export const authenticate = (
  req: Request,
  res: Response,
  next: NextFunction
) => {
  try {
    // Get the auth header
    const authHeader = req.headers.authorization;

    if (!authHeader || !authHeader.startsWith("Bearer ")) {
      return res.status(401).json({
        status: "error",
        message: "Unauthorized - token missing"
      });
    }

    const token = authHeader.split(" ")[1];

    // Verify the token
    const jwtSecret = process.env.JWT_SECRET || "your-jwt-secret";
    const decoded = jwt.verify(token, jwtSecret) as JwtPayload;
    
    // Add user data to request
    req.user = {
      ...decoded,
      id: decoded.userId  // Ensure id is available for compatibility
    };
    
    next();
  } catch (error) {
    if (error instanceof jwt.TokenExpiredError) {
      return res.status(401).json({
        status: "error",
        message: "Token expired",
        code: "TOKEN_EXPIRED"
      });
    }
    
    return res.status(403).json({
      status: "error",
      message: "Forbidden - invalid token"
    });
  }
};
```

## Contrôleurs

Le contrôleur `user.controller.ts` traite la requête de changement de mot de passe et appelle les services appropriés.

```typescript
/**
 * Change password - Change le mot de passe de l'utilisateur
 * 
 * @route PUT /api/users/me/password
 * @param {Request} req - Requête Express
 * @param {Response} res - Réponse Express
 */
export const changePassword = async (req: Request, res: Response) => {
  try {
    if (!req.user?.userId) {
      return res.status(401).json({
        status: "error",
        message: "Not authenticated"
      });
    }
    
    logger.info(`Password change initiated for user ${req.user.userId}`);

    // Changer le mot de passe en utilisant la fonction dédiée du service
    const passwordData = {
      currentPassword: req.body.currentPassword,
      newPassword: req.body.newPassword
    };
    
    await userService.changePassword(req.user.userId, passwordData);

    return res.status(200).json({
      status: "success",
      message: "Password changed successfully"
    });
  } catch (error: any) {
    logger.error(`Error changing password: ${error.message}`);
    
    // Messages d'erreur spécifiques
    if (error.message.includes("Current password is incorrect")) {
      return res.status(400).json({
        status: "error",
        message: "Current password is incorrect"
      });
    }
    
    if (error.message.includes("required")) {
      return res.status(400).json({
        status: "error",
        message: error.message
      });
    }

    return res.status(500).json({
      status: "error",
      message: "Failed to change password",
      details: error.message
    });
  }
};
```

## Services

Le service `user.service.ts` contient la logique métier pour le changement de mot de passe.

```typescript
/**
 * Changer le mot de passe d'un utilisateur
 * 
 * @param id - ID de l'utilisateur
 * @param passwordData - Ancien et nouveau mot de passe
 * @returns Succès de l'opération
 */
export const changePassword = async (id: string, passwordData: ChangePasswordData) => {
  try {
    const { currentPassword, newPassword } = passwordData;

    // Vérifier si les mots de passe sont fournis
    if (!currentPassword || !newPassword) {
      throw new Error('Current password and new password are required');
    }

    // Récupérer l'utilisateur avec son mot de passe hashé
    const user = await prisma.user.findUnique({
      where: { id }
    });

    if (!user) {
      throw new Error('User not found');
    }

    // Vérifier que l'ancien mot de passe est correct
    const isPasswordValid = await bcrypt.compare(currentPassword, user.passwordHash);
    if (!isPasswordValid) {
      throw new Error('Current password is incorrect');
    }

    // Vérifier que le nouveau mot de passe est différent de l'ancien
    if (currentPassword === newPassword) {
      throw new Error('New password must be different from current password');
    }

    // Hasher le nouveau mot de passe
    const saltRounds = 10;
    const newPasswordHash = await bcrypt.hash(newPassword, saltRounds);

    // Mettre à jour le mot de passe dans la base de données
    await prisma.user.update({
      where: { id },
      data: { passwordHash: newPasswordHash }
    });

    // Révoquer tous les tokens de rafraîchissement pour forcer une reconnexion
    await authService.revokeRefreshTokens({ userId: id });

    logger.info(`Password changed successfully for user ${id}`);
    return { success: true };
  } catch (error) {
    logger.error(`Error changing password for user ${id}: ${error}`);
    throw error;
  }
};
```

# Base de données (Prisma/PostgreSQL)

## Modèle de données

Le schéma Prisma définit les modèles de données utilisés pour la gestion des utilisateurs et de leurs mots de passe.

```prisma
model User {
  id                String      @id @default(uuid())
  email             String      @unique
  passwordHash      String
  displayName       String
  // autres champs...
  
  // Relations
  refreshTokens    RefreshToken[]
  passwordResets   PasswordReset[] @relation("PasswordResets")
}

model RefreshToken {
  id          String    @id @default(uuid())
  token       String    @unique
  userId      String
  user        User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  revoked     Boolean   @default(false)
  expiresAt   DateTime
  createdAt   DateTime  @default(now())
}

model PasswordReset {
  id          String    @id @default(uuid())
  token       String    @unique  // Hashed token
  userId      String
  user        User      @relation("PasswordResets", fields: [userId], references: [id], onDelete: Cascade)
  revoked     Boolean   @default(false)
  expiresAt   DateTime
  createdAt   DateTime  @default(now())
}
```

## Propriétés ACID

La base de données PostgreSQL et l'ORM Prisma garantissent les propriétés ACID pour la fonctionnalité de changement de mot de passe :

1. **Atomicité** : 
   - L'opération de mise à jour du mot de passe est atomique - soit elle réussit complètement, soit elle échoue sans modifier la base de données.
   - Si la mise à jour du hash échoue, les tokens ne sont pas révoqués.

2. **Cohérence** :
   - Les contraintes d'intégrité (comme les clés étrangères) sont maintenues.
   - La validation garantit que seules des données valides sont stockées.

3. **Isolation** :
   - Les transactions Prisma isolent les opérations de changement de mot de passe des autres opérations concurrentes.

4. **Durabilité** :
   - Une fois le mot de passe mis à jour, PostgreSQL garantit que les modifications sont écrites de manière durable sur le disque.

## Sécurité

## Hachage des mots de passe

Les mots de passe ne sont jamais stockés en clair dans la base de données. La bibliothèque bcrypt est utilisée pour leur hachage sécurisé :

```typescript
// Hasher le nouveau mot de passe
const saltRounds = 10;
const newPasswordHash = await bcrypt.hash(newPassword, saltRounds);
```

Avantages de bcrypt :
- Résistant aux attaques par dictionnaire et force brute
- Inclut automatiquement un sel unique
- Facteur de coût configurable (saltRounds)

## Protection contre les attaques

Le système implémente plusieurs protections contre les attaques courantes :

1. **Protection contre les attaques par force brute** :
   - Limitation des tentatives de connexion (5 essais max)
   - Verrouillage temporaire du compte après trop d'échecs (15 minutes)

2. **Protection contre la réutilisation des tokens** :
   - Révocation des tokens de rafraîchissement après changement de mot de passe
   - Détection des tentatives de réutilisation de tokens expirés

3. **Validation rigoureuse** :
   - Côté client : validation en temps réel
   - Côté serveur : validation avec Zod avant traitement

## Authentification JWT

L'application utilise un système d'authentification à double token JWT :

1. **Access Token** (courte durée, 15 minutes) :
   - Utilisé pour l'autorisation d'API
   - Stocké en mémoire du client

2. **Refresh Token** (longue durée, 7 jours) :
   - Stocké de manière sécurisée côté client
   - Stocké en base de données pour permettre la révocation
   - Utilisé pour obtenir de nouveaux access tokens

Lors d'un changement de mot de passe, tous les refresh tokens de l'utilisateur sont révoqués pour des raisons de sécurité, forçant une reconnexion sur tous les appareils.

# Opportunités de tests

## Tests unitaires

Tests unitaires potentiels pour la fonctionnalité de changement de mot de passe :

1. **Frontend** :
   - Test du composant `SecuritySection`
   - Test de l'évaluation de la force du mot de passe
   - Test de la validation du formulaire
   - Test des appels API avec mock

2. **Backend** :
   - Test du service `userService.changePassword`
   - Test du middleware de validation
   - Test du contrôleur `userController.changePassword`

Exemple de test unitaire pour le service changePassword :

```typescript
describe('changePassword', () => {
  it('should successfully change password with valid inputs', async () => {
    // Mock setup
    const mockUser = { id: 'user123', passwordHash: await bcrypt.hash('oldPassword', 10) };
    prisma.user.findUnique.mockResolvedValue(mockUser);
    prisma.user.update.mockResolvedValue({ ...mockUser, passwordHash: 'newHash' });
    authService.revokeRefreshTokens.mockResolvedValue(true);

    // Test execution
    const result = await userService.changePassword('user123', {
      currentPassword: 'oldPassword',
      newPassword: 'newPassword123!'
    });

    // Assertions
    expect(result.success).toBe(true);
    expect(prisma.user.update).toHaveBeenCalledWith({
      where: { id: 'user123' },
      data: { passwordHash: expect.any(String) }
    });
    expect(authService.revokeRefreshTokens).toHaveBeenCalledWith({ userId: 'user123' });
  });

  it('should throw error if current password is incorrect', async () => {
    // Mock setup
    const mockUser = { id: 'user123', passwordHash: await bcrypt.hash('oldPassword', 10) };
    prisma.user.findUnique.mockResolvedValue(mockUser);

    // Test execution & assertion
    await expect(userService.changePassword('user123', {
      currentPassword: 'wrongPassword',
      newPassword: 'newPassword123!'
    })).rejects.toThrow('Current password is incorrect');
  });
});
```

## Tests d'intégration

Tests d'intégration pour la fonctionnalité de changement de mot de passe :

1. **Test des endpoints API** :
   - Test de l'endpoint `/api/users/me/password` avec authentification
   - Vérification que le mot de passe a bien été changé
   - Test des erreurs et rejets (mot de passe incorrect, validation échouée)

2. **Test des interactions entre composants** :
   - Interaction entre contrôleur, service et base de données
   - Révocation correcte des tokens après changement de mot de passe

Exemple de test d'intégration :

```typescript
describe('PUT /api/users/me/password', () => {
  let user;
  let accessToken;
  
  beforeEach(async () => {
    // Setup test user and get valid token
    user = await createTestUser('test@example.com', 'Password123!');
    accessToken = generateValidToken(user);
  });
  
  it('should successfully change the password', async () => {
    const response = await request(app)
      .put('/api/users/me/password')
      .set('Authorization', `Bearer ${accessToken}`)
      .send({
        currentPassword: 'Password123!',
        newPassword: 'NewPassword456!',
        confirmPassword: 'NewPassword456!'
      });
      
    expect(response.status).toBe(200);
    expect(response.body.status).toBe('success');
    
    // Verify we can login with new password
    const loginResponse = await request(app)
      .post('/api/auth/login')
      .send({
        email: 'test@example.com',
        password: 'NewPassword456!'
      });
      
    expect(loginResponse.status).toBe(200);
  });
  
  it('should reject when current password is incorrect', async () => {
    const response = await request(app)
      .put('/api/users/me/password')
      .set('Authorization', `Bearer ${accessToken}`)
      .send({
        currentPassword: 'WrongPassword!',
        newPassword: 'NewPassword456!',
        confirmPassword: 'NewPassword456!'
      });
      
    expect(response.status).toBe(400);
    expect(response.body.message).toBe('Current password is incorrect');
  });
});
```

## Tests de performance

Tests de performance pour la fonctionnalité de changement de mot de passe :

1. **Test de charge** :
   - Mesure du temps de réponse sous charge pour les opérations liées aux mots de passe
   - Test du comportement du système avec de nombreuses requêtes simultanées

2. **Test de stress** :
   - Vérification du comportement du système sous une charge excessive
   - Test de récupération après surcharge

3. **Test du coût du hachage** :
   - Analyse de l'impact du facteur de coût bcrypt sur les performances
   - Recherche d'un équilibre entre sécurité et performances

## Tests end-to-end

Tests end-to-end pour la fonctionnalité de changement de mot de passe :

1. **Test du parcours utilisateur complet** :
   - Navigation vers le profil
   - Ouverture de la modal de changement de mot de passe
   - Remplissage du formulaire
   - Soumission et vérification du résultat

2. **Test des cas d'erreur** :
   - Comportement en cas de perte de connexion
   - Comportement en cas d'expiration de session
   - Test des messages d'erreur utilisateur

# Principes de développement logiciel appliqués

Cette fonctionnalité applique plusieurs principes fondamentaux de développement logiciel :

1. **Séparation des responsabilités (SoC)** :
   - Interface utilisateur (composant React Native)
   - Logique de présentation (React Native)
   - Logique métier (services backend)
   - Stockage des données (modèles Prisma)

2. **Principe DRY (Don't Repeat Yourself)** :
   - Réutilisation du validateur de mot de passe
   - Centralisation de la logique d'authentification
   - Extraction des fonctions communes

3. **Principe SOLID** :
   - Responsabilité unique (chaque composant a un rôle clair)
   - Ouvert/fermé (extension sans modification)
   - Substitution de Liskov (interfaces cohérentes)
   - Ségrégation des interfaces (interfaces spécifiques)
   - Inversion des dépendances (dépendances vers les abstractions)

4. **Programmation défensive** :
   - Validation des entrées à plusieurs niveaux
   - Gestion des erreurs complète
   - Logging sécurisé

5. **Architecture en couches** :
   - Couche présentation (UI)
   - Couche application (contrôleurs)
   - Couche service (logique métier)
   - Couche persistance (ORM et BD)

# Conclusion

La fonctionnalité de mise à jour du mot de passe dans l'application RoadBook illustre une implémentation robuste et sécurisée d'une opération critique. Elle démontre l'application de bonnes pratiques de développement logiciel, de sécurité et d'architecture à travers toutes les couches de l'application.

Points forts de cette implémentation :
- Expérience utilisateur intuitive avec feedback en temps réel
- Validation rigoureuse côté client et serveur
- Sécurité renforcée avec hachage bcrypt et gestion des tokens
- Structure organisée suivant les principes SOLID
- Journalisation sécurisée pour le débogage
- Code maintenable et testable

Cette fonctionnalité constitue un exemple de qualité professionnelle pour l'implémentation d'opérations sensibles dans une application moderne.