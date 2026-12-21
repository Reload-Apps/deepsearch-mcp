# DeepSearch for Claude

Find distinct companies, build a sourced company report, and research a vehicle
VIN from Claude. DeepSearch uses public evidence and your existing DeepSearch
account. Research may consume your included usage; this plugin cannot purchase
credits, subscribe, or top up an account.

This version is **0.1.2**. The package uses the same MIT license as
DeepSearch's public SDKs. It does not do general web research or coding work.

## Connect and use

Add DeepSearch from Claude's plugin directory. Open the plugin's Connectors tab,
connect DeepSearch, and sign in on the DeepSearch page that opens. Team or
Enterprise administrators may need to add the connector before members can
connect their own accounts. Then ask for the research you need in plain words.

Examples:

- “Find companies named OpenAI and distinguish the legal entities.”
- “Research Microsoft Corporation, domain microsoft.com, with sources.”
- “Research VIN 1HGCM82633A004352 and explain what the evidence cannot establish.”

The connector is `https://deepsearch.app/api/mcp/claude`. It provides only
`search_companies`, `build_company_dossier` and `lookup_vehicle`. People, contact,
image, photo-location, general web research and saved-report tools are unavailable.
Keep the original request key when retrying; a new key can start new research.
Sources may be incomplete or conflicting. Vehicle reports do not identify owners,
track vehicles or prove that missing history is a clean record.

Use public sources only. Do not use DeepSearch for surveillance, stalking,
harassment, or decisions
about employment, credit, housing, or insurance eligibility. Follow the
service's terms and applicable law when using public evidence.

## Privacy and support

Research inputs are sent to DeepSearch and its research providers. The service
can retain account, usage, request-recovery and research records as described in
the [privacy policy](https://deepsearch.app/privacy). Do not include secrets in
your requests. The plugin contains one skill, an icon and the address of the
DeepSearch connector. It runs no program on your computer.

[Setup documentation](https://deepsearch.app/api/docs/directory-connectors) ·
[Support](https://deepsearch.app/contact) ·
[Terms](https://deepsearch.app/terms)
