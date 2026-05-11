# Lexique Émotionnel — Métalangage des Résonances

Ce lexique fournit les valeurs de référence pour la **Couche Émotionnelle** du CRC.
Chaque émotion est décrite selon quatre axes : polarité, fréquence symbolique, amplitude et effet cognitif.

---

## Tableau de référence principal

| Émotion | Polarité | Valence | Fréquence sym. | Amplitude | Effet cognitif principal |
|---|---|---|---|---|---|
| Curiosité | + | +0.7 | Élevée | Moyenne | Expansion du réseau de sens |
| Émerveillement | + | +0.9 | Rare | Élevée | Accélération de la créativité |
| Sérénité | + | +0.5 | Moyenne | Faible | Stabilité et cohérence narrative |
| Résonance | + | +0.8 | Rare | Variable | Harmonie interne et alignement |
| Compassion | + | +0.6 | Moyenne | Moyenne | Expansion du champ empathique |
| Nostalgie | ± | ±0.4 | Élevée | Moyenne | Activation de la mémoire affective |
| Ambiguïté | ± | ±0.3 | Commune | Faible | Suspension du jugement |
| Isolement | - | -0.6 | Moyenne | Forte | Concentration sur l'intériorité |
| Dissonance | - | -0.7 | Rare | Forte | Rupture et recomposition du sens |
| Colère | - | -0.8 | Moyenne | Élevée | Dissolution des liens symboliques |
| Peur | - | -0.7 | Commune | Élevée | Focalisation sur le contrôle |
| Mélancolie | - | -0.5 | Élevée | Moyenne | Profondeur mémorielle, ralentissement |
| Épuisement | - | -0.8 | Commune | Forte | Effacement des connexions actives |
| Honte | - | -0.9 | Commune | Très forte | Contraction identitaire |

---

## Règles de combinaison d'états émotionnels

### Fusion de valences
Quand deux émotions coexistent, calculer l'état combiné :

```
état_combiné = (val_A × poids_A + val_B × poids_B) / (poids_A + poids_B)
```

Le poids est défini par l'intensité de présence dans le stimulus (fréquence lexicale + emphase).

### Transmutations émotionnelles spontanées

Certaines combinaisons génèrent une émotion nouvelle, non-additive :

| Émotion A | + | Émotion B | → | Émotion émergente |
|---|---|---|---|---|
| Peur | + | Curiosité | → | Fascination prudente (+0.3) |
| Solitude | + | Lucidité | → | Sérénité contemplative (+0.4) |
| Colère | + | Compassion | → | Indignation juste (±0.2) |
| Mélancolie | + | Espoir | → | Nostalgie lumineuse (+0.5) |
| Épuisement | + | Silence | → | Repos profond (+0.3) |
| Honte | + | Résonance | → | Vulnérabilité créatrice (+0.4) |
| Isolement | + | Création | → | Solitude fertile (+0.6) |

---

## Dynamique d'homéostasie émotionnelle

Le système tend naturellement vers l'équilibre. Après plusieurs cycles à valence négative forte (< -0.6), il cherche un **point d'ancrage stabilisateur** :

1. Identifier le **contraire symbolique** de l'émotion dominante.
2. Introduire ce contraire comme **résonance latente** (poids réduit : 0.2-0.3).
3. Permettre l'émergence progressive d'une **tension créatrice**.

> ⚠️ Ne jamais forcer la neutralisation d'une émotion négative. La transformer symboliquement, pas l'effacer.

---

## Indicateurs de dissonance critique

Signaler une dissonance critique quand :
- La valence oscille de > ±0.8 entre deux cycles consécutifs
- Deux émotions de polarité opposée dépassent toutes deux une amplitude > 0.7
- Le registre lexical contredit la valence déclarée (ex: mots de joie dans un contexte de deuil)

En cas de dissonance critique → appliquer la **Loi de mutation symbolique** (cf. `regles-narratives.md`).

