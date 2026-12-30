# Portfolio — Halima Ghannoum

Mon site personnel : qui je suis, mes expériences, mes projets et comment me contacter.

👉 **Voir le site : https://hghannoum2002.github.io/My_portfolio/**

Ingénieure diplômée de l'École des Mines de Saint-Étienne (double diplôme avec l'Université Libanaise), je travaille sur du développement web, de la donnée et de l'embarqué. Ce portfolio regroupe tout ça au même endroit.

---

## Ce qu'on trouve sur le site

- **À propos** : mon parcours en quelques lignes
- **Expérience** : mes stages et mon alternance (Portalp, Mines Saint-Étienne, Telepaty, Aecenar, Radicalx)
- **Projets** : une sélection avec un lien vers chaque repo GitHub
- **Compétences** : frontend, backend, données, outils
- **Formation & langues**
- **Contact** : email, LinkedIn, GitHub

Le site est responsive : il s'adapte au téléphone, avec un menu mobile.

## Technologies

- [React](https://react.dev) + [TypeScript](https://www.typescriptlang.org)
- [Vite](https://vite.dev) pour le développement et le build
- CSS écrit à la main, sans framework
- Déploiement sur **GitHub Pages** avec [gh-pages](https://www.npmjs.com/package/gh-pages)

## Lancer le projet en local

Il faut [Node.js](https://nodejs.org) installé.

```bash
git clone https://github.com/hghannoum2002/My_portfolio.git
cd My_portfolio
npm install
npm run dev
```

Ensuite ouvrir l'adresse affichée dans le terminal (en général `http://localhost:5173/My_portfolio/`).

## Mettre le site à jour

```bash
npm run deploy
```

Cette commande fait le build puis publie le dossier `dist/` sur la branche `gh-pages`. Le site en ligne se met à jour au bout d'une minute environ.

## Structure

```
My_portfolio/
├── public/          # photos et favicon
├── src/
│   ├── App.tsx      # le contenu du site (sections, projets, expériences)
│   ├── App.css      # tout le style
│   ├── index.css    # reset de base
│   └── main.tsx     # point d'entrée React
├── index.html
└── vite.config.ts   # base: '/My_portfolio/' pour GitHub Pages
```

Pour ajouter un projet, il suffit de compléter le tableau `projects` au début de `src/App.tsx`.

## Contact

- 📧 gghannoum.halima@gmail.com
- 💼 [LinkedIn](https://www.linkedin.com/in/halima-ghannoum/)
- 🐙 [GitHub](https://github.com/hghannoum2002)
