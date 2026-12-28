# Polkadex validator payout bot

Run this optional bot on your own server to claim staking rewards for the validator stashes you list. Each payout includes eligible nominators. Your separate fee account covers submission costs. The explorer can generate the configuration, and the bot runs independently.

**Start with a dry run.** This version still needs independent review, a supervised dry run against a node and a separately authorized minimal-balance trial. Keep live payouts off until the operator checks are complete. No key or funding is needed for the steps below.

## Check your setup

Use Node.js 22 or later from the repository root. Keep configuration and state outside the checkout.

```sh
npm ci --ignore-scripts
npm test
mkdir -p -m 700 "$HOME/payout-bot"
cp -n payout-bot/payout-bot.config.example.json "$HOME/payout-bot/payout-bot.config.json"
```

Replace both example addresses in `validators` with your own Polkadex stash addresses. Keep `"mode": "list"` and `"dryRun": true`. A missing or empty list and the old `"all"` mode are rejected. The bot checks the list you provide. It does not verify ownership.

```sh
node payout-bot/index.js --config "$HOME/payout-bot/payout-bot.config.json" --check-config
node payout-bot/index.js --config "$HOME/payout-bot/payout-bot.config.json" --once --dry-run
```

The first command validates the file offline. The second reads the chain once. Check the listed stashes, eras, pages and estimated fees. Never put a validator signing key, stash secret or controller secret into this bot.

See the [operator guide](payout-bot/README.md) for Docker, fee limits, monitoring and recovery. See [release checks](ACCEPTANCE.md) for outstanding validation.

## Origin

Extracted from [pdexplorer at fd7a28a](https://github.com/Polkadex-Substrate/pdexplorer/tree/fd7a28a1ea791f14267e261352c271c2272b2ca0) with the persistence and restart fixes from [PR #225](https://github.com/Polkadex-Substrate/pdexplorer/pull/225). The offline tests use a recorded Polkadex runtime 394 metadata fixture and a simulated provider.

## License

The standalone bot is licensed under the [GNU General Public License, version 3 only](./LICENSE)
(`GPL-3.0-only`). It comes without warranty. The [NOTICE](./NOTICE) preserves the MIT
notice for the original Explorer code and describes the changes.

If you redistribute a built image, include the notices and provide the corresponding
source for that version as required by the GPL. Dependencies retain their own terms.
