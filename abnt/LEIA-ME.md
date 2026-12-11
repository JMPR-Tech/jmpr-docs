# Documento ABNT do Jumper Guard (LaTeX / Overleaf)

## Importar no Overleaf

1. No Overleaf: **New Project → Upload Project** e envie o arquivo `jumper-guard-abnt.zip`.
2. Em **Menu**, confira: **Compiler = pdfLaTeX** e **Main document = main.tex**.
3. Clique em **Recompile**. A classe `abntex2` já vem instalada no Overleaf.
4. Para dividir a escrita com a equipe: **Share** e adicione as integrantes como editoras.

## O que completar

Tudo o que aparece em **vermelho** no PDF, marcado com `\preencher{...}`. Para achar no código, use a busca do Overleaf (Ctrl+F) por `preencher`.

| Arquivo | O que falta |
|---|---|
| `dados.tex` | nomes das integrantes, professora, instituição e cidade |
| `capitulos/03-metodologia.tex` | número de integrantes, data de início e tabela de responsabilidades |
| `capitulos/06-implementacao.tex` | dados e métricas do treino do modelo (equipe de ML) e capturas de tela da interface |
| `capitulos/07-testes.tex` | número final de testes |
| `capitulos/08-resultados.tex` | capturas de tela e aprendizados |

## Estrutura

```
main.tex              documento principal (configuração ABNT e ordem dos capítulos)
dados.tex             capa e folha de rosto
pretextuais/          resumo, abstract e lista de siglas
capitulos/            um arquivo por capítulo
apendices/            tabela de endpoints
referencias.bib       referências (abntex2cite, citação autor-data)
figuras/              coloque aqui as imagens (capturas de tela)
```

## Inserir uma imagem

Envie o arquivo para a pasta `figuras/` e use:

```latex
\begin{figure}[htb]
	\centering
	\caption{Tela de confirmação do Pix}
	\label{fig:tela-pix}
	\includegraphics[width=0.8\textwidth]{figuras/tela-pix.png}
	\fonte{Elaborado pelas autoras.}
\end{figure}
```

E cite no texto com `\autoref{fig:tela-pix}`.

## Citar uma referência

Acrescente a entrada em `referencias.bib` e cite com `\cite{chave}` (aparece como "(AUTOR, ano)") ou `\citeonline{chave}` (aparece como "Autor (ano)").
