# TP3 EF : couplage Navier-Stokes / Température

Exemples make


make                          # affiche l'aide
make all                      # q1, q2, q3, q4 puis figures

# Q1 : validation (Newton + erreurs), K = 2 (P2-P1-P2) ou 3 (P3-P2-P3), maillage n x n
make q1                       # K=2, N=16
make q1 K=3                   # P3-P2-P3
make q1 K=3 N=32              # P3-P2-P3 sur un maillage 32 x 32

# Q2 : convergence, n = NMIN, 2*NMIN, ..., NMAX (h = 1/n)
make q2                       # k = 2 et k = 3, h de 1/4 à 1/128
make q2-k2                    # k = 2 seulement
make q2-k3                    # k = 3 seulement (long)
make q2-k3 NMAX=64            # k = 3 plus rapide, h de 1/4 à 1/64
make q2 NMIN=8 NMAX=32        # les deux ordres, h de 1/8 à 1/32

# Q3 : effet de la viscosité (k = 2, nu de 1 à 1e-4)
make q3                       # h de 1/8 à 1/64
make q3 NMIN=16 NMAX=128      # maillages plus fins

# Q4 : cavité
make q4                       # nu = 0.1, maillage 64 x 64
make q4 N=128                 # maillage plus fin
make q4 NU=0.01 N=128         # autre viscosité

# Figures (à partir de results/)
make figures                  # figures/q2_convergence.png, q3_viscosity.png, q4_cavity_nu*.png

# Archive et nettoyage
make zip                      # TP3-EF.zip
make zip ZIP=rendu_TP3.zip    # autre nom d'archive
make clean                    # supprime results/, figures/ et l'archive

# Autres options : exécutables FreeFem++ / python
make q1 FF=FreeFem++ FFOPT="-v 1"
make figures PY=python

NB: En q2 à k=3, le code met longtemps à s'éxecuter, c'est normal.

