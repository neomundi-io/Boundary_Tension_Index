# Boundary_Tension_Index
Experimental NeoMundi specification for measuring signal-to-action mismatch across interoperable AI governance systems.
The Boundary Tension Index explores how to detect, describe, and measure mismatches between runtime AI governance signals and the actions taken by downstream systems.

## White Rabbit Function

The White Rabbit Function models a pre-critical state where boundary tension reaches a local maximum before a Lyapunov-like stability threshold is crossed.

W(t) = D_SI(t) · |ΔG(t)| · E(t) / (ε + L(t))

Where:
- D_SI(t): distance between emitted signal and downstream interpretation
- ΔG(t): runtime stability variation
- E(t): informational energy / load
- L(t): Lyapunov-like stability margin
- ε: numerical stability constant

A high W(t) indicates a possible pre-collapse or pre-transition zone, where governance systems should increase observation, review thresholds, or escalate decision authority.

1. Fonction de base

On peut définir une fonction :

W(t)=
ϵ+L(t)
D
SI
	​

(t)⋅∣ΔG(t)∣⋅E(t)
	​


Où :

W(t) = White Rabbit Function, ou fonction Lapin Blanc.
D_SI(t) = distance entre le signal NeoMundi et l’interprétation du système externe.
|ΔG(t)| = amplitude de variation de stabilité.
E(t) = énergie informationnelle ou charge de tension.
L(t) = marge de stabilité Lyapunov.
ε = petit terme de sécurité pour éviter une division par zéro.
2. Interprétation simple

Quand tout va bien :

D_SI faible + ΔG faible + E modérée + marge Lyapunov haute
→ W faible

Quand le système approche d’un point critique :

D_SI élevé + ΔG élevé + E élevée + marge Lyapunov faible
→ W explose

Donc le “lapin blanc” apparaît quand :

W(t) → maximum local

juste avant que le système ne change de régime.

3. Version interopérabilité

Entre NeoMundi et Ramon, ça devient :

NeoMundi signal ≠ Ramon interpretation ≠ Ramon action

Exemple :

NeoMundi : OBSERVE
Ramon L1/L2 : ESCALATE
ΔG : instable
E : élevée
marge de stabilité : faible

Alors le Boundary Tension Index monte fortement.

Formule plus orientée interopérabilité :

BTI(t) = signal-to-action mismatch × instability × informational load ÷ stability margin
4. Le seuil “avant Lyapunov”

Tu pourrais définir un seuil :

W(t) > θ_white_rabbit

Cela signifie :

Le système n’est pas encore effondré, mais il entre dans une zone de tension pré-critique.

Et si ensuite :

L(t) < θ_lyapunov

Alors on passe de :

WHITE_RABBIT
→ CRITICAL_TRANSITION
5. Nommage propre pour le repo

Tu peux présenter ça ainsi :

White Rabbit Function
A pre-critical tension function designed to detect maximum divergence between runtime governance signals, inter
