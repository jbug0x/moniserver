# 0007 — Licença AGPL-3.0 com CLA

**Status:** Aceita · **Data:** 2026-12-18

## Contexto

O moniserver é open source desde o início. As opções avaliadas foram uma licença permissiva (MIT ou Apache 2.0), que maximiza a adoção mas permite que alguém feche o código num produto próprio, e a AGPL-3.0, que obriga quem oferecer uma versão modificada pela rede a abrir as modificações.

## Decisão

- Licença **GNU AGPL-3.0** ([`LICENSE`](../../LICENSE)).
- Contribuições exigem a assinatura de um **CLA** ([`CLA.md`](../../CLA.md)), baseado no Individual CLA da Apache. Quem contribui continua dono do que escreveu e permite ao mantenedor distribuir o código também sob outros termos.
- A assinatura é coletada pela Action CLA Assistant Lite ([`.github/workflows/cla.yml`](../../.github/workflows/cla.yml)), com os registros no branch `cla-signatures`.

## Consequências

- Ninguém pode transformar o moniserver num serviço fechado; quem só instala e usa não tem obrigação nenhuma.
- Algumas empresas evitam AGPL por política interna, o que pode reduzir um pouco a adoção e as contribuições corporativas.
- Com o CLA, o mantenedor pode oferecer uma licença comercial ou uma versão hospedada no futuro. O projeto continua sempre disponível sob licença aberta.
