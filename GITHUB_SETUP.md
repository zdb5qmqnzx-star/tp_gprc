# Guide : Pousser les Projets gRPC sur GitHub

## ✅ État Actuel

Les deux projets ont été préparés pour GitHub :
- ✅ Dépôts Git initialisés
- ✅ Fichiers `.gitignore` créés
- ✅ Fichiers `README.md` créés
- ✅ Commits initiaux effectués

## 📋 Étapes pour Pousser sur GitHub

### Option 1 : Créer Deux Dépôts Séparés (Recommandé)

#### Pour le Serveur (tpgrpcserver)

1. **Créer un nouveau dépôt sur GitHub**
   - Aller sur https://github.com/new
   - Nom du dépôt : `tpgrpcserver` ou `grpc-server-tp`
   - Description : "Serveur gRPC avec 4 modèles de communication"
   - Laisser vide (ne pas initialiser avec README)

2. **Pousser le code**
   ```bash
   cd /home/salah/Downloads/Hospital/grpc-tp/tpgrpcserver
   git remote add origin https://github.com/VOTRE_USERNAME/tpgrpcserver.git
   git branch -M main
   git push -u origin main
   ```

#### Pour le Client (tpgrpcclient)

1. **Créer un nouveau dépôt sur GitHub**
   - Aller sur https://github.com/new
   - Nom du dépôt : `tpgrpcclient` ou `grpc-client-tp`
   - Description : "Clients gRPC pour tester les 4 modèles de communication"
   - Laisser vide (ne pas initialiser avec README)

2. **Pousser le code**
   ```bash
   cd /home/salah/Downloads/Hospital/grpc-tp/tpgrpcclient
   git remote add origin https://github.com/VOTRE_USERNAME/tpgrpcclient.git
   git branch -M main
   git push -u origin main
   ```

---

### Option 2 : Un Seul Dépôt avec Deux Sous-Projets

Si vous préférez avoir un seul dépôt contenant les deux projets :

1. **Créer un nouveau dépôt sur GitHub**
   - Nom : `grpc-tp` ou `tp-grpc-java`
   - Description : "TP gRPC : Serveur et Client avec 4 modèles de communication"

2. **Initialiser Git au niveau parent**
   ```bash
   cd /home/salah/Downloads/Hospital/grpc-tp
   
   # Supprimer les dépôts Git individuels
   rm -rf tpgrpcserver/.git
   rm -rf tpgrpcclient/.git
   
   # Initialiser un nouveau dépôt
   git init
   git add .
   git commit -m "Initial commit: TP gRPC avec serveur et client"
   
   # Pousser sur GitHub
   git remote add origin https://github.com/VOTRE_USERNAME/grpc-tp.git
   git branch -M main
   git push -u origin main
   ```

3. **Créer un README principal** (optionnel)
   Créer `/home/salah/Downloads/Hospital/grpc-tp/README.md` avec :
   ```markdown
   # TP gRPC - Serveur et Client
   
   Projet complet implémentant les 4 modèles de communication gRPC.
   
   ## Projets
   
   - [tpgrpcserver](./tpgrpcserver/) - Serveur gRPC
   - [tpgrpcclient](./tpgrpcclient/) - Clients gRPC
   
   ## Démarrage Rapide
   
   1. Démarrer le serveur
   2. Exécuter les clients
   
   Voir les README de chaque projet pour plus de détails.
   ```

---

## 🔐 Authentification GitHub

Si vous utilisez HTTPS, GitHub vous demandera vos identifiants :
- **Username** : Votre nom d'utilisateur GitHub
- **Password** : Utilisez un **Personal Access Token** (pas votre mot de passe)

### Créer un Personal Access Token
1. GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Generate new token
3. Sélectionner `repo` (accès complet aux dépôts)
4. Copier le token et l'utiliser comme mot de passe

---

## 📝 Commandes Utiles

### Vérifier l'état du dépôt
```bash
git status
git log --oneline
```

### Voir les fichiers suivis
```bash
git ls-files
```

### Ajouter des modifications futures
```bash
git add .
git commit -m "Description des modifications"
git push
```

---

## ✅ Prochaines Étapes

1. Choisir l'option 1 ou 2 ci-dessus
2. Créer le(s) dépôt(s) sur GitHub
3. Exécuter les commandes correspondantes
4. Vérifier que le code est bien sur GitHub

## 📚 Ressources

- [Documentation Git](https://git-scm.com/doc)
- [GitHub Guides](https://guides.github.com/)
