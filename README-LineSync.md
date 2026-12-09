# LineSync

**Système intelligent de surveillance et d'optimisation en temps réel d'une ligne de production industrielle**

Projet réalisé dans le cadre du chapitre 2 : *De l'idéation à la conception d'une application intelligente* (ESSECT, 2e année, 2026).

---

## Étape 1 : du problème à l'idée

- **Problème** : sur une ligne de production, un retard à un poste (panne, ralentissement, absence d'un opérateur, rupture de matière) se propage aux postes suivants. Le chef de ligne réagit souvent trop tard et réorganise les tâches à la main, avec une vision partielle de la situation. Résultat : retards de livraison, temps morts, surcharge de certains opérateurs.
- **Cible** : responsables de production, chefs de ligne et directeurs d'usine de PME industrielles (agroalimentaire, textile, électronique, conditionnement).
- **Solution** : LineSync surveille la ligne en continu, détecte les retards et les goulots d'étranglement, puis propose une réorganisation des tâches et des opérateurs, validée par le chef de ligne avant application.
- **Nom** : *LineSync*, car il synchronise les postes et les opérateurs pour garder la ligne fluide.

## Étape 2 : fonctionnalités et originalité

1. **Surveiller et détecter** : suivi en temps réel de la cadence, des arrêts et des écarts par rapport au planning, avec alerte sur les risques de retard.
2. **Réorganiser** : proposer une réaffectation des tâches et des opérateurs (renfort sur un poste, rééquilibrage de la charge, réordonnancement des ordres de fabrication).
3. **Vérifier et expliquer** : contrôler que chaque proposition respecte les habilitations, la sécurité et le temps de travail, et expliquer la raison de chaque changement.

**Originalité** : contrairement à un simple tableau de bord, LineSync ne se contente pas d'afficher les problèmes, il **propose des solutions concrètes** à partir des compétences réelles des opérateurs et des règles de l'usine, avec un contrôle de conformité et une décision finale humaine.

## Étape 3 : approche IA

**Choix : multi-agents + RAG (avec des modules d'optimisation classiques)**

- **RAG** : récupère les procédures, les règles de sécurité, les habilitations par poste, les conventions de temps de travail et l'historique des incidents.
- **Multi-agents** : trois missions spécialisées (surveillance, planification, contrôle) qui se coordonnent.
- **Justification** : le projet demande à la fois des connaissances spécifiques (RAG), des actions sur des données en continu (agents) et des rôles complémentaires (multi-agents).
- **Point d'attention** : la détection en temps réel repose sur des algorithmes rapides (règles, statistiques, solveur d'optimisation), pas sur un modèle de langage, qui intervient pour raisonner sur les contraintes et expliquer les décisions. Une approche à agent unique reste possible pour un prototype.

## Étape 4 : données, connaissances et outils

| Données | Source | Utilité |
|---|---|---|
| Cadence, arrêts, pannes | Capteurs, machines (IoT), système MES | Détecter les retards |
| Ordres de fabrication, planning | ERP / planning de production | Comparer prévu et réel |
| Compétences, habilitations, présence | Base RH / planning des équipes | Affecter les bons opérateurs |
| Procédures, sécurité, règles de travail | Documents de l'usine (RAG) | Respecter les règles |
| Historique des incidents | Journal de production | Anticiper les problèmes |

- **Modèle IA** : un modèle de langage (GPT, Gemini ou Claude) pour raisonner, justifier et rédiger les alertes.
- **Outils** : lecture des données de production, solveur d'optimisation de planning, recherche documentaire (RAG), notifications au chef de ligne.

## Étape 5 : schéma de fonctionnement

```
Entrées : données des capteurs, planning, présence et compétences des opérateurs
        ↓
Agent surveillant : détecte les écarts, les goulots, estime le retard et le risque
        ↓
Agent planificateur : consulte le RAG (habilitations, règles) et propose
                      une réorganisation des tâches et des opérateurs
        ↓
Agent contrôleur : vérifie sécurité, habilitations, temps de travail, charge ;
                   renvoie au planificateur si une règle n'est pas respectée
        ↓
Validation humaine (chef de ligne) → Réorganisation appliquée + journal des décisions
```

## Étape 6 : scénario concret

Une ligne de conditionnement de jus de fruits compte 6 postes. Données fictives.

1. Le **surveillant** détecte que le poste 3 (étiquetage) tourne à 70 % de sa cadence. Un retard de 12 minutes est prévu d'ici la fin du poste, avec risque de retard sur une commande.
2. Le **planificateur** consulte les compétences : un opérateur du poste 5, habilité à l'étiquetage, a un temps libre. Il propose de le déplacer en renfort sur le poste 3 pendant 30 minutes.
3. Le **contrôleur** vérifie l'habilitation, le temps de travail et la sécurité, puis valide la proposition.
4. Le **chef de ligne** reçoit l'alerte, lit la justification, accepte la proposition et la ligne retrouve sa cadence.

*Exemple de résultat* : « Poste 3 en retard de 12 min. Proposition : déplacer l'opérateur A du poste 5 vers le poste 3 pendant 30 min (habilitation étiquetage valide). Retard estimé après action : 2 min. »

## Étape 7 : contraintes et responsabilité

**Contrainte technique ou économique** : la décision doit être rapide, les capteurs peuvent fournir des données incomplètes ou erronées, et les appels répétés aux modèles IA augmentent les coûts.
*Mesures* : utiliser des algorithmes légers pour la détection, appeler le modèle de langage seulement en cas d'incident, prévoir un mode dégradé (alerte simple) si les données sont indisponibles.

**Enjeu éthique** : un système qui réaffecte des opérateurs peut menacer leur sécurité (poste non habilité, surcharge), servir à une surveillance excessive des personnes, ou imposer des décisions injustes.
*Mesures* :
- vérification systématique des habilitations et des règles de sécurité avant toute proposition ;
- validation humaine obligatoire : l'IA propose, le chef de ligne décide ;
- surveillance centrée sur la ligne et non sur le contrôle individuel des performances ;
- répartition équitable de la charge entre opérateurs ;
- protection des données personnelles et journal des décisions pour permettre l'explication et la contestation.

## Checklist finale

- [x] Problème, cible et solution nommée
- [x] Trois fonctionnalités et une valeur ajoutée
- [x] Approche IA adaptée et justifiée
- [x] Données, sources et outils identifiés
- [x] Schéma (entrées, rôles, interactions, résultat)
- [x] Scénario concret
- [x] Contrainte et enjeu éthique avec mesures

---

*Auteur : [Votre nom] — ESSECT, 2e année, 2026*
