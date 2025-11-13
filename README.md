# Hello World - Soroban Smart Contract

A simple smart contract for the Stellar blockchain using Soroban SDK.

## 📋 Description

This is the first smart contract developed as part of the **Codigo Futura** training program by **Buen dia Builders**, **BAF**, and **StellarOrg**. It demonstrates the fundamental structure of a Soroban smart contract with a basic "Hello World" implementation.

## 🎓 Training Program

This contract was created as part of the Codigo Futura blockchain development course, a collaborative initiative by:
- **Buen dia Builders**
- **BAF (Blockchain Acceleration Foundation)**
- **StellarOrg**

## 🚀 Features

- Minimalist contract using `#![no_std]`
- Implementation of a `hello` function that accepts a Symbol parameter
- Returns a Symbol with the "Hello" message
- Includes unit tests

## 📦 Requirements

- Rust (2021 edition or higher)
- Soroban SDK
- Cargo

## 🛠️ Installation

Clone the repository:

```bash
git clone <your-repository>
cd hello-world
```

## 🔨 Build

To compile the contract:

```bash
cargo build --target wasm32-unknown-unknown --release
```

## 🧪 Testing

To run the tests:

```bash
cargo test
```

## 📁 Project Structure

```
.
├── Cargo.toml          # Project configuration and dependencies
├── lib.rs              # Main contract implementation
└── test.rs             # Unit tests
```

## 📖 Usage

The contract exposes one public function:

### `hello(env: Env, to: Symbol) -> Symbol`

Returns a Symbol with the "Hello" message.

**Parameters:**
- `env`: The Soroban execution environment
- `to`: A Symbol (currently unused in the implementation)

**Returns:**
- A Symbol with the value "Hello"

## 🔧 Usage Example

```rust
let env = Env::default();
let contract_id = env.register(HelloContract, ());
let client = HelloContractClient::new(&env, &contract_id);

let greeting = client.hello(&symbol_short!("World"));
// greeting = Symbol("Hello")
```

## 📚 Resources

- [Soroban Documentation](https://soroban.stellar.org/docs)
- [Stellar Developer Docs](https://developers.stellar.org/)
- [Soroban SDK](https://github.com/stellar/rs-soroban-sdk)
- [Codigo Futura Program](https://github.com/BuenDia-Builders/codigofutura)



## 🙏 Acknowledgments

Special thanks to **Buen dia Builders**, **BAF**, and **StellarOrg** for providing the Codigo Futura training program and making blockchain education accessible.


---

⭐ If you found this project useful, consider giving it a star on GitHub!

**#CodigoFutura #Soroban #Stellar #Blockchain**
