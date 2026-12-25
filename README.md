# NumberToLetter

`numlett` spells out whole numbers in Spanish. The package returns uppercase text without accent marks.

```js
import numlett from "numlett";

numlett(100);     // "CIEN"
numlett(123);     // "CIENTO VEINTITRES"
numlett(1300000); // "UN MILLON TRESCIENTOS MIL"
```

## Install

```sh
npm install numlett
```

## Why the extra “TO”?

In Spanish, exactly one hundred is *cien*. Add another number and it becomes *ciento*, as in *ciento veintitrés*. The [hundreds module](src/lib/hundreds.js) handles that distinction. The [tests](src/test/hundreds.test.js) show the expected output for both forms.

The examples follow the package’s spelling convention. For publication, review accents and agreement with the noun that follows the number. The examples here cover positive integers, not currency formatting or fractions.

## Tests

With development dependencies installed, run `npm test`. The [Jest suites](src/test) cover units, tens, hundreds, thousands and [millions](src/test/millions.test.js).

## Feedback

Send [@Wiar8](https://github.com/Wiar8) an example with the input, expected spelling and actual output in a [GitHub issue](https://github.com/Wiar8/NumberToLetter/issues).

## License

[MIT](LICENSE)
