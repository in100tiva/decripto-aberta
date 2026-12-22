# ADR 0001: linguagens

- **Data:** 2026-12-22
- **Estado:** aceita

## Contexto

O projeto precisa de segurança de memória, bibliotecas Ethereum maduras e execução no aparelho do usuário. Rust e Go eram as opções preferidas.

## Decisão

| Parte | Escolha | Motivo |
|---|---|---|
| Núcleo e coleta | Rust + Alloy | Desempenho, tipos fortes para dinheiro e acesso Ethereum |
| Banco | SQLite cifrado | Dados ficam em um arquivo do usuário |
| Aplicativo | Tauri | Janela local com lógica em Rust |
| Privacidade de rede | Tor e verificação com Helios (em avaliação) | Reduz o que o provedor descobre e em que ele pode mentir |

Rust foi escolhido no lugar de Go porque cobre os três projetos da série com um só ecossistema: Alloy, WebAssembly e ferramentas de ZK. Go continua sendo boa opção para serviços de rede, que este projeto não tem.

## Consequências

- Uma linguagem principal para aprender e revisar.
- Compilação mais lenta e curva inicial maior que em Go.
