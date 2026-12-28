# Validator release checks

The operator checks tracked in [pdexplorer #209](https://github.com/Polkadex-Substrate/pdexplorer/issues/209) remain open for this standalone bot. A passing offline test suite does not authorize a live transaction.

- [ ] Independently review the exact release commit, including stash selection, fee limits, signing, status persistence, lock recovery and the container build.
- [ ] Build the image and run the offline configuration check as the unprivileged container user.
- [ ] With a validator operator, run once against the intended network with dry run enabled and no fee key. Verify chain identity, selected stashes, unpaid pages, fee estimates and that nothing was signed or sent. Compare with the explorer.
- [ ] With separate explicit operator authorization, supervise a minimal-balance trial using a dedicated fee account, one selected stash and a one-call limit. Confirm the final on-chain outcome and actual fee. Return to dry run and verify that the paid page is excluded on restart.

Record the commit, network, time, redacted evidence and outcome for each check. Keep credentials, private endpoints, key files and real configuration out of Git and issue reports.
