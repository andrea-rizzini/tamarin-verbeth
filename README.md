# tamarin-verbeth

Symbolic model of the Verbeth handshake in the [Tamarin prover](https://tamarin-prover.com).

## Install

```
brew install tamarin-prover/tap/tamarin-prover
```

## Usage

```
tamarin-prover --prove -D=CHECK -D=CTX verbeth_c1.spthy
```

Interactive mode (http://127.0.0.1:3001):

```
tamarin-prover interactive -D=CHECK -D=CTX .
```
