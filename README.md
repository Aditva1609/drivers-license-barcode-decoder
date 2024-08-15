# AAMVA driver license barcode parser (PDF417) (runs in your browser)

Turn the raw text of a driver license barcode into a clean record: names, dates, address and license number.

## Usage

Open `index.html` through any static server. ES modules do not load from `file://`, so from the repository folder:

```bash
cd drivers-license-barcode-decoder
python -m http.server 8000
# then open http://localhost:8000
```

Everything runs in the browser and nothing is uploaded. To host it, publish the repo with GitHub Pages (Settings, Pages, deploy from the main branch). A sample file to try is in `examples/` (`sample-barcode.txt`), made up for the tests.

## Usage

The logic lives in `src/core.js` and has no DOM dependency, so you can import it into your own page or bundler too:

```js
import { readFileSync } from "node:fs";
import { parseAamva } from "./src/core.js";

const text = readFileSync("examples/sample-barcode.txt", "utf8");
const result = parseAamva(text);
console.log(result);
```

## How it works

- Reads the compliance header (`@`, separators, `ANSI `), the issuer identification number, the version numbers and the subfile directory.
- Uses the directory offsets and lengths to cut out the DL or ID subfile, then splits it into elements of a three-letter code and a value.
- Maps the common codes (DAQ, DCS, DAC, DBB, DBA and friends) to readable names and keeps the raw map too.
- Dates are MMDDCCYY for US issuers and CCYYMMDD for Canadian ones (DCG = CAN), and come out as ISO dates. The sex code (1, 2, 9) becomes M, F or X.

## What it does not do

- This parses decoded text. It does not read the image: use a PDF417 decoder (ZXing, zbar and others) first.
- Optional and jurisdiction-specific elements are returned in the raw map but not named.
- A barcode can be forged as easily as the printed side, so a parsed record is not proof of authenticity.

## Checking it works

There are no test dependencies. Run `node --test`; the cases are data in `test/cases.json`, so adding one is a few lines of JSON.

## Next step

Barcode data is one source. FaceOnLive's ID document recognition SDK reads MRZ, barcodes and printed fields from ID images on-premise, so the fields can be cross-checked against each other.

[FaceOnLive](https://faceonlive.com) · [GitHub](https://github.com/FaceOnLive)

## License

MIT, see [LICENSE](LICENSE).
