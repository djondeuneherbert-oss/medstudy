# MedStudy v1
Premier environnement complet de démonstration : accueil, cours, QCM, cas cliniques et progression.

## Connexion réelle
La structure Supabase est dans `supabase/schema.sql`.
Pour activer les comptes réels :
1. créer un projet Supabase ;
2. exécuter le SQL ;
3. créer `.env.local` depuis `.env.example` ;
4. renseigner URL et clé anon ;
5. `npm install` puis `npm run dev`.

La prochaine intégration branchera les pages sur Supabase Auth et PostgreSQL, puis ajoutera l'espace administrateur.
