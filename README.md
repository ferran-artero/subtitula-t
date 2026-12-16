<p align="center"><img src="web/img/icona.svg" width="72" alt=""></p>
<h1 align="center">Subtitula't</h1>
<p align="center"><b>Subtítols en català, fets al teu navegador.</b><br>
<a href="https://ferran-artero.github.io/subtitula-t/">ferran-artero.github.io/subtitula-t</a></p>

![La pàgina d'inici de Subtitula't](docs/img/portada.png)

Subtitula't transcriu vídeos i àudios en català i en fa subtítols SRT o VTT amb puntuació i
majúscules, a punt per a importar a Premiere, CapCut o qualsevol editor de vídeo. Està pensat per
a creadors de contingut i s'ha provat amb parla valenciana i balear.

- **Funciona dins del navegador.** El vídeo no surt del teu ordinador ni del mòbil: no hi ha cap
  servidor que el rebi.
- **No cal instal·lar res.** La primera vegada es baixen els models d'IA (≈ 460 MB) i queden
  guardats al navegador.
- **Tu tens l'última paraula.** Corregeixes el text a la mateixa pàgina, i la font, la mida i la
  posició les tries al teu editor.
- **Codi i models oberts.** El codi és GPL-3.0 i els models tenen llicències obertes.

## Com es fa servir

1. Obre [la web](https://ferran-artero.github.io/subtitula-t/) i arrossega un vídeo o un àudio (al
   mòbil, tria'l).
2. Prem **Transcriu**. Un vídeo de 3 minuts tarda uns 30–45 s en un ordinador; al mòbil, una
   mica més del que dura el vídeo.
3. Revisa els subtítols: clica una paraula per anar a aquell moment del vídeo, corregeix-la o fes
   servir *cerca i substitueix*.
4. Tria el format (horitzontal, vertical per a Reels i TikTok, o lectura pausada) i, si vols,
   ressalta la paraula que es diu.
5. Baixa l'**SRT** (o el VTT, el TXT o el JSON) i importa'l al teu editor.

Si tanques la pestanya, la transcripció i les correccions queden desades al navegador: en tornar,
la pots continuar.

## Com funciona

```
vídeo/àudio ─► àudio 16 kHz ─► detecció de veu ─► reconeixement ─► puntuació i ─► subtítols
                               (Silero VAD)       (Conformer)      majúscules      (SRT / VTT)
                                                                   (Softcatalà + UMU)
```

1. **Detecció de veu.** Silero VAD troba on es parla i talla l'àudio en trossos de com a molt 25 s.
2. **Reconeixement.** El Conformer-Transducer del Projecte AINA transcriu cada tros i dona
   l'instant de cada paraula.
3. **Rescat de frases perdudes.** Si en un tros queda un forat sense paraules on hi ha veu, el
   tros es torna a reconèixer amb altres paràmetres i amb finestres curtes al voltant del forat.
   En àudios nets no s'activa mai. Si el rescat fa entrar el model en bucle («és és és…») o
   duplica una paraula en ajuntar dues passades, es descarta la repetició impossible.
4. **Puntuació i majúscules.** Els signes els posa el model de Softcatalà; les majúscules dels
   noms propis, el de la Universitat de Múrcia.
5. **Subtítols.** Es talla on menys molesta (signes i pauses, mai darrere d'un article o una
   preposició), respectant els caràcters per línia i la velocitat de lectura.

Tot s'executa al navegador amb [ONNX Runtime Web](https://onnxruntime.ai/) (WebAssembly amb tots
els nuclis del processador), dins d'un Web Worker. Els detalls, i què s'ha mesurat per decidir
cada cosa, són a [`docs/ARQUITECTURA.md`](docs/ARQUITECTURA.md).

## Qualitat

El WER és el percentatge de paraules errònies.

| Prova | Referència | WER | WER amb signes i majúscules | F1 puntuació | F1 majúscules |
|---|---|---|---|---|---|
| 38 frases curtes (19 en valencià, 19 en balear) | Transcripció feta a mà | 9,4 % | 13,7 % | 0,77 | 0,91 |
| 19 vídeos de xarxes socials en valencià i balear (≈ 31 min, 6.000 paraules) | Subtítols dels creadors, revisats | 14,1 % | 24,7 % | 0,55 | 0,67 |

Els subtítols dels creadors no sempre diuen exactament el que se sent (resumeixen o corregeixen
formes dialectals), així que el WER dels vídeos sobreestima els errors: la meitat dels vídeos
queden per sota del 12,2 %, i els més alts són vídeos d'humor amb música. En un vídeo amb els
subtítols corregits a mà, les paraules comencen 0,08 s (mediana) després que a la referència.

Als vídeos, la puntuació i les majúscules es comparen amb l'estil de cada creador, que sovint
escriu en minúscula o sense punt al final de cada subtítol. Per això aquestes tres columnes hi
surten més baixes que a les frases curtes, on la referència segueix la norma.

**Limitacions conegudes:**
- El model tendeix a normalitzar formes dialectals («varen» → «van», «idò», «voltros»).
- Amb música i cançons de fons pot escriure fragments sense sentit on es canta.
- La puntuació depèn del text, no de l'entonació: no sempre endevina les preguntes.
- Al mòbil va unes 4–5 vegades més a poc a poc que en un ordinador. Encara no s'ha provat en un
  iPhone.

## Privacitat

El vídeo o l'àudio es llegeix i es processa dins del navegador i no s'envia enlloc. La pàgina no
té galetes, ni analítica, ni publicitat. Només es connecta a GitHub Pages (la pàgina) i a Hugging
Face (els models, la primera vegada), que com qualsevol web veuen l'adreça IP de qui s'hi connecta.
Al navegador es desen els models, els ajustos i l'última transcripció.

