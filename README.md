# Sui Collect Smart Contract

A decentralized NFT marketplace smart contract built on the Sui blockchain that enables users to create, trade, and manage digital collectibles with built-in royalty support.

## Features

- **NFT Creation**: Mint unique digital collectibles with content verification
- **Collection Management**: Create and manage collections with customizable parameters
- **Marketplace Functionality**: List, buy, and transfer NFTs
- **Royalty System**: Automatic royalty distribution to original creators
- **Edition Control**: Support for limited edition NFTs
- **Derivative Works**: Optional allowance for derivative works
- **Security**: Built-in duplicate prevention and ownership verification

## Smart Contract Components

### Structures

- `Collectible`: Represents an individual NFT with unique properties
- `Collection`: Manages collection-wide parameters and metadata
- `Registry`: Maintains a record of all content hashes to prevent duplicates
- `Listing`: Contains information about NFTs listed for sale
- `Kiosk`: Marketplace functionality for NFT trading

### Events

- `MintEvent`: Triggered when a new NFT is created
- `TransferEvent`: Emitted during NFT transfers
- `ListEvent`: Fired when an NFT is listed for sale
- `BuyEvent`: Records NFT purchases and royalty payments
- `BurnEvent`: Tracks NFT burning/deletion events

## Error Codes

- `E_DUPLICATE`: Attempt to mint with duplicate content
- `E_NOT_OWNER`: Operation by non-owner
- `E_NOT_LISTED`: Attempt to buy unlisted NFT
- `E_ALREADY_LISTED`: Attempt to list already listed NFT
- `E_COLLECTION_FULL`: Collection reached maximum editions
- `E_NOT_COLLECTION_ADMIN`: Unauthorized collection management
- `E_INSUFFICIENT_PAYMENT`: Inadequate payment for purchase
- `E_INVALID_HASH_LENGTH`: Invalid content hash format

## Development

### Prerequisites

- Sui SDK
- Move Compiler
- Basic understanding of Sui blockchain and Move language

### Installation

1. Clone the repository:
```bash
git clone https://github.com/Kingvic300/Sui-Collect-Smart-Contract.git
cd Sui-Collect-Smart-Contract
```

2. Build the project:
```bash
sui move build
```

3. Run tests:
```bash
sui move test
```

## License

This project is open source. Feel free to use, modify, and distribute as per the license terms.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Author

Created by [Kingvic300](https://github.com/Kingvic300)