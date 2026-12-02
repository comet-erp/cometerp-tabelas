# cometerp-tabelas

Pacote de tabelas oficiais (fiscais) usado pela atualizacao de tabelas do CometERP.
A pasta `pacote/` contem os CSVs, o `fontes.json` e o `manifest.json` (versao, sha256 e numero de linhas de cada tabela).

## De onde vem cada tabela

| Tabela | Fonte |
|---|---|
| ncm | Siscomex - Resolucao Gecex n. 926/2026 |
| cfop | Ajuste SINIEF |
| cst_ibs_cbs, c_class_trib, c_cred_pres | Receita Federal - Informe Tecnico RT 2025.002 |
| meio_pagamento | MOC da NF-e |
| aliquota_ibs_cbs | LC 214/2025 |

## Como regenerar

Scripts em `C:\Docs\CometERP\ferramentas\tabelas-oficiais\` (fora do repositorio CometERP).

1. NCM (baixa a tabela vigente do Portal Unico Siscomex):
   `python gerar_ncm.py <pasta>\pacote\ncm.csv`
2. Demais CSVs: atualizar manualmente em `pacote/` conforme a fonte.
3. Manifesto (use a data de hoje como versao, aaaa.mm.dd):
   `python gerar_manifesto.py <pasta>\pacote 2026.10.26 --fontes <pasta>\pacote\fontes.json`

## Como publicar

1. Conferir o `manifest.json` gerado (versao, linhas, sha256).
2. Fazer commit da pasta `pacote/` neste repositorio.
3. Push para o repositorio publico `comet-erp/cometerp-tabelas` (conta comet-erp).
4. No CometERP, abrir a tela de situacao das tabelas e usar "Verificar agora".

Os arquivos de `pacote/` vao byte a byte (ver `.gitattributes`): o git nao pode trocar as
quebras de linha, senao o SHA-256 deixa de bater com o `manifest.json`.
