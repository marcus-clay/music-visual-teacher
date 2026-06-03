# Que Calor — Partition Samba-Reggae
## Note de contexte et spécifications pour Claude Code

---

## Ce qu'est ce projet

Une application web monopage (HTML/CSS/JS vanilla, zéro dépendance) qui affiche une partition rythmique interactive pour un orchestre Samba-Reggae. Elle joue un fichier audio `.m4a` via Web Audio API et synchronise des blocs lumineux sur chaque ligne d'instrument en temps réel.

L'objectif principal : qu'un musicien débutant ouvre l'app, appuie sur Play, entende le morceau, et puisse suivre visuellement sa propre ligne d'instrument sans savoir lire une partition traditionnelle.

Le fichier audio source est `MASTER_4_QUE_CALOR.m4a` (354s, AAC-LC, enregistrement de l'orchestre).

---

## Orchestre et instruments

Orchestre Samba-Reggae (style Olodum/Ilê Aiyê). Cinq instruments détectés + une ligne de référence :

| Ligne | Instrument | Rôle | Bande spectrale analysée |
|---|---|---|---|
| 1 | Marcação | Surdo grave, pulsation principale | 30–110 Hz |
| 2 | Doubles | Surdo contrechant | 110–250 Hz |
| 3 | Coupés | Surdo accent court | 250–650 Hz |
| 4 | Repinike | Lead drum, appels et breaks | 650–3 500 Hz |
| 5 | Caixas | Caisse claire | 3 500–10 000 Hz |
| 6 | Clave | Pattern de référence (généré) | n/a |

---

## Architecture du fichier HTML livré

Un seul fichier HTML auto-contenu (~34 KB). Aucun framework, aucune dépendance externe, aucune requête réseau hors audio.

### Données embarquées (objet JS `D`)

```javascript
D = {
  tempo: 120.2,         // BPM détecté par librosa
  duration: 300.0,      // secondes analysées
  n: 597,               // nombre de beats détectés
  beat_times: [...],    // tableau de 597 flottants (secondes)
                        // ex. : [2.0434, 2.5078, 3.0186, ...]
  sections: [           // 12 sections formelles détectées
    { label: 'INTRO', t: 0.0,   bi: 0   },
    { label: 'CORPS', t: 50.3,  bi: 97  },
    { label: 'CLIMAX',t: 124.0, bi: 244 },
    { label: 'BREAK', t: 186.0, bi: 367 },
    ...
  ],
  beats: {              // patterns de frappes, chaînes de 597 caractères
    marcacao: "000000002000...",  // 0=repos, 1=frappe moyenne, 2=frappe forte
    doubles:  "000000002222...",
    coupes:   "000200002000...",
    repinike: "200002000002...",
    caixas:   "000000200002...",
    clave:    "202022022020...",  // pattern généré, répète tous les 8 beats
  }
}
```

### Moteur de lecture (Web Audio API)

La synchronisation audio/visuel repose sur un seul clock : `AudioContext.currentTime`.

```
Chargement audio :
  fetch('MASTER_4_QUE_CALOR.m4a')        // si déployé avec l'audio
  → ctx.decodeAudioData(arrayBuffer)      // décode en AudioBuffer
  → audioBuffer stocké en mémoire

Play à la position `startAt` (secondes) :
  audioSource = ctx.createBufferSource()
  audioSource.buffer = audioBuffer
  audioSource.connect(gainNode)
  audioSource.start(0, startAt)
  sourceStartCtx   = ctx.currentTime     // snapshot au moment du start
  sourceStartAudio = startAt

Position courante (lecture dans le RAF) :
  currentPos = (ctx.currentTime - sourceStartCtx) + sourceStartAudio

Beat courant :
  getBeatAt(currentPos)                  // recherche binaire dans beat_times[]
```

Fallback sans audio : `performance.now()` joue le rôle de clock, les visuels tournent seuls.

### Géométrie de la grille

Constantes JS qui doivent rester cohérentes avec les CSS vars :

```javascript
CW = 32    // largeur cellule (px)   → var(--cw)
CG = 3     // gap entre cellules     → var(--cg)
BG = 10    // gap entre mesures      → var(--bg-gap)
LW = 120   // largeur label gauche   → var(--lw)
BPB = 4    // beats par mesure
BEAT_PX = CW + CG                    // 35 px par beat
BAR_PX  = BPB * BEAT_PX - CG + BG   // 147 px par mesure
```

Position X d'un beat `bi` dans la grille :
```javascript
beatX(bi) = LW + floor(bi/BPB)*BAR_PX + (bi%BPB)*BEAT_PX + CW/2
```

Interpolation continue (playhead glisse entre beats) :
```javascript
lerpX(audioTime) = beatX(bi) + alpha * (beatX(bi+1) - beatX(bi))
// alpha = (audioTime - BT[bi]) / (BT[bi+1] - BT[bi])
```

---

## État actuel : ce qui fonctionne

- Partition visuelle correcte : 597 beats sur 5 min, 6 lignes, groupes de 4 beats par mesure
- Blocs lumineux synchronisés avec le clock Web Audio (zéro drift)
- Traîne visuelle sur 3 beats précédents (classes `t1`, `t2`, `t3`)
- Playhead blanc qui glisse en continu (interpolé, 60 fps)
- 12 sections formelles identifiées et colorées (INTRO / CORPS / CLIMAX / BREAK / RE-ENTRÉE / CODA)
- Barre de section cliquable pour naviguer
- Scrubber fonctionnel (range input, z-index corrigé)
- Bouton ⏮ retour au début
- Solo par instrument (les autres pistes s'estompent à 12% d'opacité)
- Chargement audio via : `fetch()` (déployé) + `<input type="file">` (local Chrome) + drag & drop
- Responsive, touch-action sur mobile
- Volume via gainNode, pas d'état audio global exposé

---

## Problèmes connus et limites

### Précision des frappes détectées

La méthode d'analyse (librosa HPSS + onset strength max par fenêtre + NMS locale) donne ~12% de taux de frappe par instrument. C'est un ordre de grandeur correct mais la détection reste approximative pour deux raisons :

1. Les trois surdos (marcação, doubles, coupés) occupent des sous-bandes spectrales qui se chevauchent. La séparation n'est pas parfaite sans source separation ML (demucs, etc.).
2. La valeur de beat détectée par librosa correspond parfois à des 8es de noire plutôt qu'à des noires selon la section, ce qui crée des décalages apparents.

Les beat_times sont fiables à ±50 ms en moyenne. La structure formelle (sections) est correcte. Les patterns de frappes par instrument sont indicatifs, pas prescriptifs.

### Chargement audio sur Android

Le `<input type="file">` est bloqué dans le sandbox iframe de Claude.ai (artifact). Il fonctionne correctement dans un vrai navigateur (Chrome Android, Safari iOS). Une fois déployé sur Vercel avec l'audio dans le même dossier, le `fetch()` automatique prend le relais sans aucune interaction.

### Pas de déploiement actif

Le fichier tourne en local ou dans l'artifact Claude. Il n'existe pas encore d'URL publique.

---

## Ce qui reste à faire (backlog priorisé)

### P0 — Déploiement

Déployer sur Vercel ou GitHub Pages avec l'audio dans le même dossier public. L'app est 100% statique, aucun backend requis. `vercel.json` est déjà dans le projet :

```json
{
  "version": 2,
  "builds": [{ "src": "index.html", "use": "@vercel/static" }],
  "routes": [{ "src": "/(.*)", "dest": "/index.html" }]
}
```

L'audio (`MASTER_4_QUE_CALOR.m4a`) doit être dans le même dossier que `index.html`.

### P1 — Améliorer la lisibilité des frappes

Les patterns actuels (chaînes `0`, `1`, `2`) sont calculés via détection spectrale. Pour des frappes plus précises :

Option A (sans re-analyse) : Ajuster les seuils dans les chaînes `beats` pour chaque instrument selon ce que les musiciens eux-mêmes valident. Interface d'édition manuelle par mesure.

Option B (re-analyse) : Relancer le pipeline Python avec demucs (séparation de sources ML) pour isoler les percussions avant la détection. Nécessite un accès réseau vers `dl.fbaipublicfiles.com` (actuellement bloqué dans le sandbox d'analyse).

Option C (hybride) : Garder les beats détectés pour la synchronisation visuelle, mais afficher un pattern simplifié éditable par l'utilisateur qui connaît le morceau.

### P2 — Vue par section

Permettre de zoomer sur une section (ex. : afficher uniquement le BREAK entre 186s et 219s). Actuellement toutes les mesures défilent en continu.

### P3 — Mode répétition

Boucler sur une plage de mesures définie (A → B loop). Utile pour travailler un passage difficile.

### P4 — Affichage du numéro de mesure courant en grand

Pendant la lecture, afficher le numéro de mesure en overlay visible pour les musiciens en répétition.

### P5 — Export PDF

Version imprimable A3 avec la partition complète, légende et repères de section. Peut être généré côté client avec html2canvas ou jsPDF.

---

## Fichiers du projet

```
que-calor-app/
├── index.html         ← app complète (HTML/CSS/JS, ~34 KB)
├── vercel.json        ← config déploiement statique Vercel
├── README.md
└── [MASTER_4_QUE_CALOR.m4a]  ← à placer ici pour le déploiement
                                  (non versionné, 11 MB)
```

---

## Données d'analyse (générées par le pipeline Python, non modifiées dans le HTML)

L'analyse audio a été faite avec :

- librosa 0.10, Python 3.12
- Chargement : `librosa.load(sr=22050, duration=300.0)`
- HPSS : `librosa.effects.hpss(y, margin=3.0)` → signal percussif isolé
- Beat tracking : `librosa.beat.beat_track(y_perc, sr=22050, hop_length=256, tightness=100)`
- Onset strength : `librosa.onset.onset_strength(y_band, aggregate=np.max)` par bande filtrée (Butterworth ordre 3)
- NMS locale : fenêtre ±3 beats, seuils adaptatifs au 68e et 88e percentile par instrument
- Section detection : RMS + ZCR sur signal complet, transitions par dérivée seconde lissée, 12 sections
- Tempo final retenu : 120,2 BPM (croches détectées ; tempo réel estimé à 60,1 BPM en 2/2)

Les fichiers JSON intermédiaires (`score_v3.json`, `analysis_full.json`) sont disponibles si besoin de re-générer ou d'ajuster les seuils.

---

## Décisions de conception à conserver

- Zéro framework JS, zéro build step. Tout doit rester dans un seul `.html`.
- La géométrie de la grille (CW, CG, BG, LW) est partagée entre CSS vars et constantes JS. Toute modification doit toucher les deux.
- Le clock Web Audio est le seul maître de la synchronisation. Ne pas introduire de timer `setInterval` ou `setTimeout` pour piloter les visuels.
- Le mode dégradé (sans audio) doit toujours fonctionner avec `performance.now()`.
- La couleur par instrument est sémantique : rouge/orange/or pour la famille surdos, bleu pour le repinike, teal pour les caixas, gris clair pour la clave.
