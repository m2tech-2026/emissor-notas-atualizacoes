# Emissor de Notas Fiscais Rápido — atualizações

Repositório de distribuição da **M² TECH**.

- **Instalador mais recente:** pasta [`instaladores/`](instaladores/) (Windows 10/11, 64 bits).
- O programa consulta o arquivo [`atualizacao.json`](atualizacao.json) e, quando há versão nova,
  oferece "Atualizar agora": baixa o instalador, confere o SHA-256 e instala sozinho.
- Não apague nem renomeie `atualizacao.json`.

## Emissor em Lote — Marketplaces (MAQ5 TECH)

- **Instalador mais recente:** `instaladores/EmissorLote-Setup-<versão>.exe`.
- O Emissor em Lote consulta **só** o arquivo [`emissor-lote.json`](emissor-lote.json)
  (o `atualizacao.json` é do Emissor Rápido — um programa nunca baixa o instalador do outro).
- Não apague nem renomeie `emissor-lote.json`.