## Per a desenvolupadors

<details>
<summary>Provar la web en local</summary>

Amb una carpeta de models (`models_onnx/`, generada amb `eines/models`):

```bash
python eines/serveix.py --models ruta/a/models_onnx      # i obre http://localhost:8000/
```

Amb `?models=hf` els models es baixen de Hugging Face, com a la web pública. Amb `--sense-coi` el
servidor no envia les capçaleres COOP/COEP (com GitHub Pages) i es pot comprovar que el service
worker les posa. Per mesurar el rendiment: `?fils=4` fixa el nombre de fils i `?gpu=1` executa
l'encoder amb WebGPU (experimental).
</details>

<details>
<summary>Transcriure des de la línia d'ordres (Python)</summary>

El motor de referència fa exactament el mateix que la web. Cal Python 3.10 o posterior.

```bash
pip install -r eines/requirements.txt
python eines/transcriu.py el_meu_video.mp4 --models ruta/a/models_onnx
python eines/transcriu.py el_meu_video.mp4 --perfil vertical --ressalta progres --color groc
```

Totes les opcions, i com generar els models (cal NeMo), són a [`eines/README.md`](eines/README.md).
</details>

<details>
<summary>Proves</summary>

Cada peça del motor en JavaScript es compara amb la de Python (espectrograma, detecció de veu,
reconeixement, puntuació i subtítols), i `proves/avalua.py` comprova que un canvi no empitjora els
resultats contra les referències. Vegeu [`proves/README.md`](proves/README.md).
</details>

<details>
<summary>Estructura del repositori</summary>

```
subtitula-t/
├── web/              # la pàgina (l'única carpeta que es publica a GitHub Pages)
│   ├── index.html, css/, fonts/ (Figtree), img/
│   └── js/
│       ├── interficie.js, transcriu.js, previsualitza.js, subtitols.js, audio.js, mp4.js
│       ├── motor/        # motor en JavaScript (Web Worker, models en memòria cau)
│       └── vendor/ort/   # onnxruntime-web 1.29.0
├── eines/            # motor de referència en Python, línia d'ordres, servidor local i conversió de models
├── proves/           # igualtat JS = Python, mètriques i banc de proves
├── docs/             # ARQUITECTURA.md i captures
├── AGENTS.md         # normes per a agents de codi (CLAUDE.md l'importa)
├── MODELS.md         # models, autors, llicències i cites
├── LICENSE           # GPL-3.0
└── NOTICE            # condició d'atribució
```

El motor en JavaScript també es pot fer servir com a mòdul: vegeu
[`web/js/motor/README.md`](web/js/motor/README.md).
</details>

## Models i llicències

El codi és de Ferran Artero Merino i es distribueix sota **GPL-3.0** amb una **condició
d'atribució** (vegeu [`NOTICE`](NOTICE)): qui en faci servir o en distribueixi una versió derivada
ha de citar l'autor i el projecte.

Els models són dels seus autors i tenen les seves pròpies llicències:

| Funció | Model | Llicència |
|---|---|---|
| Reconeixement de veu | Projecte AINA, Conformer-Transducer ca-es (a partir de NVIDIA NeMo), convertit a ONNX | CC-BY-4.0 |
| Signes de puntuació | Softcatalà, `fullstop-catalan-punctuation-prediction`, convertit a ONNX | MIT |
| Majúscules | UMUTeam, Universidad de Murcia (int8 oficial) | Apache-2.0 |
| Detecció de veu | Silero VAD | MIT |

Les conversions a ONNX són a Hugging Face
([Conformer](https://huggingface.co/ferran-artero/stt_ca-es_conformer_transducer_large-onnx),
[puntuació](https://huggingface.co/ferran-artero/fullstop-catalan-punctuation-prediction-onnx)).
Els detalls i les cites són a [`MODELS.md`](MODELS.md).

## Com citar-lo

```bibtex
@software{artero_subtitula_t_2026,
  author = {Artero Merino, Ferran},
  title  = {Subtitula't: subtítols automàtics en català al navegador},
  year   = {2026},
  version = {1.0.0},
  url    = {https://github.com/ferran-artero/subtitula-t}
}
```

Si en feu servir els resultats, citeu també els models de [`MODELS.md`](MODELS.md), especialment
l'article de la UMU (Pan et al., 2023).

## Agraïments

Subtitula't es desenvolupa amb una beca de recerca de **ValgrAI** a l'institut **VRAIN** de la
Universitat Politècnica de València. Gràcies al **Projecte AINA** (Barcelona Supercomputing
Center) pel model de reconeixement de veu, a **Softcatalà** (Jordi Mas) i al **UMUTeam** de la
Universidad de Murcia pels models de puntuació, i a **Silero** pel detector de veu.

<p>
  <a href="https://valgrai.eu/"><img src="web/img/valgrai.svg" height="30" alt="ValgrAI"></a>
  &nbsp;&nbsp;
  <img src="web/img/vrain.svg" height="30" alt="VRAIN - Valencian Research Institute for Artificial Intelligence">
</p>

El codi s'ha desenvolupat amb l'ajuda de [Claude](https://claude.ai) (Anthropic) com a assistent de
programació. Les decisions, les proves i les mesures són de l'autor.

## Contacte

Ferran Artero Merino · [ferranarteromerino@gmail.com](mailto:ferranarteromerino@gmail.com)

Si trobeu un error o teniu una proposta, obriu una *issue* o escriviu-me.
