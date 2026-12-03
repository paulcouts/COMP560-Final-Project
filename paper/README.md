# Final paper

- [Paper.pdf](Paper.pdf): final report, three pages of main text plus one page of references.
- [Paper.tex](Paper.tex): matching LaTeX source, including all four team members' names and PIDs.
- [neurips_2023.sty](neurips_2023.sty): unmodified [official NeurIPS 2023 style](https://media.neurips.cc/Conferences/NeurIPS2023/Styles/neurips_2023.sty), used with its `preprint` option.

## Build

With a standard TeX Live or MiKTeX installation that includes the packages used by the conference style:

```sh
cd paper
pdflatex -interaction=nonstopmode -halt-on-error Paper.tex
pdflatex -interaction=nonstopmode -halt-on-error Paper.tex
```

The second pass resolves citations and cross-references. References are embedded in the source, so BibTeX and external figures are not required. Alternatively, upload these three files to Overleaf and select `Paper.tex` as the main document. Do not change the conference margins, fonts, or spacing.

The [raw measurements and provenance](../results/main/) support the reported results. The top-level [README](../README.md#verify-and-reproduce) documents verification and reproduction. The supplied PDF and source were preserved from the team's final update.
