# Appunti della magistrale in fisica teorica

Dispense dei corsi della laurea magistrale in fisica teorica (Università di Torino), con sorgente LaTeX e PDF compilato.

Sono appunti presi in classe e rielaborati con l'aiuto dell'AI, a partire anche dalle trascrizioni audio delle lezioni. Perdonate lo slop che a volte troverete: è proprio per questo che condivido anche i file `.tex`, così potete correggerli e migliorarli.

Siete liberi di farne quello che volete. Vi chiedo solo, gentilmente, di non togliere il mio nome e di aggiungere una nota in cui esplicitate il vostro contributo. Grazie!

## Dispense

| Corso | Sorgente | PDF |
|---|---|---|
| Fundamentals of Quantum Field Theory | [`FQFT/fqft.tex`](FQFT/fqft.tex) | [PDF](FQFT/build/fqft.pdf) |
| Statistical Mechanics | [`Statistical_mechanics/statistical_mechanics.tex`](Statistical_mechanics/statistical_mechanics.tex) | [PDF](Statistical_mechanics/build/statistical_mechanics.pdf) |
| Fisica delle Particelle 1 | [`particelle_1/particelle_1.tex`](particelle_1/particelle_1.tex) | [PDF](particelle_1/build/particelle_1.pdf) |
| Cosmology | [`cosmology/cosmology.tex`](cosmology/cosmology.tex) | [PDF](cosmology/build/cosmology.pdf) |

## Compilare

Le dispense si compilano con **XeLaTeX** dalla cartella del corso, per esempio:

```bash
cd cosmology
xelatex cosmology.tex
```

Tutte caricano lo stile condiviso `magistrale.sty` dalla cartella principale (`\input{../magistrale.sty}`), quindi mantenete la struttura delle cartelle. Servono una distribuzione TeX recente (TeX Live o MacTeX) con i font TeX Gyre Pagella e Heros, inclusi di default.

## Licenza e citazione

Il materiale è distribuito con licenza [Creative Commons Attribuzione 4.0 Internazionale (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.it): potete copiarlo, modificarlo e ridistribuirlo per qualsiasi scopo, a patto di citare l'autore originale e di indicare le modifiche apportate.

Se riusate o modificate queste dispense, aggiungete una nota del tipo:

> Basato sugli appunti di Lorenzo Buscemi, https://github.com/busc03/physics-masters-notes (CC BY 4.0). Modifiche di [vostro nome]: [cosa avete cambiato].
