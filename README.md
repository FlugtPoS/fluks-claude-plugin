# Fluks plugin for Claude

The official [Fluks](https://fluks.md) plugin marketplace for Claude. It holds one plugin, `fluks-pos`, which connects
Claude to your restaurant or bar data in Fluks through the read-only Fluks connector and adds skills for checking
your setup and understanding an owner's vocabulary in English, Romanian and Russian.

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

You need a Fluks account whose organization has the connector switched on by Fluks support, and a Claude plan that
allows custom connectors. See the [plugin README](plugins/fluks-pos/README.md) for what the plugin does, what it can read,
and how to add the optional connector for changes.

## Contents

```
.claude-plugin/marketplace.json   the marketplace
plugins/fluks-pos/                    the Fluks plugin: connector, skills and icons
```

## Support

- Support: [support@fluks.md](mailto:support@fluks.md)
- Privacy policy: https://fluks.md/en/privacy/

## License

MIT, see [LICENSE](LICENSE). The Fluks name and logo are trademarks of Fluks and are not covered by the license.
