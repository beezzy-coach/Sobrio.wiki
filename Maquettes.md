# Maquettes (wireframes) — Sobrio

Maquettes texte de départ. Les maquettes graphiques sont à réaliser par l'équipe (ticket SOB-047) et à ajouter ici.

## 1. Tableau de bord — `/tableau-de-bord`

```
┌──────────────────────────────────────────────────────────────────────┐
│ 🔌 Sobrio            Tableau de bord   Machines   Électricité bas C. │
├──────────────────────────────────────────────────────────────────────┤
│ Atelier de démo — 10/12/2026                    ◀ [ 10/12/2026 ] ▶   │
│ ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐          │
│ │ Conso jour │ │ Hors horai.│ │ CO2 émis   │ │ Machines   │          │
│ │ 2 140 kWh  │ │  310 kWh   │ │  92 kg     │ │ 5 en prod. │          │
│ └────────────┘ └────────────┘ └────────────┘ └────────────┘          │
│ Consommation par heure (kWh)                                         │
│ ▁▁▁▁▁▂▆▇▇█▇▇▆▇▇▇▇▇▆▅▂▁▁▁                                              │
│ Par machine : Machine | Énergie | Dont à vide                        │
└──────────────────────────────────────────────────────────────────────┘
```

## 2. Machines — `/machines`

Tableau : code, nom, puissance actuelle, nominale, badge d'état (En production / À vide / À l'arrêt / Pas de mesure). Filtres atelier et état (SOB-002). Un clic ouvre la fiche machine (SOB-005).

## 3. Fiche machine — `/machines/:id` (SOB-005)

Courbe de puissance 24 h / 7 jours, lignes de référence nominale et à vide, énergie du jour, bouton « Exporter » (SOB-040).

## 4. Électricité bas carbone — `/carbone`

Histogramme g CO2/kWh par heure, encart « Meilleur créneau » avec choix de durée (SOB-023).

## 5. Alertes — `/alertes` (SOB-025)

Liste des alertes ouvertes puis acquittées : machine, type, durée, kWh perdus, bouton « Acquitter » avec commentaire.

## 6. Page 404 (SOB-001)

« Court-circuit ! ⚡ Cette page n'existe pas. » + bouton vers le tableau de bord.
