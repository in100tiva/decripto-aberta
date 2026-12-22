# DeCripto Aberta

> **Estado:** planejamento. Ainda não há código funcionando.

Quem opera cripto sem corretora e passa de R$ 35 mil em operações no mês precisa declarar à Receita Federal ([IN RFB 2.291/2025, art. 5º](https://www.normaslegais.com.br/legislacao/instrucao-normativa-rfb-2291-2025.htm)). A DeCripto Aberta reúne as operações, explica cada valor e prepara a declaração.

**English:** Local-first app that reads self-custody wallets, classifies on-chain operations and prepares the Brazilian DeCripto monthly report. No account, no telemetry.

## Tecnologia

| Parte | Escolha | Motivo |
|---|---|---|
| Núcleo e coleta | Rust + Alloy | Desempenho, tipos fortes para dinheiro e acesso Ethereum |
| Banco | SQLite cifrado | Dados ficam em um arquivo do usuário |
| Aplicativo | Tauri | Janela local com lógica em Rust |
| Privacidade de rede | Tor e verificação com Helios (em avaliação) | Reduz o que o provedor descobre e em que ele pode mentir |

## Como funciona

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

Leia também: [arquitetura](docs/ARQUITETURA.md) · [modelo de ameaças](docs/MODELO-DE-AMEACAS.md) · [como contribuir](CONTRIBUTING.md) · [segurança](SECURITY.md)

## Limites

A ferramenta organiza e calcula; não substitui contador nem advogado. O arquivo oficial depende do manual de leiaute, que ainda precisa ser lido (issue #3). Privacidade de rede não esconde operações da Receita: o objetivo é declarar certo sem expor a carteira a terceiros.

## Roteiro

São 42 etapas. Cada issue vira um PR de até 500 linhas.

### 1. Fundação

- [#1](https://github.com/in100tiva/decripto-aberta/issues/1) Criar o workspace Rust e o CI
- [#2](https://github.com/in100tiva/decripto-aberta/issues/2) Proteger a cadeia de dependências
- [#3](https://github.com/in100tiva/decripto-aberta/issues/3) Mapear a norma e o leiaute oficial
- [#4](https://github.com/in100tiva/decripto-aberta/issues/4) Modelar dinheiro, ativo e operação

### 2. Coleta

- [#5](https://github.com/in100tiva/decripto-aberta/issues/5) Criar a camada bruta imutável
- [#6](https://github.com/in100tiva/decripto-aberta/issues/6) Cifrar o banco local
- [#7](https://github.com/in100tiva/decripto-aberta/issues/7) Conectar ao RPC escolhido pelo usuário
- [#8](https://github.com/in100tiva/decripto-aberta/issues/8) Coletar blocos com retomada
- [#9](https://github.com/in100tiva/decripto-aberta/issues/9) Tratar reorganização e finalidade
- [#10](https://github.com/in100tiva/decripto-aberta/issues/10) Coletar transferências de tokens
- [#11](https://github.com/in100tiva/decripto-aberta/issues/11) Coletar ETH e taxas
- [#12](https://github.com/in100tiva/decripto-aberta/issues/12) Importar extratos em CSV
- [#13](https://github.com/in100tiva/decripto-aberta/issues/13) Reconciliar saldo calculado e saldo real

### 3. Privacidade

- [#14](https://github.com/in100tiva/decripto-aberta/issues/14) Encaminhar conexões por Tor
- [#15](https://github.com/in100tiva/decripto-aberta/issues/15) Reduzir a ligação entre carteiras
- [#16](https://github.com/in100tiva/decripto-aberta/issues/16) Verificar respostas do RPC
- [#17](https://github.com/in100tiva/decripto-aberta/issues/17) Remover dados pessoais de logs e erros

### 4. Classificação

- [#18](https://github.com/in100tiva/decripto-aberta/issues/18) Montar o livro de partidas
- [#19](https://github.com/in100tiva/decripto-aberta/issues/19) Reconhecer transferências próprias
- [#20](https://github.com/in100tiva/decripto-aberta/issues/20) Criar o motor de regras fiscais
- [#21](https://github.com/in100tiva/decripto-aberta/issues/21) Definir o contrato dos plugins DeFi
- [#22](https://github.com/in100tiva/decripto-aberta/issues/22) Reconhecer trocas na Uniswap
- [#23](https://github.com/in100tiva/decripto-aberta/issues/23) Reconhecer empréstimos na Aave
- [#24](https://github.com/in100tiva/decripto-aberta/issues/24) Classificar staking e airdrops
- [#25](https://github.com/in100tiva/decripto-aberta/issues/25) Isolar tokens de spam
- [#26](https://github.com/in100tiva/decripto-aberta/issues/26) Permitir classificação manual com histórico

### 5. Valores

- [#27](https://github.com/in100tiva/decripto-aberta/issues/27) Obter o dólar PTAX
- [#28](https://github.com/in100tiva/decripto-aberta/issues/28) Obter preço histórico dos tokens
- [#29](https://github.com/in100tiva/decripto-aberta/issues/29) Converter operações para reais
- [#30](https://github.com/in100tiva/decripto-aberta/issues/30) Calcular o total mensal e o limite

### 6. Saída

- [#31](https://github.com/in100tiva/decripto-aberta/issues/31) Gerar o relatório de conferência
- [#32](https://github.com/in100tiva/decripto-aberta/issues/32) Exportar CSV documentado
- [#33](https://github.com/in100tiva/decripto-aberta/issues/33) Gerar o arquivo da DeCripto
- [#34](https://github.com/in100tiva/decripto-aberta/issues/34) Validar o arquivo antes da entrega

### 7. Uso

- [#35](https://github.com/in100tiva/decripto-aberta/issues/35) Entregar a linha de comando completa
- [#36](https://github.com/in100tiva/decripto-aberta/issues/36) Criar o aplicativo de computador
- [#37](https://github.com/in100tiva/decripto-aberta/issues/37) Criar as telas de carteiras e pendências
- [#38](https://github.com/in100tiva/decripto-aberta/issues/38) Criar a tela do mês
- [#39](https://github.com/in100tiva/decripto-aberta/issues/39) Fazer backup e apagar tudo

### 8. Lançamento

- [#40](https://github.com/in100tiva/decripto-aberta/issues/40) Criar a carteira de demonstração
- [#41](https://github.com/in100tiva/decripto-aberta/issues/41) Revisar com contador e testar com usuários
- [#42](https://github.com/in100tiva/decripto-aberta/issues/42) Publicar a versão 0.1 verificável

## Licença

[Apache-2.0](LICENSE)
