# mero-share-ipo

A Node.js client for exploring selected MeroShare API workflows, including IPO listing, BO account lookup, application reporting, and an IPO application request.

- **npm package (published version 1.1.0):** [View mero-share-ipo 1.1.0 on npmx](https://npmx.dev/package/mero-share-ipo/v/1.1.0)
- **Source repository:** [anishjoshi1999/mero-share-ipo](https://github.com/anishjoshi1999/mero-share-ipo)
- **Issues and feature requests:** [GitHub Issues](https://github.com/anishjoshi1999/mero-share-ipo/issues)

> [!WARNING]
> **Experimental / educational software. Not an official CDSC or MeroShare product.**
>
> This package communicates with undocumented MeroShare service endpoints. Those endpoints, request fields, authentication behavior, and response formats can change without notice. Automated access or application submission may be restricted by MeroShare/CDSC terms or applicable rules. Confirm that your intended use is permitted before using it.
>
> The application method sends a state-changing request. Do not run it casually or assume that an HTTP success response proves an application was accepted. Verify the final application status in the official MeroShare interface. You are responsible for protecting your account and complying with applicable requirements.

## Package and source versions

The npmx link above intentionally points to the **published 1.1.0 package page**. The repository's current `package.json` identifies the checked-in source as version `1.1.1`. These are distinct references: the repository source version must not be assumed to be identical to the contents of the published 1.1.0 artifact. Use the npmx version page when inspecting the published package, and GitHub when reviewing the current source.

## What is implemented

The current source exports a CommonJS `MeroShareClient` class and implements:

- DP code lookup to obtain a MeroShare client ID.
- Login and in-memory authorization-token handling.
- Applicable IPO listing (page 1, up to 10 records).
- BO account detail retrieval.
- An IPO application submission request.
- IPO application report retrieval (page 1, up to 200 records).
- Detail retrieval for an individual application report.

The client uses Node.js built-in `fetch`. It does not use browser automation.

## Requirements

- Node.js 18 or later (global `fetch` is used).
- npm.
- Network access to the MeroShare service.
- A MeroShare account and the account information needed for the operations you choose to call.

## Installation

Install the published package:

```bash
npm install mero-share-ipo
```

Inspect or run the repository source:

```bash
git clone https://github.com/anishjoshi1999/mero-share-ipo.git
cd mero-share-ipo
npm install
```

## Configuration

For local development, create a `.env` file in your project root. Do not commit it; the repository's `.gitignore` excludes `.env`.

```env
MERO_SHARE_USERNAME=your_meroshare_username
MERO_SHARE_PASSWORD=your_meroshare_password
DP_ID=your_depository_participant_code

# Used only by the corresponding methods:
BOID=your_boid
CRN_NUMBER=your_crn
PIN=your_transaction_pin
SCRIPT=target_company_script
APPLIED_KITTA=10
```

The package constructor reads values passed to it; it does not load `.env` by itself. In your application, install and initialize dotenv if you want to load environment variables from a file:

```bash
npm install dotenv
```

Never commit credentials, BOID, CRN, transaction PIN, or authorization tokens. Do not print them in logs or include them in screenshots or issue reports. Use a secrets manager for deployed applications.

## Getting started

The repository's `index.js` exports the class directly. Use this CommonJS import:

```js
require("dotenv").config();
const MeroShareClient = require("mero-share-ipo");

const client = new MeroShareClient({
  username: process.env.MERO_SHARE_USERNAME,
  password: process.env.MERO_SHARE_PASSWORD,
  dpId: process.env.DP_ID,
});
```

### Authenticate

```js
async function main() {
  await client.login();
  console.log("Login completed.");
}

main().catch((error) => {
  console.error("MeroShare request failed:", error.message);
  process.exitCode = 1;
});
```

### List applicable IPOs

```js
const ipos = await client.fetchIPOs();

for (const ipo of ipos) {
  console.log({
    companyName: ipo.companyName,
    scrip: ipo.scrip,
    companyShareId: ipo.companyShareId,
  });
}
```

The current implementation requests only page 1 with a page size of 10. Pagination is not implemented. Returned records are service response objects, so their shape may change.

### Retrieve BO details

```js
const boDetails = await client.fetchBODetails(process.env.BOID);
console.log(boDetails);
```

Treat the returned account and bank details as sensitive. Avoid logging the full object in production.

### Submit an IPO application

**This operation submits a live, state-changing request; it is not a preview or dry run.** Review the implementation and confirm that the request fields are valid for the current service before considering it.

```js
const result = await client.applyForIPO({
  targetScript: process.env.SCRIPT,
  boid: process.env.BOID,
  crnNumber: process.env.CRN_NUMBER,
  appliedKitta: process.env.APPLIED_KITTA || "10",
  pin: process.env.PIN,
});

// Verify the actual application status in the official MeroShare interface.
```

Important source limitation: in the current implementation, the application payload assigns `boid: this.username`, even though `applyForIPO()` accepts a `boid` argument and BO details also return a BOID. This is an apparent implementation inconsistency and must be resolved and tested before relying on application submission. Do not assume this example is safe for a real transaction.

The method defaults `appliedKitta` to the string `"10"`. Pass an explicit value and independently verify the issue's permitted quantity and eligibility requirements.

### Retrieve application reports

```js
const reports = await client.fetchApplicationReports();

for (const report of reports) {
  console.log({
    scrip: report.scrip,
    companyName: report.companyName,
    applicantFormId: report.applicantFormId,
    appliedKitta: report.appliedKitta,
    receivedKitta: report.receivedKitta,
    status: report.statusName,
  });
}
```

The current implementation requests page 1 with a page size of 200; it does not paginate.

### Retrieve application details

```js
const detail = await client.fetchApplicationDetail(applicantFormId);

console.log({
  applicantFormId: detail.applicantFormId,
  appliedKitta: detail.appliedKitta,
  receivedKitta: detail.receivedKitta,
  status: detail.statusName,
  stage: detail.stageName,
  remark: detail.reasonOrRemark || detail.meroshareRemark,
});
```

Use an `applicantFormId` obtained from an application report.

## API reference

Create a client with:

```js
const client = new MeroShareClient({ username, password, dpId });
```

| Method | Parameters | Purpose |
| --- | --- | --- |
| `login()` | None | Resolves the DP code and authenticates. |
| `fetchIPOs()` | None | Returns applicable IPO records from the first page (up to 10). |
| `fetchBODetails(boid)` | `boid` | Retrieves BO account details. |
| `applyForIPO(options)` | `targetScript`, `boid`, `crnNumber`, `appliedKitta`, `pin` | Sends an IPO application request. State-changing; see warning above. |
| `fetchApplicationReports()` | None | Returns application reports from the first page (up to 200). |
| `fetchApplicationDetail(applicantFormId)` | `applicantFormId` | Retrieves one application's detail. |

All public methods are asynchronous and return Promises. Authenticated requests use the internal `authFetch()` helper. It logs in when no token is present and retries once after an HTTP 401 response. There is no general retry/backoff policy for network failures or other HTTP status codes.

### Error handling

Handle rejected Promises with `try/catch`:

```js
try {
  await client.login();
  const ipos = await client.fetchIPOs();
  console.log(`Retrieved ${ipos.length} IPO records.`);
} catch (error) {
  // Never log credentials, PINs, BO details, or authorization headers.
  console.error("Request failed:", error.message);
}
```

The implementation throws errors for unsuccessful HTTP responses and login failures. Error messages may contain status codes or service-provided messages. Do not assume every error response contains valid JSON.

## Repository structure

```text
mero-share-ipo/
├── index.js             # CommonJS package entry point
├── src/
│   └── meroShare.js     # MeroShareClient implementation
├── test.js              # Live integration/example script
├── package.json
├── package-lock.json
├── README.md
├── ROADMAP.md
├── CONTRIBUTING.md
├── SECURITY.md
├── CODE_OF_CONDUCT.md
└── LICENSE
```

## Development and tests

Install dependencies:

```bash
npm install
```

The package currently defines:

```bash
npm test
```

**Caution:** `test.js` is a live integration/example script, not an isolated unit-test suite. It attempts to authenticate using environment variables and may submit an IPO application when an applicable IPO is found. Review the script before running it; do not execute it casually with a real account. The repository does not yet contain mocked API tests that safely cover success and failure cases.

## Known limitations

- Relies on undocumented endpoints and response structures that can change without notice.
- No pagination for IPOs or application reports.
- No configurable request timeout or cancellation support.
- No general retry/backoff policy for transient errors.
- No input validation for credentials, BOID, CRN, PIN, script, or share quantity.
- Authorization token is stored in memory; there is no explicit logout/session invalidation method.
- Console logging is used instead of an injectable structured logger.
- The application payload currently uses `this.username` for its `boid` field; this requires correction and tests.
- The existing test script performs live integration actions rather than isolated automated tests.

## Security and responsible use

- Keep passwords, BOID, CRN, transaction PIN, and tokens private.
- Do not commit secrets or expose them in logs, screenshots, support requests, or pull requests.
- Avoid running this package on shared or untrusted machines.
- Confirm that automated access and any state-changing action are permitted before use.
- Verify every submitted application through the official MeroShare interface.
- Report security vulnerabilities privately using the process in [SECURITY.md](SECURITY.md).

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md). Changes to API behavior should include tests and corresponding documentation updates.

## Future development

See [ROADMAP.md](ROADMAP.md) for proposed improvements, priorities, and acceptance criteria. Roadmap items are plans, not existing capabilities or guarantees.

## License

MIT. See [LICENSE](LICENSE).
