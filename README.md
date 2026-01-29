# wp-woocommerce-claude-skill

WooCommerce development skill covering custom product types, payment gateways, shipping methods, HPOS, REST API extensions, cart/checkout customization, and Blocks integration.

## Installation

### Claude Code Plugin Marketplace

```bash
/plugin install https://github.com/xonack/wp-woocommerce-claude-skill
```

### Manual Installation

Copy the skill file to your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/wp-woocommerce
cp skills/wp-woocommerce/SKILL.md ~/.claude/skills/wp-woocommerce/SKILL.md
```

## Usage

Once installed, the skill activates automatically when working on relevant WordPress tasks. You can also invoke it directly:

```
/wp-woocommerce
```

## Structure

```
wp-woocommerce-claude-skill/
├── README.md
├── LICENSE
├── .claude-plugin/
│   └── plugin.json
└── skills/
    └── wp-woocommerce/
        └── SKILL.md
```

## Contributing

PRs welcome. Please follow the [Agent Skills specification](https://agentskills.io/specification) for SKILL.md format.

## License

MIT
