# Gerador de PDF de Fotos

Aplicação web simples e direta para converter múltiplas imagens em um único arquivo PDF diretamente no navegador, sem necessidade de backend ou envio de arquivos para servidores externos.

**Acesse a ferramenta online:** [Gerador de PDF de Fotos](https://matheuslana300.github.io/gerador-pdf-fotos/)

## Funcionalidades

- **Privacidade local:** Todo o processamento das imagens e a geração do PDF acontecem no lado do cliente (navegador).
- **Drag and drop:** Suporte para arrastar e soltar várias imagens de uma vez ou selecioná-las pelo dispositivo.
- **Organização:** Reordenação manual das páginas (mover para esquerda/direita) e remoção individual antes de gerar o arquivo.
- **Configuração do PDF:** Escolha do nome do arquivo, orientação (Retrato ou Paisagem) e tamanho da margem (0 mm, 10 mm ou 20 mm).
- **Compatibilidade normalizada:** Uso de `<canvas>` para converter e padronizar as imagens antes de inseri-las no documento.

## Tecnologias utilizadas

- HTML5
- CSS3
- JavaScript (Vanilla)
- [jsPDF](https://github.com/parallax/jsPDF) (carregado via CDN)

## Limitações conhecidas

- É necessário ter conexão com a internet no carregamento inicial da página para baixar a biblioteca `jsPDF` via CDN.
- Formatos suportados nativamente pelo fluxo atual: `JPG`, `PNG` e `WebP`. Arquivos `.heic` (comuns em iPhones) não são suportados diretamente pela maioria dos navegadores no Windows sem conversão prévia.

## Como executar localmente

1. Clone ou baixe este repositório.
2. Abra o arquivo `index.html` diretamente no seu navegador (Chrome, Brave, Edge, etc.).