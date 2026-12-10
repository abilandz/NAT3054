# Homework 5: **make**

**Last update:** 20261210-1

**Challenge: LaTeX project.** The source code of the main file ```source.tex``` in the LaTeX-based project looks as follows:

```latex
\documentclass[11pt]{article}
\begin{document}

\noindent The Euler product formula, which relates the positive integers
to the prime numbers, is:
%
\begin{equation}
\sum_{n=1}^{\infty} \frac{1}{n^s} = \prod_{p} \frac{1}{1 - p^{-s}}
\quad ({\rm Re}(s) > 1)\,.
\end{equation}
%
On the left-hand side, the sum runs over all positive integers $n$, 
and on the right-hand side the product runs over all prime numbers $p$. 
The equality is true for any complex number $s$ as long as the series 
on the left-hand side and the infinite product on the right-hand side 
are absolutely convergent --- that is satisfied for any complex number
$s$ whose real part is bigger than 1.

\end{document}
```

It can be compiled for instance with **pdflatex** to create the final PDF version:

```bash 
$ pdflatex source.tex
```

After compilation, one finds the desired ```source.pdf``` file, as well as auxiliary LaTeX files ```source.log```, ```source.aux```, ```source.toc```, etc. 

The Perl script **latexdiff** is widely used to compare old and new LaTeX files, as it nicely highlights the differences. This is an essential tool that makes it easier to work on documentation, publications, analysis notes, etc., during internal reviews, when implemented changes need to be highlighted. The usage of **latexdiff** is illustrated with the following steps:

**Step 1**: Backup the current version of ```source.tex``` into ```source_backup.tex```

**Step 2:** Introduce some changes in the ```source.tex``` (both in the main text and in the equation)

**Step 3:** Use in the terminal **latexdiff** to generate the ```diff.tex``` and compiled it with ```pdflatex``` as follows

```bash
$ latexdiff source_backup.tex source.tex > diff.tex
$ pdflatex diff.tex
```

**Step 4:** Open in the PDF viewer the resulting ```diff.pdf``` file and inspect the highlighted differences between old and new version of ```source.tex```.

Remark: In a more elaborate LaTeX project, you have to use **latexdiff --flatten** if you have ```\input``` directives in the LaTeX source code, otherwise **latexdiff** will fail. 

**Challenge:** Write a ```makefile``` for this LaTeX project, which accomplishes the following tasks:

+ **make** &mdash; recompile ```source.pdf``` if there were any changes in the LaTeX source code
+ **make backup** &mdash; make backup file ```source_backup.tex```
+ **make clean** &mdash; delete all auxiliary files (```source.log```, ```source.aux```, ```source.toc```, ```diff.tex```, ```diff.pdf```, etc.)
+ **make cleanall** &mdash; delete all auxiliary files (```source.log```, ```source.aux```, ```source.toc```, ```diff.tex```, ```diff.pdf```, etc.) + backup file(s) ```source_backup.tex```, etc.
+ **make view** &mdash; open in the terminal ```source.pdf``` in the default PDF viewer (e.g. **okular**, **evince**, etc.)
+ **make diff** &mdash; if there were changes in the source code, create ```diff.pdf``` file using **latexdiff** as explained in the above steps, and open ```diff.pdf``` in a default PDF viewer

Per personal preference, some tasks above in the ```makefile``` can be further customized.
