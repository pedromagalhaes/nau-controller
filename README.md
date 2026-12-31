# NAU controller

This installation coordinates nau-web, nau-lib-ui and nau-lib-core. The [engine](https://github.com/pedromagalhaes/ai-delivery-sandbox/tree/769e648687494517276b60e385059b98314400d9) owns delivery logic and shared policy. The seven workflows must match the same reviewed engine revision.

## Activation checklist

1. Run PR checks. Require the regression check and Owner approval on main. Protect run-log and restrict writes to the delivery identity. Use the same Actions restrictions as the existing installation.
2. Install the dedicated GitHub App on this controller and the three targets. Configure the [installation settings](https://github.com/pedromagalhaes/ai-delivery-sandbox/blob/769e648687494517276b60e385059b98314400d9/docs/jira-delivery.md). Keep approval variables unset. Never copy a previous approval.
3. Protect the jira-sync environment with the designated human reviewer before adding its separate credentials. Verify the service identity in check-account mode. Keep automatic writes disabled during rehearsal.
4. Verify each target in access mode and use Jira intake in preview mode. Run no model deliveries during setup.
5. Preserve historic run links. Verify the site reads both the archived records and the new controller before switching the delivery entry point. End pending deliveries on the previous controller first. Never authorize the same transition twice.

## Operation

Codex is the default agent. Each paid delivery needs a fresh human transition, a separately approved budget within the configured maximum and manual review of the proposed changes. The qa-handoff profile moves an approved ticket to Ready for QA only after a verified web deployment and checklist readback. Keep the sync role excluded from every other transition. Review the protected preview and use its confirmation for apply. Do not merge automatically.

## Interrupted deliveries

Use [manual reconciliation](https://github.com/pedromagalhaes/ai-delivery-sandbox/blob/769e648687494517276b60e385059b98314400d9/docs/jira-delivery.md#manual-reconciliation-of-an-interrupted-delivery) only after verifying the private billing evidence. The protected `budget-review` environment requires an explicit operator approval. A new delivery still requires fresh Jira approval.
