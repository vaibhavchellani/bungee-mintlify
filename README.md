# Bungee Documentation (Mintlify)

Documentation for Bungee - seamless swaps between any blockchain.

## Prerequisites

- Node.js v18 or higher
- npm or yarn

## Local Development

1. **Install Mintlify CLI**
   ```bash
   npm install -g mintlify
   ```

2. **Run the development server**
   ```bash
   cd /path/to/bungee-mintlify
   mintlify dev
   ```

3. **Open in browser**
   ```
   http://localhost:3000
   ```

The dev server supports hot reload - changes to `.mdx` files will automatically refresh.

## Project Structure

```
bungee-mintlify/
├── docs.json              # Main configuration (navigation, theme, etc.)
├── images/                # Static assets (logos, diagrams)
├── overview/              # Overview documentation
│   ├── what-is-bungee.mdx
│   ├── routing-methods/   # Auto vs Manual mode docs
│   ├── chain-support.mdx
│   ├── refuel.mdx
│   └── ...
└── bungee-api/            # Integration documentation
    ├── integration-introduction.mdx
    ├── integration-guides/
    │   ├── auto-onchain-requests.mdx
    │   ├── auto-erc20-permit2.mdx
    │   ├── manual.mdx
    │   └── additional-guides/
    ├── api-reference/
    └── contract-addresses.mdx
```

## Configuration

The main configuration is in `docs.json`:
- **Navigation**: Defined in `navigation.tabs` and `navigation.groups`
- **Theme**: Uses "mint" theme with Bungee gold (#fdb850) as primary color
- **Tabs**: Overview, Integrate Bungee

## Deployment

Mintlify handles deployment automatically when connected to a GitHub repository. See [Mintlify deployment docs](https://mintlify.com/docs/deployment) for details.

## Links

- [Bungee Exchange](https://bungee.exchange)
- [Discord](https://discord.gg/DrvfYq6fvc)
- [GitHub](https://github.com/SocketDotTech)
