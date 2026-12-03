# WeHighTech

[WeHighTech](https://wehightech.com) accompagne les équipes qui conçoivent et font évoluer des systèmes critiques, avec des prestations de tech lead, d’architecture logicielle et d’intégration de l’IA.

Le site présente en français et en anglais les services, les études de cas, les références clients et les moyens de prendre contact. Les études de cas couvrent notamment l’assurance-crédit chez Cartan Trade et le risque de contrepartie chez Société Générale.

La section IA présente des ressources publiques de Riadh MNASRI, dont Agent Studio, sa formation pratique Claude Code et Terraform Change Review.

## Démarrage local

```bash
npm ci
npm run dev
```

Ouvrir [localhost:5055/fr](http://localhost:5055/fr) ou [localhost:5055/en](http://localhost:5055/en). Pour tester l’envoi du formulaire, définir `RESEND_API_KEY` dans `.env.local`.

## Vérifications

```bash
npm run lint
npm run build
```

Le site utilise Next.js, TypeScript, Tailwind CSS et Framer Motion. Il est hébergé sur Vercel.
