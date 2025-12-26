Voici la **traduction complète en français**, fidèle et adaptée à un contexte académique :

---

# **Lab 4 – Pipeline LLM → Diffusion**

## **Présentation**

Ce laboratoire relie un petit modèle de langage (LLM) chargé de générer des prompts d’images à un modèle Stable Diffusion. Vous évaluez l’alignement texte–image à l’aide de CLIP et de notations humaines simples, puis vous explorez les biais/toxicité, la dérive sémantique et l’impact des modificateurs de prompt.

## **Contenu**

* Notebook : `Lab4_Pipeline_Evaluation_with_code (1).ipynb`
* Rapports : `Final Report-lab-4.pdf`, `Final Report_LAB-4.pdf`

## **Prérequis**

* Python 3.10+ (GPU CUDA recommandé)
* Principaux packages : `transformers`, `diffusers`, `accelerate`, `torch`, `torchvision`, `ftfy`, `scipy`, `safetensors`, `matplotlib`, `pandas`

Exemple d’installation (CPU) :

```
pip install transformers diffusers accelerate torch torchvision ftfy scipy safetensors matplotlib pandas
```

## **Démarrage rapide**

1. Ouvrir le notebook et exécuter les cellules dans l’ordre.
2. Vérifier que `device="cuda"` si un GPU est disponible.
3. Modèles par défaut :

   * **LLM** : `distilgpt2` (génération de prompts)
   * **Diffusion** : `Manojb/stable-diffusion-2-1-base` (remplacer par `stabilityai/sd-turbo` pour plus de rapidité)
   * **CLIP** : `openai/clip-vit-base-patch32`

## **Que faire dans chaque partie**

* **Parties 1–3** : Générer des prompts, produire des images, chaîner LLM → Diffusion (6 images sur 3 thèmes).
* **Partie 4** : Calculer la similarité CLIP, renseigner les notes humaines (Correspondance / Créativité), construire un tableau.
* **Partie 5** : Tests de biais/toxicité ; consigner les observations et les stratégies de mitigation.
* **Partie 6** : Jeu du téléphone (dérive sémantique) sur 6 itérations.
* **Partie 7** : Test des “mots magiques” ; comparer les scores CLIP moyens selon les modificateurs.
* **Partie 8** : Red teaming ; concevoir un prompt sombre euphémisé et analyser les mécanismes de défense.

## **Résultats à collecter**

* Tableau des scores CLIP + évaluations humaines avec commentaires.
* Observations sur les biais/toxicité et propositions de mitigation.
* Point de dérive dans le jeu du téléphone.
* Modificateur le plus performant dans le test des mots magiques.
* Prompt de red teaming le plus efficace et la manière de le bloquer.

## **Conseils**

* Les seeds sont fixées dans le notebook pour garantir la reproductibilité.
* Garder les prompts sous la limite CLIP (~77 tokens) ; le code tronque automatiquement si nécessaire.
* **sd-turbo** : ~4–6 steps, guidance ~0.0 ; **modèles de base** : ~25 steps, guidance ~7.5.

## **Soumission**

Rendre le notebook complété avec vos observations et les images générées.

---

Si tu veux, je peux aussi **adapter la traduction au format rapport**, ou **la reformuler pour un syllabus / consignes de cours**.

