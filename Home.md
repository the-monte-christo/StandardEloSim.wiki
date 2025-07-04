# Elo Simulator Wiki

Dieses Wiki fasst alle relevanten Parameter und hartkodierten Werte des **StandardEloSim** zusammen.

---

## 1. Klassen und ihre Parameter

### 1.1 Player

```python
__init__(self, name: str, elo: float = 1200.0, talent: float = 1200.0)
```

- **name**: Spielerkennung
- **elo**: initiales und aktuelles Rating (Standard: 1200)
- **talent**: True-Skill-Wert für Sieg­wahrscheinlichkeit (Standard: 1200)
- **hartkodiert**: `initial_elo = elo` (Anker für Regression)

**Methoden:**

- `expected_score(opponent)`: Sieg­wahrscheinlichkeit nach klassischer Elo‑Formel:
  ```math
  E = 1 / (1 + 10^((R_opp - R_self) / 400))
  ```
- `update_elo(opponent, score, k)`:
  1. Δ = k × (score − expectation)
  2. **Regression to the mean**: Ziehe `lambda_reg = 0.01` vom neuen Elo zurück zum `initial_elo`.
  3. **Minimaler Gain**: Sieger mit `elo ≤ 0` erhalten mindestens +1.0 Elo.
  4. **Hard Clamp**: Elo wird nie negativ (`max(0.0, new_elo)`).

### 1.2 Game

```python
__init__(self, player_a, player_b, k_factor: float = 32)
```

- **player\_a**, **player\_b**: teilnehmende Player
- **k\_factor**: K-Faktor für Elo-Anpassung (Standard: 32)

**Methoden:**

- `play()`:
  1. Sieger based on `talent` (True Skill)
  2. Elo-Updates via `player.update_elo(...)` für beide Spieler

### 1.3 Population

```python
__init__(self, players: List[Player])
```

- **create\_random(num\_players, init\_elo, talent\_dist)**:
  - `num_players`: Anzahl Spieler
  - `init_elo`: Start-Elo aller Spieler
  - `talent_dist`: Funktion, die einen `talent`-Wert liefert

### 1.4 SimulationGeneration

```python
__init__(self, population, k_factor=32, elo_tolerance=100.0, random_match_chance=0.1)
```

- **elo\_tolerance**: maximale Elo-Differenz für Paarung
- **random\_match\_chance**: Chance für Cross‑Tier-Matches

**Methoden:**

- `run_generation()`: Semizufällige Paarung und Ausspielen aller Spiele einer Generation

### 1.5 Simulation

```python
__init__(self,
    population,
    k_factor=32,
    generations=10,
    elo_tolerance=100.0,
    random_match_chance=0.1,
    leave_count=0,
    join_count=0)
```

- **generations**: Anzahl Generationen
- **leave\_count**: Spieler, die pro Generation die Population verlassen
- **join\_count**: Neue Spieler, die pro Generation hinzukommen

**Methoden:**

- `run()`: Führt alle Generationen aus, inklusive Leave/Join-Logik, speichert Elo-Snapshots
- `export_frames(output_dir, fixed_xlim, fixed_ylim, bins, mode)`:
  - `output_dir`: Zielverzeichnis für Bilder
  - `fixed_xlim`: (min, max) für Elo‑Achse
  - `fixed_ylim`: (min, max) für Spieleranzahl‑Achse
  - `bins`: Anzahl Histogramm‑Intervalle
  - `mode`: `'histogram'` (Balken) oder `'scatter'` (Punktwolke)
- `make_video(output_path, fps, cleanup)`: Erstellt MP4 aus Frames, löscht auf Wunsch die Frames

---

## 2. Hartkodierte Standardwerte

- **K-Faktor**: 32
- **Regression-Faktor**: `lambda_reg = 0.01`
- **Minimaler Gain**: 1.0 Elo für Gewinner mit Elo ≤ 0

Alle oben genannten Werte sind im Code fest verankert und müssen manuell geändert werden, falls andere Werte gewünscht sind.

