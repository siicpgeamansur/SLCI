# SLCI – Simulateurs interactifs pour les Sciences de l'Ingénieur

Collection d'interfaces web interactives pour visualiser et comprendre les notions de **Systèmes Linéaires Continus et Invariants (SLCI)** et de **capteurs / actionneurs**, en classes préparatoires (CPGE – SII).

Aucune installation : chaque outil s'ouvre directement dans le navigateur. Toutes les pages suivent la même présentation (Ateliers, Activité, Cours, Quiz, Aide, thème sombre) et renvoient au [catalogue général](https://siicpgeamansur.github.io/).

---

## Sommaire

- [Automatique et asservissements](#automatique-et-asservissements)
- [Capteurs](#capteurs)
- [Énergie et actionneurs](#énergie-et-actionneurs)
- [Utilisation en local](#utilisation-en-local)
- [Contribuer](#contribuer)

---

## Automatique et asservissements

| Outil | Description |
|---|---|
| [Réponse temporelle du second ordre et abaques](https://siicpgeamansur.github.io/SLCI/abaques_reponse_echelon_unitaire.html) | Visualiser le lien entre les abaques et la réponse d'un système du second ordre à un échelon unitaire. |
| [Identification temporelle](https://siicpgeamansur.github.io/SLCI/identification_temporelle.html) | Identification temporelle d’une FT (1er et 2nd ordre) en fonction d’une réponse temporelle. |
| [Identification fréquentielle](https://siicpgeamansur.github.io/SLCI/identification_frequentielle.html) | Identifier un premier ou un second ordre à partir d'un diagramme de Bode : réponse harmonique, asymptotes, ajustement. |
| [Calcul FTBF](https://siicpgeamansur.github.io/SLCI/calcul_ftbf.html) | Calculer les FTBF de différentes fonctions de transfert. |
| [Diagramme de Bode](https://siicpgeamansur.github.io/SLCI/Bode.html) | Tracer le diagramme de Bode d'un produit de fonctions de transfert et lire les marges de stabilité (gain et phase). |
| [Etude des pôles](https://siicpgeamansur.github.io/SLCI/etude_poles.html) | Visualisation des pôles dans le domaine complexe et temporelle. |
| [Stabilité d'une FT](https://siicpgeamansur.github.io/SLCI/stabilite_ft.html) | Choisir la bonne méthode pour conclure sur la stabilité : Bode de la FTBO et marges (critère du revers), critère des signes puis étude des pôles de la FTBF, critère de Routh (hors programme) et intérêt du Bode de la FTBF. 14 exemples cliquables avec réponses à un Dirac, un échelon et une rampe, et un quiz de 46 questions. |
| [Non linearités](https://siicpgeamansur.github.io/SLCI/non_linearites.html) | Etude des non-linéarités. |
| [Linéarisation, matrisation](https://siicpgeamansur.github.io/SLCI/linearisation_matrisation_slci.html) | Ecriture matricielle d’un système et la linéarisation autour d’un point d’équilibre. |
| [Performances des SLCI](https://siicpgeamansur.github.io/SLCI/performances.html) | Rappels des performances et expérimentations des formules pour bien les assimiler . |
| [Correcteurs P, PI et PID](https://siicpgeamansur.github.io/SLCI/asservissement_P_PI_PID.html) | Observer l'effet des correcteurs proportionnel, intégral et dérivé sur un asservissement. |
| [Correcteurs SLCI : vision physique](https://siicpgeamansur.github.io/SLCI/correcteurs_SLCI_vision_physique.html) | Comprendre ce que fait chaque correcteur (P, I, PI, PD, PID, avance de phase) sur la stabilité, la précision et la rapidité. Simulateur avec réponse temporelle, dérivée de l'erreur, contribution de chaque action à la commande et Bode de la FTBO avec marges. Inclut les démarches de réglage pas à pas, un quiz, un mode examen chronométré et un exercice type concours sur le PI. Thème clair ou sombre. |
| [Réglages de correcteurs](https://siicpgeamansur.github.io/SLCI/reglage_correcteurs.html) | Méthodes de réglage des différents type de correcteur. |
| [Correcteurs numérique](https://siicpgeamansur.github.io/SLCI/correcteurs_numeriques.html) | Les SLCI dans la vraie vie sont discrets et non continus. |
| [CAN, CNA et récurrences](https://siicpgeamansur.github.io/SLCI/CAN_CNA.html) | Chaîne numérique : échantillonnage, quantification, théorème de Shannon, bloqueur d'ordre zéro, discrétisation d'Euler et correcteur PI numérique. |
| [IA](https://siicpgeamansur.github.io/SLCI/ia.html) | L’IA pour asservir l’impossible. |

## Capteurs

| Outil | Description |
|---|---|
| [Capteurs](https://siicpgeamansur.github.io/SLCI/capteurs.html) | Quatre onglets : [potentiomètre rotatif](https://siicpgeamansur.github.io/SLCI/capteurs.html#pot) (pont diviseur, sensibilité), [codeur incrémental](https://siicpgeamansur.github.io/SLCI/capteurs.html#inc) (signaux, vitesse, quadrature), [codeur absolu](https://siicpgeamansur.github.io/SLCI/capteurs.html#abs) (binaire et code Gray) et [jauge de contrainte et pont de Wheatstone](https://siicpgeamansur.github.io/SLCI/capteurs.html#pont) (conditionnement d'un capteur résistif). |

## Énergie et actionneurs

| Outil | Description |
|---|---|
| [Alimentation réglable AC ou DC](https://siicpgeamansur.github.io/SLCI/alimentation_elec.html) | Principe d'une alimentation réglable en alternatif ou en continu. |
| [Moteurs électriques](https://siicpgeamansur.github.io/SLCI/moteurs_electriques.html) | Fonctionnement et caractéristiques des moteurs électriques. |
| [Identification d'une MCC](https://siicpgeamansur.github.io/SLCI/identification_mcc.html) | Identification des paramètres d'un moteur à courant continu (MCC). |

---

## Utilisation en local

```bash
git clone https://github.com/siicpgeamansur/SLCI.git
cd SLCI
```

Ouvrez ensuite le fichier `.html` de votre choix dans un navigateur récent (Chrome, Firefox, Edge, Safari).

## Contribuer

Les suggestions, corrections et idées de nouveaux simulateurs sont les bienvenues : ouvrez une [issue](https://github.com/siicpgeamansur/SLCI/issues) ou proposez une *pull request*.
