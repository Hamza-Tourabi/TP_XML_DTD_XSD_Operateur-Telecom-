# TP XML — Opérateur Télécom

## Objectif

Modéliser un opérateur télécom, ses clients et leurs appels. Cette partie décrit les données avec une DTD et un schéma XSD, fournit des documents XML valides et génère une page HTML récapitulant les communications et leur coût.

## Arborescence XML

```text
operateur [nom]
└── clients
    └── client [id, type] +
        ├── nom
        ├── telephone
        └── communications
            └── appel [numero, date, duree, cout] *
```

Un client est identifié par `id`, possède un type `PREPAYE` ou `FORFAIT`, un nom, un téléphone et zéro ou plusieurs appels.

## Fichiers

| Fichier | Rôle |
|---|---|
| [`arbre.txt`](arbre.txt) | Représentation textuelle de l'arbre XML |
| [`arbre.svg`](arbre.svg) | Représentation graphique de l'arbre XML |
| [`operateur.dtd`](operateur.dtd) | Définition DTD de l'opérateur et de ses clients |
| [`operateur_dtd.xml`](operateur_dtd.xml) | Exemple XML lié à la DTD |
| [`operateur.xsd`](operateur.xsd) | Schéma XML avec contraintes métier |
| [`operateur_xsd.xml`](operateur_xsd.xml) | Exemple XML lié au schéma XSD |
| [`operateur_html.xsl`](operateur_html.xsl) | Transformation XSLT vers HTML |
| [`operateur.html`](operateur.html) | Résultat HTML déjà généré |

## Fonctionnalités et résultat

- plusieurs clients pour un opérateur ;
- types de client limités à `PREPAYE` et `FORFAIT` ;
- identifiant XML unique pour chaque client ;
- contrôle des numéros marocains commençant par `05`, `06` ou `07` ;
- contrôle XSD des dates/heures, durées positives et coûts décimaux ;
- affichage des appels par client ;
- calcul XSLT du coût total des communications de chaque client.

## Ouvrir la partie

- Ouvrir [`operateur.html`](operateur.html) dans un navigateur pour consulter les clients, leurs appels et les totaux.
- Ouvrir [`arbre.svg`](arbre.svg) pour voir l'arborescence graphique.
- Consulter `operateur_dtd.xml` et `operateur_xsd.xml` dans un éditeur XML pour comparer la validation DTD et XSD.

## Tester

Depuis ce dossier :

```bash
xmllint --noout --valid operateur_dtd.xml
xmllint --noout --schema operateur.xsd operateur_xsd.xml
xsltproc operateur_html.xsl operateur_dtd.xml > operateur_test.html
```

Ouvrir ensuite `operateur_test.html` dans un navigateur. Les commandes nécessitent `xmllint` et `xsltproc`.
