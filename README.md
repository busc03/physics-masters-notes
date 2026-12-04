# About

Lecture notes for the courses of the Master's degree in Theoretical Physics (University of Turin), with LaTeX sources and compiled PDFs.

These are notes taken in class and reworked with the help of AI, partly starting from audio transcriptions of the lectures. Please forgive the slop you will sometimes find: that is exactly why I am sharing the `.tex` files too, so you can fix and improve them.

You are free to do whatever you want with them. I only kindly ask that you do not remove my name and that you add a note stating your contribution. Thanks!

## Notes

| Course | Source | PDF |
|---|---|---|
| Fundamentals of Quantum Field Theory | [`FQFT/fqft.tex`](FQFT/fqft.tex) | [PDF](FQFT/build/fqft.pdf) |
| Statistical Mechanics | [`Statistical_mechanics/statistical_mechanics.tex`](Statistical_mechanics/statistical_mechanics.tex) | [PDF](Statistical_mechanics/build/statistical_mechanics.pdf) |
| Particle Physics 1 (Fisica delle Particelle 1) | [`particelle_1/particelle_1.tex`](particelle_1/particelle_1.tex) | [PDF](particelle_1/build/particelle_1.pdf) |
| Cosmology | [`cosmology/cosmology.tex`](cosmology/cosmology.tex) | [PDF](cosmology/build/cosmology.pdf) |

## Building

The notes are compiled with **XeLaTeX** from the course folder, for example:

```bash
cd cosmology
xelatex cosmology.tex
```

They all load the shared style `magistrale.sty` from the root folder (`\input{../magistrale.sty}`), so keep the folder structure as it is. You need a recent TeX distribution (TeX Live or MacTeX) with the TeX Gyre Pagella and Heros fonts, which are included by default.

## License and citation

The material is released under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) license: you may copy, modify and redistribute it for any purpose, provided that you credit the original author and indicate the changes you made.

If you reuse or modify these notes, add a note along the lines of:

> Based on the notes by Lorenzo Buscemi, https://github.com/busc03/physics-masters-notes (CC BY 4.0). Changes by [your name]: [what you changed].
