# Exemplos do PR scieloorg/packtools#1686

PDFs gerados pelo commit a07a0104 de `pdf_espacamento_blocos`, sem customização, a partir de:

- `tests/fixtures/htmlgenerator/acessibilidade/m83TGFWyPS6PFqxTBTCQD4J.xml` (pt + tradução en)
- `tests/fixtures/htmlgenerator/abstracts/FngWzPqXpsVJGyxLD5PSHPg.xml` (en + tradução pt)

Só para revisão; não fazem parte do código.

Os PDFs e as imagens têm marca d'água: documento de teste, não é a versão publicada; gerado para testar a diagramação, pode conter defeitos de conteúdo.

## customizado/

Os mesmos XMLs gerados com `--customization packtools/sps/formats/pdf/config/customization.example.json` (cópia nesta pasta): títulos, links e réguas em #1A4D80, fundo #E8EEF5 no cabeçalho das tabelas, corpo 9pt.
