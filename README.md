# TP Spring Security avec JPA

À la fin de ce TP, l’étudiant doit être capable de :  
- Décrire le flux complet d’authentification dans Spring Security  
- Configurer un formulaire de login personnalisé  
- Gérer les redirections après succès ou échec  
- Comprendre le rôle de chaque composant (`HttpSecurity`, `UserDetailsService`, `SecurityFilterChain`)  
- Implémenter une page de logout propre  

## Structure du projet
```
src
├─ main
│ ├─ java/ma/fstg/security
│ │ ├─ config/SecurityConfig.java
│ │ └─ web/AuthController.java
│ └─ resources/templates/
│ ├─ login.html
│ ├─ home.html
│ ├─ admin-dashboard.html
│ └─ user-dashboard.html
```

- `config/` : configuration Spring Security  
- `web/` : contrôleurs et logique métier  
- `templates/` : vues HTML (Thymeleaf)  

## Dépendances Maven
- `spring-boot-starter-web`  
- `spring-boot-starter-security`  
- `spring-boot-starter-thymeleaf`  
- `spring-boot-devtools`  

## Description du flux d’authentification
1. L’utilisateur accède à une ressource protégée, ex : `/user/dashboard`.  
2. Spring Security intercepte la requête via `SecurityFilterChain`.  
3. Si l’utilisateur n’est pas authentifié, il est redirigé vers `/login`.  
4. Le formulaire de login envoie un POST vers `/authenticate`.  
5. Spring Security vérifie les identifiants via `UserDetailsService`.  
6. En cas de succès → redirection vers `/home`.  
7. En cas d’échec → retour sur `/login?error=true`.  

## Utilisateurs pour les tests
| Nom d’utilisateur | Mot de passe | Rôle    | Accès                         |
|------------------|-------------|---------|-------------------------------|
| user             | 1111        | USER    | `/user/dashboard`             |
| admin            | 1234        | ADMIN   | Toutes les pages (`/admin/**`) |

## Commandes utiles MySQL
- Lister les tables : `SHOW TABLES;`  
- Vérifier la base de données : `SHOW DATABASES;`  

## Informations supplémentaires
- Pour afficher les logs détaillés de Spring Security :  
  Ajouter dans `application.properties` :  

- Pour gérer les mots de passe : utiliser `BCryptPasswordEncoder`  
- Les rôles doivent commencer par `ROLE_` pour être reconnus par Spring Security  

## Test 
<img width="1532" height="575" alt="Screenshot 2025-11-25 225345" src="https://github.com/user-attachments/assets/e8fda4f1-5ec3-4755-b4f3-93b25b60a13b" />
<img width="642" height="320" alt="Screenshot 2025-11-25 225404" src="https://github.com/user-attachments/assets/e09ccd9c-98a6-4aa7-92b3-e295db15fa15" />
<img width="777" height="452" alt="Screenshot 2025-11-25 225450" src="https://github.com/user-attachments/assets/85ac093e-de77-43a9-af1c-a354c16ed504" />
<img width="604" height="333" alt="Screenshot 2025-11-25 225502" src="https://github.com/user-attachments/assets/da224909-b29f-4bb4-b910-f313f4ac3aa8" />


- Arroche Aya
