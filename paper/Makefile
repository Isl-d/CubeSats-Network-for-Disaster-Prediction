.PHONY: pdf clean watch
pdf:
	latexmk main.tex
watch:
	latexmk -pvc main.tex
clean:
	latexmk -C main.tex && rm -rf build
