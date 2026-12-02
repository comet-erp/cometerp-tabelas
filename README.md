# cometerp-tabelas

Pacote das tabelas fiscais oficiais usado pelo CometERP.

A API de cada loja lê `pacote/manifest.json` daqui (no máximo uma vez a cada 24 horas),
compara com o banco da loja e o sistema avisa quando há tabelas novas para atualizar.

Endereço lido pela API:

    https://raw.githubusercontent.com/comet-erp/cometerp-tabelas/main/pacote/manifest.json

## Conteúdo

```
pacote/
  manifest.json        versão, data e SHA-256 de cada CSV
  ncm.csv              Siscomex
  cfop.csv             Ajuste SINIEF
  cst_ibs_cbs.csv      Receita Federal (Reforma Tributária)
  c_class_trib.csv     Receita Federal (Reforma Tributária)
  c_cred_pres.csv      Receita Federal (Reforma Tributária)
  meio_pagamento.csv   Manual da NF-e
  aliquota_ibs_cbs.csv alíquotas de referência IBS/CBS
```

## Formato dos CSVs

- UTF-8 (BOM opcional), separador `;`.
- Campos entre aspas opcionais; aspas internas dobradas.
- 1ª linha com os nomes das colunas do banco do CometERP.

## Publicar uma atualização

1. Trocar os CSVs em `pacote/`.
2. Gerar o `manifest.json` com a versão `aaaa.mm.dd` (`.2`, `.3` se publicar mais de uma vez no dia).
3. Commit e push na `main`.

Os dados são públicos, publicados pelos órgãos oficiais. Este repositório só os reúne no
formato que o CometERP importa.
