<div align="center">

# PDF Barcode Generator

**Da planilha do Excel ao PDF de etiquetas com código de barras, em um comando.**

<img src="https://img.shields.io/badge/Python-3.12-2563EB?style=flat-square&logo=python&logoColor=white" alt="Python 3.12">
<img src="https://img.shields.io/badge/Pandas-leitura_do_Excel-2563EB?style=flat-square&logo=pandas&logoColor=white" alt="Pandas">
<img src="https://img.shields.io/badge/ReportLab-PDF_e_Code_128-2563EB?style=flat-square" alt="ReportLab">
<img src="https://img.shields.io/badge/Etiqueta-100_x_40_mm-111827?style=flat-square" alt="Etiqueta de 100 x 40 mm">

<br><br>

<img src="docs/assets/demo.gif" alt="Demonstração: o script lê a planilha e gera uma etiqueta com código de barras por item" width="92%">

</div>

## O problema

Montar etiquetas de estoque à mão é lento e cada digitação é uma chance de erro. Este script lê os itens de uma planilha e gera, em um único PDF pronto para impressão, uma etiqueta padronizada por item, com descrição, código de barras **Code 128** e o código legível logo abaixo.

Foi o meu primeiro projeto de automação de uma tarefa real, criado do zero durante meu estágio em TI: uma base de mais de 4.000 registros virou mais de 4.000 etiquetas em minutos, substituindo um processo manual.

## Como funciona

```mermaid
flowchart LR
    A[Planilha Excel<br>ITEM e DESCRICAO] --> B[Pandas<br>lê tudo como texto<br>e limpa células vazias]
    B --> C{Uma etiqueta<br>ou todas?}
    C -->|uma| D[Linha escolhida]
    C -->|todas| E[Lote completo]
    D --> F[ReportLab<br>desenha texto e Code 128]
    E --> F
    F --> G[Etiquetas_Geradas.pdf<br>uma página por etiqueta]
```

## Resultado

Cada página do PDF tem exatamente o tamanho da etiqueta física (100 x 40 mm), então vai direto para a impressora térmica.

<div align="center">
<img src="docs/assets/exemplo-etiquetas.png" alt="Duas etiquetas geradas: uma com descrição em duas linhas e outra de um item sem descrição" width="92%">
</div>

<sub>Etiquetas geradas pelo próprio script com dados fictícios. À esquerda, uma descrição longa dividida em duas linhas; à direita, um item sem descrição na planilha.</sub>

## Recursos

| Recurso | Detalhe |
|---|---|
| **Lote ou item único** | Pergunta no terminal se você quer uma etiqueta específica (pelo número da linha) ou todas |
| **Code 128** | Código de barras centralizado, com o código do item impresso abaixo |
| **Descrição em duas linhas** | Até 68 caracteres, em maiúsculas, divididos em duas linhas de 34 para não estourar a etiqueta |
| **Células vazias tratadas** | Itens sem descrição geram a etiqueta normalmente, sem `NaN` impresso |
| **Códigos preservados** | A planilha é lida como texto, então zeros à esquerda não se perdem |
| **Progresso no terminal** | Mostra `Gerando etiqueta 12 de 4000` enquanto o lote é processado |
| **Entrada validada** | Se o número da linha não for um inteiro, o script avisa em vez de quebrar |

## Como usar

**1. Clone o repositório e instale as dependências**

```bash
git clone https://github.com/brunsanches/pdf-barcode-generator.git
cd pdf-barcode-generator
pip install -r requirements.txt
```

**2. Prepare a planilha**

O repositório já traz uma `databasemodel.xlsx` de exemplo, com 8 itens fictícios, então você pode executar direto para testar. Para usar os seus dados, substitua o conteúdo dela mantendo o nome do arquivo e estas duas colunas:

| ITEM | DESCRICAO |
|---|---|
| 10010001 | Parafuso sextavado zincado M8 x 40 mm caixa com 100 unidades |
| 10010002 | Luva de segurança nitrílica tamanho G |

**3. Execute**

```bash
python script.py
```

```text
Você quer apenas uma etiqueta? (sim/nao) nao
<<<<<<< HEAD
Gerando etiqueta 1 de 8: 7891000100103
Gerando etiqueta 2 de 8: 7891000200209
...
Gerando etiqueta 8 de 8: 10010008
||||||| 1eb9e9d
Gerando etiqueta 1 de 2: 7891000100103
Gerando etiqueta 2 de 2: 7891000200209
=======
Gerando etiqueta 1 de 2: 10010001
Gerando etiqueta 2 de 2: 10010002
>>>>>>> devin/1796649531-readme-novo
Processo Finalizado com Sucesso!
```

O arquivo `Etiquetas_Geradas.pdf` é criado na mesma pasta.

## Personalização

Os ajustes ficam no início do `script.py`:

| O que mudar | Onde |
|---|---|
| Nome do arquivo da planilha | `bd = "databasemodel.xlsx"` |
| Tamanho da etiqueta | `medida_etiqueta = (100 * mm, 40 * mm)` |
| Altura e espessura das barras | `altura = 15 * mm` e `largura = 0.8 * mm` |
| Fonte e tamanho do texto | `pagina.setFont('Helvetica-Bold', 12.5)` |

## Próximos passos

* [ ] Quebra de linha da descrição por palavra, sem cortar no meio
* [ ] Nome da planilha e do PDF informados por argumento na linha de comando
* [ ] Várias etiquetas por folha A4

## Autor

Criado por **Bruno Sanches**, estudante de Engenharia de Software com foco em Dados, BI e Automação.

[LinkedIn](https://www.linkedin.com/in/bruno-dos-santos-sanches/) · [GitHub](https://github.com/brunsanches) · [brunosanches0816@gmail.com](mailto:brunosanches0816@gmail.com)
