# BCEG — Hub Digital

Point d'entrée digital de la **Banque pour le Commerce et l'Entrepreneuriat du Gabon (BCEG)**.
_« Réinventons l'avenir. »_

Application **statique** (HTML / CSS / JavaScript, fichier unique) servant de portail
centralisé vers les services BCEG : assistant conversationnel, carte des agences,
réclamations, banque en ligne, et offres en cours.

## Contenu

- `index.html` — l'intégralité du Hub (HTML, CSS et JS dans un seul fichier, images intégrées en base64).

## Pile technique

- HTML5 / CSS3 / JavaScript (vanilla), sans dépendance serveur ni base de données.
- N'occupe que l'**étage Web** de l'architecture (voir la note technique d'implémentation).

## Déploiement sur serveur (NGINX)

Le Hub est un site statique : il suffit de servir le dossier.

1. Copier le contenu du dépôt dans le répertoire racine du site (ex. `/var/www/bceg-hub`).
2. Configurer un *virtual host* NGINX pointant sa racine Web sur ce dossier.
3. Activer HTTPS (Let's Encrypt) et rattacher le domaine officiel.

Exemple minimal de bloc serveur NGINX :

```nginx
server {
    listen 80;
    server_name hub.bceg.ga;
    root /var/www/bceg-hub;
    index index.html;
    location / { try_files $uri $uri/ /index.html; }
}
```

## Points d'attention

- **Assistant « Yanis Moussavou »** : si l'appel à l'API d'IA est conservé, il doit
  passer par un point d'accès **PHP côté serveur** (proxy) afin de ne pas exposer la clé
  d'API. À héberger sur le même serveur, et non sur un service externe.
- **Ouverture de compte en ligne** : fonctionnalité **tierce**, développée et hébergée par
  un prestataire externe, simplement référencée depuis le Hub. Aucun code d'ouverture de
  compte n'est porté par ce dépôt ; sa coordination se fait directement avec le prestataire.

## Version actuelle en ligne

https://hubbcegofficiel.netlify.app

---
BCEG — Service Animation & Distribution des Produits Digitaux.
