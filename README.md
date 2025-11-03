# Système XML/XSD de Gestion d’une Boutique en Ligne

## Description du projet
Ce projet a pour objectif de concevoir un système XML/XSD complet et structuré pour la gestion d’une boutique en ligne spécialisée dans la vente de produits électroniques. 
Le système permet de gérer les *produits, les **clients* et les *commandes* de manière normalisée à l’aide de schémas XML.

Le schéma principal (ecommerce.xsd) importe plusieurs schémas secondaires : 
produits.xsd, clients.xsd et commandes.xsd.

---

## Structure du projet

- ecommerce.xsd : Schéma principal du système 
- produits.xsd : Schéma définissant la structure et les contraintes des produits 
- clients.xsd : Schéma définissant les informations des clients 
- commandes.xsd : Schéma gérant les commandes et leurs lignes 

- catalogue-produits.xml : Exemple de 10 produits 
- liste-clients.xml : Exemple de 5 clients 
- commandes-jour.xml : Exemple de 3 commandes complètes 

---

## Architecture des schémas

| Fichier XSD   | Rôle                                                              | Inclus dans   |
|-------------- |-------------------------------------------------------------------|---------------|
| ecommerce.xsd | Schéma principal, racine du système                               |       —       |
| produits.xsd  | Définit les éléments et contraintes liés aux produits             | ecommerce.xsd |
| clients.xsd   | Définit la structure et les types des clients                     | ecommerce.xsd |
| commandes.xsd | Définit les commandes et leurs relations avec produits et clients | ecommerce.xsd |

Les schémas secondaires sont référencés dans ecommerce.xsd à l’aide de <xs:include>

---

## Composants du système

### Produits
- Référence produit : PROD-XXXXX 
- Nom : entre 5 et 100 caractères 
- Description : optionnelle (max 500 caractères)
- Prix en FCFA : nombre décimal (minimum 100, maximum 10 000 000) 
- Stock disponible : entier compris entre 0 et 1000 
- Catégorie : Smartphone, Ordinateur, Tablette, Accessoire 
- Marque : texte libre 
- Attributs : 
  - promo : booléen 
  - nouveaute : booléen 

---

### Clients
- ID Client : CLI-XXXXXX 
- Nom complet 
- Email (avec validation de format) 
- Téléphone : format +221 XX XXX XX XX 
- Adresse complète : rue, ville, quartier, code postal (optionnel) 
- Type de client : Particulier ou Entreprise 

---

### Commandes
- Numéro commande : CMD-YYYYMMDD-XXXX 
- ID Client (référence au client) 
- Date commande : xs:dateTime 
- Lignes de commande : entre 1 et 20 produits
  - Référence produit 
  - Quantité (1 à 10) 
  - Prix unitaire 
- Mode de paiement : CarteBancaire, MobileMoney, Especes 
- Statut de la commande : EnAttente, Validee, Expedie, Livree, Annulee 
- Adresse de livraison (peut être différente de l’adresse principale) 
- Frais de livraison : nombre décimal 
- Total : calculé automatiquement si possible 

---

## Auteur
- Fatou Gaye Mbaye
Projet académique : Conception d’un système XML/XSD pour une boutique en ligne 
# SystemeCommandesEcommerce
# CommandesEcommerce
# CommandesEcommerce
