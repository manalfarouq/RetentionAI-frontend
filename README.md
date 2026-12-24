# RetentionAI : frontend

Interface pour les équipes RH : saisir le profil d'un salarié, voir son risque de départ et consulter les actions de rétention proposées.

Elle a besoin du [backend FastAPI](https://github.com/manalfarouq/RetentionAI-Backend), qui contient le modèle et appelle Gemini.

## Pages

| Page | Rôle |
|---|---|
| `Login.tsx` | connexion |
| `Home.tsx` | accueil |
| `Predictions.tsx` | formulaire, risque de départ et historique |
| `RetentionPlans.tsx` | plans de rétention |

Construit avec React 19, TypeScript, Vite 7, React Router et Tailwind CSS 3.

## Démarrage

Prérequis : Node.js 20 et le backend lancé sur le port 8001.

```bash
git clone https://github.com/manalfarouq/RetentionAI-frontend.git
cd RetentionAI-frontend
npm install
npm run dev
```

L'application s'ouvre sur `http://localhost:5173`. Pour une autre adresse d'API, créer un fichier `.env` avec `VITE_API_URL`.

Avec Docker, l'interface se lance depuis le dépôt du backend, dont le fichier Compose démarre l'ensemble.

## Limites

- Le jeton JWT est gardé dans `localStorage`, lisible par tout script de la page.
- Certaines valeurs non remplies dans le formulaire sont remplacées par des valeurs par défaut : le risque affiché en dépend.
- Pas de tests automatisés.
