# Auto degvielas patēriņš atkarībā no ātruma

Kursa darbs BM0175 „Datormācība”: *Python izmantošana inženiertehnisku uzdevumu analīzei, simulācijai un vizualizācijai.*

## Projekta apraksts un mērķis

Pētāmais jautājums: kā degvielas patēriņš (l/100 km) ir atkarīgs no braukšanas ātruma, kurš ātrums ir visekonomiskākais un cik vairāk maksā ātrāka braukšana salīdzinājumā ar ietaupīto laiku?

Teorija īsumā:

- gaisa pretestība F_a = ½·ρ·C_d·A·v², rites pretestība F_r = C_rr·m·g;
- patēriņš Q(v) = (F_a + F_r)/(η·E) + P₀/(v·E), kur E ≈ 32 MJ/l (benzīns) vai ≈ 36 MJ/l (dīzelis);
- tātad Q(v) = a/v + b + c·v², U formas līkne ar minimumu pie mērena ātruma.

## Autori

| Vārds, uzvārds | Apliecības nr. | GitHub |
|---|---|---|
| Normunds Lucijanovs | 231RMC166 | LucijanovsNormunds231RMC166 |
| Gustavs Vīte | 231RMC169 | gustavsvite231RMC169 |

## Katra dalībnieka ieguldījums

- **Gustavs Vīte:** mērījumu plāns un tabula, mērījumu dati un to importēšana (`dati.py`, `importet_tabulu.py`), datu apstrāde un nenoteiktības, auto parametri.
- **Normunds Lucijanovs:** fizikālais modelis un pielāgošana (`modelis.py`, `analize.py`), izmaksu kalkulators, grafiki, animācija un Pygame simulators (`grafiki.py`, `animacija.py`, `simulators.py`).
- **Kopā:** mērījumu brauciens, datu pārbaude (`parbaude.py`), `galvenais.py`, notebook, ziņojums un README.

