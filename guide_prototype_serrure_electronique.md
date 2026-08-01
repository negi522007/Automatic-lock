# Guide de prototypage — Serrure électronique à badge

## Objectif
Valider le fonctionnement électronique et mécanique du système sur breadboard, et collecter toutes les mesures nécessaires avant de commencer la modélisation 3D des pièces (boîtier + mécanisme de loquet).

---

## 1. Liste des composants nécessaires

| Composant | Quantité | Rôle |
|---|---|---|
| Arduino Uno | 1 | Microcontrôleur central |
| Module RFID RC522 | 1 | Lecture des badges |
| Badges/tags RFID | 2-3 | Identifiants autorisés |
| Servomoteur SG90 | 1 | Actionne le loquet |
| Buzzer passif | 1 | Confirmation sonore |
| LED rouge | 1 | Accès refusé |
| LED verte | 1 | Accès autorisé |
| Résistances 220Ω | 2 | Protection des LEDs |
| Câbles Dupont (M-F et M-M) | ~20 | Connexions |
| Breadboard | 1 | Prototypage sans soudure |

⚠️ **Important** : le RC522 fonctionne en **3.3V**, pas en 5V. Ne jamais l'alimenter en 5V, tu risques de le griller.

---

## 2. Câblage sur breadboard

### RC522 → Arduino Uno (bus SPI)

| Pin RC522 | Pin Arduino |
|---|---|
| SDA (SS) | D10 |
| SCK | D13 |
| MOSI | D11 |
| MISO | D12 |
| IRQ | non connecté |
| GND | GND |
| RST | D9 |
| 3.3V | 3.3V |

### Servomoteur SG90 → Arduino Uno

| Pin servo | Pin Arduino |
|---|---|
| Signal (orange/jaune) | D6 (pin PWM) |
| VCC (rouge) | 5V |
| GND (marron/noir) | GND |

### Buzzer et LEDs

| Composant | Pin Arduino |
|---|---|
| Buzzer (+) | D8 |
| LED verte (+ résistance 220Ω) | D7 |
| LED rouge (+ résistance 220Ω) | D5 |

**Étape de validation** : avant de brancher quoi que ce soit à l'Arduino, vérifie chaque connexion à l'œil deux fois. Une inversion sur le RC522 (notamment 3.3V/5V) peut l'endommager définitivement.

---

## 3. Code Arduino — logique à implémenter

Structure générale du programme :

1. **Initialisation** : démarrage du bus SPI, du module RC522, attache du servo, définition des pins LEDs/buzzer.
2. **Boucle principale** :
   - Attendre la présence d'un badge.
   - Lire l'UID (identifiant unique) du badge.
   - Comparer cet UID à une liste d'UID autorisés (stockée dans le code pour l'instant).
   - Si autorisé : LED verte + bip court + rotation du servo en position "déverrouillé".
   - Si refusé : LED rouge + bip long/répété, servo reste en position "verrouillé".
3. **Retour automatique** : après un délai (ex. 5 secondes), le servo revient en position "verrouillé".

*Je peux te fournir le code complet dès que tu es prêt à passer à cette étape — dis-le-moi.*

---

## 4. Détermination de l'angle et de la course du servo

Une fois le câblage et le code fonctionnels :

1. Fixe temporairement un petit bras (ou une simple pièce en carton) sur l'axe du servo pour visualiser sa rotation.
2. Teste différentes positions (`servo.write(angle)`) pour trouver :
   - L'angle en position **verrouillée**.
   - L'angle en position **déverrouillée**.
3. **Note précisément ces deux valeurs** (en degrés) — elles définiront la forme et la course de la came que tu modéliseras ensuite.

---

## 5. Prise de mesures sur l'armoire

À faire directement sur place, avec un mètre ou un pied à coulisse si possible :

- Épaisseur de la porte de l'armoire.
- Espace disponible entre la porte et le cadre (dormant).
- Distance entre le bord de la porte et l'endroit où tu veux fixer le mécanisme.
- Épaisseur du cadre à l'endroit où la gâche (réceptacle du loquet) sera fixée.
- Espace intérieur disponible pour loger le boîtier électronique (longueur x largeur x hauteur).

Prends des photos de la zone en complément des mesures — utile pour vérifier les proportions plus tard pendant la modélisation.

---

## 6. Croquis papier du mécanisme

Avant d'ouvrir un logiciel 3D, dessine à la main (papier quadrillé conseillé) :

- La position du servo par rapport au loquet.
- La forme de la came fixée sur l'axe du servo.
- Le trajet du loquet (coulissant en ligne droite, généralement) entre position verrouillée et déverrouillée.
- Les points de fixation du mécanisme sur le boîtier/la porte.

Indique les mesures que tu as prises à l'étape 5 directement sur ce croquis.

---

## 7. Checklist avant de passer à la modélisation

- [ ] Câblage testé et fonctionnel sur breadboard
- [ ] Code Arduino validé (lecture badge + décision autorisé/refusé)
- [ ] Angle verrouillé et angle déverrouillé du servo notés
- [ ] Mesures de l'armoire prises (porte, cadre, espace intérieur)
- [ ] Croquis papier du mécanisme réalisé
- [ ] Dimensions exactes des composants (RC522, servo, buzzer) mesurées au pied à coulisse

Une fois toutes ces cases cochées, tu as toutes les informations nécessaires pour modéliser sans avoir à revenir en arrière.
