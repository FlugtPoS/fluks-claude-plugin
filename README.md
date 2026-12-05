# Fluks plugin for Claude

The official [Fluks](https://fluks.md) plugin marketplace for Claude. It holds one plugin, `fluks-pos`, with two skills
for working with your restaurant or bar data in Fluks: checking your setup for errors and understanding an owner's
vocabulary in English, Romanian and Russian. The data itself comes from **FluksPOS**, the Fluks connector in the Claude
directory, which you add separately.

## Install in Claude Code

```
/plugin marketplace add FlugtPoS/fluks-claude-plugin
/plugin install fluks-pos@fluks-pos
```

Or from a terminal:

```
claude plugin marketplace add FlugtPoS/fluks-claude-plugin
claude plugin install fluks-pos@fluks-pos
```

You also need the FluksPOS connector and a Fluks account whose organization has it switched on. See the
[plugin README](plugins/fluks-pos/README.md) for how to add the connector, what it can read and how changes work.

## Contents

```
.claude-plugin/marketplace.json   the marketplace
plugins/fluks-pos/                the Fluks plugin: skills and icon
```

## Support

- Support: [support@fluks.md](mailto:support@fluks.md)
- Privacy policy: https://fluks.md/en/privacy/

## License

MIT, see [LICENSE](LICENSE). The Fluks name and logo are trademarks of Fluks and are not covered by the license.
