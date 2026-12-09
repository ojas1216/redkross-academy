# Academy and Cyber Casino review

The companion [Cyber Casino repository](https://github.com/ojas1216/redkross-cyber-casino) is private. Use its [review branch](https://github.com/ojas1216/redkross-cyber-casino/tree/review/casino-academy-integration) at commit [4e5eef3](https://github.com/ojas1216/redkross-cyber-casino/commit/4e5eef3dfea92c15daddbd2dfb9fd442f7644bb0). The tested Casino code is `bb6b573`. The branch head adds the Academy link.

## Academy source and patch order

These are targeted patches from the newer Academy developer handover. Apply or review each patch against its matching source revision. The public `main` branch predates that handover.

| Change | Patch | Local parent |
| --- | --- | --- |
| Casino proxy, navigation, shared wallet schema and Token Store | [c67cc59](../patches/academy-casino-integration-c67cc59.patch) | `e9fa979` |
| Learner certificate recovery and final-bank checks | [d9154c8](../patches/academy-learner-reliability-d9154c8.patch) | `e588d4f` |
| Dependency remediation | [3b80358](../patches/academy-dependency-security-3b80358.patch) | `d9154c8` |

## Local combined preview

Use one synthetic Firebase project and an isolated PostgreSQL database for both services. Apply Academy's migrations, which include the shared wallet schema. Bind Casino and Academy to loopback. Build Casino in Academy mode with `VITE_BASE_PATH=/casino/` and Academy with `VITE_CASINO_URL=/casino/`. Set Academy's `CASINO_UPSTREAM` to the Casino loopback URL. Use the same Firebase web configuration in both builds.

The local preview verified that an Academy sign-in opened Casino as the same learner, that both services showed the same wallet balance, and that a practice round left the balance unchanged. Casino passed 52 tests. Academy passed 264 API checks and its dependency audit.

For production, use separate browser origins on the existing tunnel and app-scoped authentication. Verify registered-account eligibility, wallet conversion policy and capacity under mixed Academy and Casino load before public cutover.
