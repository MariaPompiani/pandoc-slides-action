# Projeto de Geração de Slides com Pandoc e GitHub Actions

Este repositório utiliza GitHub Actions para converter automaticamente arquivos Markdown em uma apresentação de slides em formato PDF.

## Workflow: `slides.yml`

O fluxo de trabalho (`.github/workflows/slides.yml`) é acionado apenas quando há um `push` com alterações em arquivos dentro da pasta `docs/`. Ele executa os seguintes passos:

1.  **Checkout**: Baixa o código do repositório.
2.  **Install Pandoc**: Instala o Pandoc e as dependências LaTeX (`texlive`) necessárias para a conversão para PDF.
3.  **Convert Markdown to PDF**: Utiliza o Pandoc para transformar o `docs/presentation.md` em um arquivo `slides.pdf`.
4.  **Upload Artifact**: Publica o `slides.pdf` gerado como um artefato na página de resumo da execução, tornando o download fácil.
