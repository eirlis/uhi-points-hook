## UHI-Points-Hook (with Decay and Redemption mechanism)

As a part of the UHI assignment, I've implemented a [PointsHook](https://github.com/haardikk21/points-hook) contract, but with custom functionality of the points decaying over time, and the possibility to redeem the points (w/o any logic behind it, though). 
Decay mechanism could potentially encourage users to stay active, because if the don't - the point value decreases over time, therefore, the users are motivated to trade more in order to maintain and grow their points. And redemption mechanism allows users to convert their points to something valuable by burning them - like other NFTs, coupons, even physical items.

## Foundry

**Foundry is a blazing fast, portable and modular toolkit for Ethereum application development written in Rust.**

Foundry consists of:

-   **Forge**: Ethereum testing framework (like Truffle, Hardhat and DappTools).
-   **Cast**: Swiss army knife for interacting with EVM smart contracts, sending transactions and getting chain data.
-   **Anvil**: Local Ethereum node, akin to Ganache, Hardhat Network.
-   **Chisel**: Fast, utilitarian, and verbose solidity REPL.

## Documentation

https://book.getfoundry.sh/

## Usage

### Build

```shell
$ forge build
```

### Test

```shell
$ forge test
```

### Format

```shell
$ forge fmt
```

### Gas Snapshots

```shell
$ forge snapshot
```

### Anvil

```shell
$ anvil
```

### Deploy

```shell
$ forge script script/Counter.s.sol:CounterScript --rpc-url <your_rpc_url> --private-key <your_private_key>
```

### Cast

```shell
$ cast <subcommand>
```

### Help

```shell
$ forge --help
$ anvil --help
$ cast --help
```
