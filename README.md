# Apostas em Blockchain

**Português** | [English](README.en.md)

Plataforma descentralizada de apostas em cara ou coroa. Um contrato inteligente em Solidity registra os eventos e as apostas e distribui os prêmios, sem um servidor central.

Projeto do Problema 3 da disciplina TEC 502 (MI - Concorrência e Conectividade), da Universidade Estadual de Feira de Santana (UEFS), desenvolvido em 2024 por Davi Jatobá Galdino e Gabriel Sena Barbosa.

O projeto é acadêmico e usa apenas uma blockchain local, com moedas de teste.

## Como funciona

1. Uma conta cria um evento.
2. Outras contas apostam ETH em cara ou coroa. O criador não pode apostar no próprio evento.
3. O criador define o resultado e encerra o evento.
4. O contrato envia 10% do total ao criador e divide o restante entre os vencedores, em proporção ao valor de cada aposta.

Por exemplo, com 2 ETH em cara, 3 ETH em coroa e resultado cara, quem apostou em cara recebe 4,5 ETH, e o criador recebe 0,5 ETH.

## Tecnologias

Solidity, Truffle, Ganache, Web3.js, React, TypeScript, Vite e Material UI.

## Como executar

Requer Node.js, [Truffle](https://archive.trufflesuite.com/docs/truffle/) e [Ganache](https://archive.trufflesuite.com/docs/ganache/).

1. Inicie o Ganache em `127.0.0.1:7545`, a porta padrão da versão com interface gráfica.

2. Na raiz do projeto, instale as dependências e publique o contrato:

   ```bash
   npm install
   truffle migrate --reset
   ```

3. Copie o `contract address` mostrado pelo Truffle para a constante `ContractAddress`, em `interface/src/web3/web3.ts`.

4. Inicie a interface:

   ```bash
   cd interface
   npm install
   npm run dev
   ```

5. Abra o endereço mostrado pelo Vite, normalmente `http://localhost:5173`. A interface usa as contas do Ganache, sem carteira digital.

## Funções do contrato

| Função | O que faz |
| --- | --- |
| `criarEvento` | Cria um evento |
| `mostrarEventos` | Lista os eventos e os totais apostados |
| `apostar` | Registra uma aposta em cara (`1`) ou coroa (`2`) |
| `definirResultado` | Encerra o evento e distribui os prêmios |
| `getApostas` | Lista as apostas de um evento |

## Estrutura

```text
.
├── contracts/        # Contrato inteligente
├── migrations/       # Publicação do contrato
├── build/            # Contrato compilado, usado pela interface
├── interface/        # Aplicação React
├── docs/             # Relatório do projeto
└── truffle-config.js
```

O [relatório completo](docs/relatorio.md) apresenta a fundamentação teórica, os testes e os resultados.
