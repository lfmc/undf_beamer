# About

This repository contains a template for beamer presentations using the custom 
`beamerthemeundf.sty` style that aims to personalize the colors according to the 
UnDF's color palette.

We tried to follow as best as possible the visual 
guidelines from the [manual](https://universidade.df.gov.br/documents/d/undf/manual-da-marca-copy).
You can download the original logos from the official university's Google Drive [here](https://drive.google.com/drive/folders/14eoZ4WeA66Ao0xyQ1bgVKefnujNNC9h7).

In the `presentation.tex` file there are also some useful commands that we usually
use for presentations.

# Sample

![Sample of the presentation title page](fig/presentation_titlepage.png)

![Sample of a presentation content page](fig/presentation_example_page.png)

# How to use

Clone this repository and modify as needed.

To use the recommended fonts, "Museo 300" or "Futura BK BT" you first need to download them and put 
them somewhere the TeX engine can find it. As we use `fontspec` package we need to compile using
LuaLaTex. The use of `-synctex` is optional.

```bash
latexmk -synctex=1 -interaction=nonstopmode -file-line-error -lualatex presentation.tex
```

If you don't want to use these custom fonts, you may disable the use of `fontspec` and use built-in
LaTeX fonts, which *should*, in theory, allow you to use compilers other than LuaLaTex.
