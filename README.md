# qrcode-parser

[![NPM version](https://img.shields.io/npm/v/qrcode-parser.svg?style=flat)](https://npmjs.com/package/qrcode-parser) ![npm bundle size](https://img.shields.io/bundlephobia/minzip/qrcode-parser) [![NPM downloads](https://img.shields.io/npm/dm/qrcode-parser.svg?style=flat)](https://npmjs.com/package/qrcode-parser) ![Test](https://github.com/sinchang//qrcode-parser/actions/workflows/playwright.yml/badge.svg)

A pure javascript QR code decoding library, accept File object, image url, image base64.

## Example

👉 [DEMO](https://qrcode-parser.netlify.app)

## Install

```bash
yarn add qrcode-parser
```

## Usage

Run this package in a browser. Pass an image `File`, an image URL the browser can fetch, or a raw base64 image string. The promise resolves to the QR code's decoded text.

```html
<input id="qr-image" type="file" accept="image/*">
```

```js
import qrcodeParser from "qrcode-parser";

const picker = document.querySelector("#qr-image");

picker.addEventListener("change", async () => {
  const file = picker.files[0];
  if (!file) return;

  try {
    const text = await qrcodeParser(file);
    console.log(text);
  } catch (error) {
    console.error("Could not decode the QR code:", error);
  }
});
```

## Contributing

1.  Fork it!
2.  Create your feature branch: `git checkout -b my-new-feature`
3.  Commit your changes: `git commit -am 'Add some feature'`
4.  Push to the branch: `git push origin my-new-feature`
5.  Submit a pull request :D

## Author

**qrcode-parser** © [sinchang](https://github.com/sinchang), Released under the [MIT](./LICENSE) License.<br>
Authored and maintained by sinchang with help from contributors ([list](https://github.com/sinchang/qrcode-parser/contributors)).

> [sinchang.me](https://sinchang.me) · GitHub [@sinchang](https://github.com/sinchang) · Twitter [@sinchangwen](https://twitter.com/sinchangwen)
