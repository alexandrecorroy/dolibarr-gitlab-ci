# GitLab CI/CD Pipeline Dolibarr Dev

Ce pipeline utilise le fichier `.gitlab-ci.yml` pour automatiser le cycle de vie applicatif : **build**, **test**, **déploiement** et **rollback** via Ansible.

![Description de l’image](docs/pipeline.png)

---

## Pré-requis

Avant d’exécuter le pipeline, il est nécessaire de configurer deux variables dans les **CI/CD Variables** du projet GitLab :

1. **`ANSIBLE_SSH_KEY_B64`**  
   - Contient la clé privée SSH permettant d’accéder aux VMs cibles, encodée en base64.  
   - Doit être définie comme **protected** et **masked**.  

2. **`GITLAB_PAT`**  
   - Token d’accès projet (**Project Access Token**) avec au minimum :  
     - scope : `read_repository`  
     - role : `Reporter`  
   - Doit être défini comme **protected** et **masked**.  
   - Utilisé par Ansible pour cloner le code source depuis GitLab.  
   
---

## Description du pipeline

Le pipeline est structuré en 4 étapes principales :  

### 1. **Build**
- Étape initiale.  
- Exemple actuel : exécute un simple `echo "Build"`.

### 2. **Test**
- Exécute les tests.  
- Exemple actuel : `echo "Test"`.  

### 3. **Deploy**
- Déploie automatiquement l’application via Ansible sur l’environnement correspondant :  
  - **branche `develop` → VM de dev**  
  - **merge request vers `staging` → VM de test**  
  - **merge request vers `production` → VM de prod**

- Génère et transfère dynamiquement un fichier `inventory.ini` vers la VM **management**.  

- Configure SSH et lance le playbook :  

```bash
ansible-playbook -i inventory.ini playbooks/deploy.yml
```

Passe en variable le nom de la branche et les credentials GitLab pour permettre le déploiement.

### 3. **Rollback (manuel)**
- Étape déclenchable manuellement en cas d’échec ou de besoin de retour arrière. 
- Réutilise le inventory.ini généré lors du déploiement.
- Lance le playbook :

```bash
ansible-playbook -i inventory.ini playbooks/rollback.yml
```
