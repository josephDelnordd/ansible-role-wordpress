# Ansible Role : WordPress Deployment

## Description

Rôle Ansible pour le déploiement automatisé d'un site WordPress avec une base de
données MariaDB sur des serveurs Linux (Ubuntu / Rocky Linux), compatible avec les
environnements conteneurisés (Docker) et les machines virtuelles.

## Fonctionnalités

- ✅ Installation automatique de la stack LAMP (Apache, MariaDB, PHP)
- ✅ Support multi-OS : Ubuntu (Debian) et Rocky Linux (RedHat)
- ✅ Compatible conteneurs Docker et machines virtuelles
- ✅ Idempotent : peut être exécuté plusieurs fois sans effet de bord
- ✅ Variables entièrement configurables
- ✅ Handlers pour redémarrage intelligent des services
- ✅ Sécurisation de base de MariaDB (suppression utilisateurs anonymes, base test)
- ✅ Génération automatique des clés de sécurité WordPress

## Utilisation

### playbook.yml

```yaml
---
- name: Deploy WordPress
  hosts: webservers
  become: true
  roles:
    - role: ansible-role-wordpress
```

# 🚀 Running the Role

```bash
cd /root/projet

# Nettoyer d'abord
ansible -i inventaire.ini all -m ansible.builtin.shell -a "pkill -9 serve || true" -b
ansible -i inventaire.ini all -m ansible.builtin.file -a "path=/opt/quiz-ansible state=absent" -b
sleep 2

# Vérifier la syntaxe
ansible-playbook -i inventaire.ini playbooks/deploy-wordpress.yaml --syntax-check

# Lancer le déploiement
ansible-playbook -i inventaire.ini playbooks/deploy-wordpress.yaml -v
```