# Blockchain Betting

**English** | [Português](README.pt-BR.md)

Decentralized heads-or-tails betting platform. A Solidity smart contract records events and bets and distributes the prizes, without a central server.

University project for the Concurrency and Connectivity course (TEC 502) at the State University of Feira de Santana (UEFS), Brazil, developed in 2024 by Davi Jatobá Galdino and Gabriel Sena Barbosa.

This is an academic project. It runs only on a local blockchain, with test coins.

## How it works

1. An account creates an event.
2. Other accounts bet ETH on heads or tails. The creator cannot bet on their own event.
3. The creator sets the result and closes the event.
4. The contract sends 10% of the total to the creator and splits the rest among the winners, in proportion to each bet.

For example, with 2 ETH on heads, 3 ETH on tails and heads as the result, those who bet on heads receive 4.5 ETH and the creator receives 0.5 ETH.

## Tech stack

Solidity, Truffle, Ganache, Web3.js, React, TypeScript, Vite and Material UI.

## How to run

Requires Node.js, [Truffle](https://archive.trufflesuite.com/docs/truffle/) and [Ganache](https://archive.trufflesuite.com/docs/ganache/).

1. Start Ganache on `127.0.0.1:7545`, the default port of its desktop version.

2. In the project root, install the dependencies and deploy the contract:

   ```bash
   npm install
   truffle migrate --reset
   ```

3. Copy the `contract address` shown by Truffle to the `ContractAddress` constant in `interface/src/web3/web3.ts`.

4. Start the interface:

   ```bash
   cd interface
   npm install
   npm run dev
   ```

5. Open the address shown by Vite, usually `http://localhost:5173`. The interface uses the Ganache accounts, without a digital wallet.

## Contract functions

| Function | Description |
| --- | --- |
| `criarEvento` | Creates an event |
| `mostrarEventos` | Lists the events and the total amounts bet |
| `apostar` | Places a bet on heads (`1`) or tails (`2`) |
| `definirResultado` | Closes the event and distributes the prizes |
| `getApostas` | Lists the bets of an event |

## Project structure

```text
.
├── contracts/        # Smart contract
├── migrations/       # Contract deployment
├── build/            # Compiled contract, used by the interface
├── interface/        # React application
├── docs/             # Project report
└── truffle-config.js
```

The [full report](docs/relatorio.md), in Portuguese, presents the theoretical background, the tests and the results.
