# Samsung Camera — POCO C71

Projeto experimental para reconstruir uma versão de teste da Samsung Camera para o POCO C71 (modelo 25028PC03G, 4 GB RAM).

## Estado
- Código Smali e recursos adaptados estão no arquivo-fonte dividido em quatro partes.
- O APK só será considerado gerado depois que o GitHub Actions concluir a compilação e a verificação da assinatura.
- A compatibilidade real das câmeras frontal/traseira e dos modos precisa ser testada no aparelho.

## Compilação
O workflow **Build Samsung Camera for POCO C71** recompõe o ZIP, reconstrói com Apktool, aplica zipalign, assina com uma chave temporária de teste e publica o APK como artefato do GitHub Actions.

A assinatura gerada pelo workflow é de teste. Não substitui a assinatura original da Samsung e pode não permitir instalação por cima de uma versão já instalada.

## Importante
Os valores de resolução/capacidades no código adaptado são configurações provisórias; não significam que o sensor físico do aparelho tenha essas especificações.
