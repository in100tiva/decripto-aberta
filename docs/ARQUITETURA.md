# Arquitetura

```mermaid
flowchart LR
  R[RPC do usuário via Tor] --> B[(Camada bruta imutável)]
  C[CSV] --> B
  B --> N[(Livro de partidas)]
  P[Plugins DeFi] --> N
  N --> F[(Camada fiscal)]
  Q[PTAX e preços] --> F
  L[Regras versionadas] --> F
  F --> S[Relatório, CSV e DeCripto]
```

## Dados

São três camadas: **bruta** (o que veio da rede, imutável), **normalizada** (livro de partidas) e **fiscal** (classe e valor em reais). Cada camada é recalculável a partir da anterior, e cada número aponta para sua origem.

## Princípios

1. **Núcleo puro, bordas finas:** regra de negócio não acessa rede, disco nem tela.
2. **Entrada hostil:** tudo que vem de fora é validado em tipos estritos.
3. **Falha visível:** sem dado ou recurso combinado, o programa para e explica.
4. **Reprodutível:** a mesma entrada e a mesma versão geram o mesmo resultado.
5. **Privacidade por padrão:** sem conta, telemetria ou analytics.

## Invariantes

1. O programa nunca pede chave privada nem frase de recuperação.
2. Todo valor do relatório leva ao dado bruto.
3. Lacuna de dados impede conclusão positiva.
4. Com Tor ligado, não existe conexão direta.
5. Dinheiro nunca usa ponto flutuante.

## Referências

- [EIP-1186](https://eips.ethereum.org/EIPS/eip-1186): eth_getProof
- [Alloy](https://github.com/alloy-rs/alloy): biblioteca Ethereum em Rust
- [Arti, do Tor Project](https://arti.torproject.org/): Tor em Rust
- [cryo, da Paradigm](https://github.com/paradigmxyz/cryo): extração de dados da blockchain em Rust
- [cargo-deny](https://github.com/EmbarkStudios/cargo-deny)
- [Helios, da a16z](https://github.com/a16z/helios): light client que verifica respostas do RPC
- [IN RFB 2.291/2025](https://www.normaslegais.com.br/legislacao/instrucao-normativa-rfb-2291-2025.htm)
- [LINDDUN](https://linddun.org/): modelagem de ameaças de privacidade
- [Manual de leiaute da DeCripto v1](https://www.gov.br/receitafederal/pt-br/centrais-de-conteudo/publicacoes/manuais/manual-orientacao-leiaute-criptoativos/manual-de-orientacao-do-leiaute-da-decripto-v1.pdf) (pediu login em 22/12/2026)
- [cargo-nextest](https://github.com/nextest-rs/nextest)
- [OpenZeppelin Contracts](https://docs.openzeppelin.com/contracts/5.x/)
- [proptest](https://github.com/proptest-rs/proptest)
- [PTAX, dados abertos do Banco Central](https://dadosabertos.bcb.gov.br/dataset/dolar-americano-usd-todos-os-boletins-diarios)
- [Reth, da Paradigm](https://github.com/paradigmxyz/reth): nó Ethereum em Rust, referência de organização de workspace
- [rotki](https://github.com/rotki/rotki): portfólio local-first (AGPL: estudar o desenho, não copiar código)
- [rusqlite](https://github.com/rusqlite/rusqlite)
- [SLSA](https://slsa.dev/): integridade da cadeia de build
- [Tauri](https://github.com/tauri-apps/tauri)
- [Uniswap v4 core](https://github.com/Uniswap/v4-core)
- [Is Your Wallet Snitching On You?](https://arxiv.org/abs/2306.08170): vazamento de endereços
