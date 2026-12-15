# Tunisian Tec

Blog de tutoriels tech pour débutants, construit avec Jekyll et publié sur GitHub Pages.

## Prérequis

- Ruby 3.2 ou plus
- Bundler

## Lancer le site en local

```bash
bundle install
bundle exec jekyll serve --baseurl ""
```

Le site est alors disponible sur http://localhost:4000.

## Structure

- `_posts/` : articles au format Markdown
- `_layouts/` : gabarits HTML
- `assets/css/custom.css` : styles personnalisés
- `.github/workflows/pages.yml` : build et déploiement automatiques sur GitHub Pages

## Publier un article

Ajoute un fichier dans `_posts/` nommé `AAAA-MM-JJ-titre.md` avec ce front matter :

```yaml
---
layout: post
title: "Titre de l'article"
date: 2026-06-12
author: Slim Ben Said
categories: [linux, débutant]
description: "Résumé court pour l'accueil et le référencement."
---
```

Un push sur `main` reconstruit et déploie automatiquement le site.
