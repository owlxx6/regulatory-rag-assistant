# Sprints

Plan révisé le 4 octobre 2026, état mis à jour le 14 décembre 2026. Le plan initial était
calendaire sur trois semaines ; il est caduc. Le travail restant était une clôture : mesurer,
décider, documenter.

**État.** Le sprint A est livré. Le sprint B est livré, sauf la capture de démonstration (B5).
Le sprint C reste fermé, comme prévu.

**Ce qui est livré.** Ingestion complète (11 documents, 796 pages, 1 616 chunks), cinq
configurations de recherche mesurées sur 56 questions annotées à la main, génération contrainte
avec vérification programmatique des citations, API FastAPI en streaming, démonstration
Streamlit, 63 tests, intégration continue verte, démarrage vérifié depuis un clone vierge.

---

## Sprint A — Mesurer · livré

**Objectif.** Remplir le tableau de résultats du README avec des chiffres produits par
`evaluer.py`.

| # | Tâche | État |
|---|---|---|
| A1 | Annoter les 41 questions dans-corpus | ✅ 56/56 annotées, hors-corpus compris |
| A2 | Lancer `evaluer.py` sur les cinq configurations | ✅ |
| A3 | Remplir le tableau du README, versionner le JSON de résultats | ✅ |
| A4 | Trancher l'arbitrage reranking sur le gain de recall mesuré | ✅ modèle léger retenu |
| A5 | Vérifier le démarrage depuis un clone vierge | ✅ |

**A4, tranché sur les chiffres.** Le modèle prescrit (`bge-reranker-v2-m3`, 568 M) atteint
0,561 de recall@5 en 60 s ; le modèle léger (`mmarco-mMiniLMv2-L12`, 118 M) 0,610 en 9,3 s.
Deux questions d'écart sur 41 : la qualité est indiscernable, la latence ne l'est pas. Le détail
est dans [`decisions.md`](decisions.md).

---

## Sprint B — Clôturer la v1 · livré sauf B5

**Objectif.** Rendre le projet présentable et vérifié de bout en bout.

| # | Tâche | État |
|---|---|---|
| B1 | Renseigner la clé du fournisseur de génération | ✅ Groq, palier gratuit |
| B2 | Premier appel réel de la chaîne de génération | ✅ |
| B3 | Mesurer le taux d'abstention sur les 15 questions hors-corpus | ✅ 1,00 (Qwen), 0,93 (gpt-oss) |
| B4 | Vérifier le taux de citation valide sur les questions dans-corpus | ✅ 1,00 (Qwen) |
| B5 | Capture ou GIF de démonstration pour le README | ⬜ à faire |
| B6 | Ligne de CV chiffrée, à partir de `evaluation/resultats/` | ✅ |

**Reste B5.** Une capture de la démonstration Streamlit montrant une réponse citée et une
abstention, placée en tête du README.

---

## Sprint C — Agent avec outils · fermé

À n'ouvrir que si les sprints A et B sont intégralement livrés. Le cahier des charges le
désignait déjà comme sacrifiable.

| # | Tâche | Charge |
|---|---|---|
| C1 | Portefeuille de crédit synthétique en base | 2 h |
| C2 | Outil `requete_sql` en lecture seule, avec validation de la requête générée | 3 h |
| C3 | Boucle d'agent, sélection entre recherche documentaire et SQL | 4 h |
| C4 | Évaluation sur 15 questions mixtes, mise à jour du README | 2 h |

**Fini quand.** Les 15 questions mixtes sont évaluées et le résultat figure au README.

**Un RAG mesuré sans agent vaut mieux qu'un agent non mesuré.** Ce sprint reste fermé ; le
README le mentionne comme piste.

---

## Critères d'acceptation — état mesuré

| Critère | Seuil | Mesuré | État |
|---|---|---|---|
| Recall@5 | ≥ 0,80 | 0,610 (hybride + reranking léger) | ❌ cause chiffrée : 0,52 sur les passages anglais contre 0,89 sur les français |
| Gain du reranking vs vectoriel seul | ≥ +10 points | +9,8 points (4 questions sur 41) | ❌ seuil situé entre deux valeurs atteignables sur 41 questions |
| Latence hors génération | < 2 s | 184 ms (vectoriel), 9,3 s (reranking léger) | ❌ avec reranking, cause matérielle (CPU) |
| Abstention correcte hors-corpus | ≥ 0,90 | 1,00 (Qwen), 0,93 (gpt-oss-120b) | ✅ |
| Réponses avec citation vérifiable | 100 % | 1,00 (Qwen, 35/35) | ✅ |
| Démarrage depuis un dépôt vierge | `docker compose up` + 1 commande | vérifié depuis un clone neuf | ✅ |

Trois critères atteints, trois manqués. Chacun des trois manqués a une cause identifiée et
mesurée ; aucun n'est ignoré.

---

## Ce qui ne sera pas fait

Décidé explicitement, et mentionné comme piste dans le README plutôt que laissé en suspens :
authentification et multi-utilisateurs, passage à l'échelle au-delà de quelques milliers de
chunks, affinage de modèle, reranking quantifié en ONNX, colonnes `tsvector` séparées par
langue. Cette dernière piste est désormais justifiée par la mesure : 37 points d'écart de
recall@5 entre passages français et anglais.
