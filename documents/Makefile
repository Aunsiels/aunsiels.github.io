# make        -> builds the public CV and copies it to ../assets/pdf/cv-en.pdf
# make full   -> builds the full CV (cv.pdf), with internal information

all: public

public:
	latexmk -pdf -jobname=cv-public -pdflatex='pdflatex %O "\def\publicversion{}\input{%S}"' cv.tex
	cp cv-public.pdf ../assets/pdf/cv-en.pdf

full:
	latexmk -pdf cv.tex

clean:
	latexmk -C cv.tex
	latexmk -C -jobname=cv-public cv.tex

.PHONY: all public full clean
