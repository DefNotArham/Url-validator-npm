# 🔗 Arham URL Validator

A lightweight TypeScript utility to validate URLs.

Checks whether a given string is a valid HTTP or HTTPS URL.

---

## 📦 Installation

```bash
npm install arham-url-validator
```

---

## 🚀 Usage

### JavaScript / TypeScript

```ts
import { isValidUrl } from "arham-url-validator";

console.log(isValidUrl("https://google.com"));
// true

console.log(isValidUrl("hello"));
// false
```

---

## ✨ Features

- ✅ TypeScript support
- ✅ Lightweight
- ✅ No dependencies
- ✅ Supports HTTP and HTTPS URLs
- ✅ Simple API

---

## 📖 API

### `isValidUrl(url)`

Checks if a URL is valid.

### Parameters

| Parameter | Type   | Description                  |
| --------- | ------ | ---------------------------- |
| url       | string | The URL you want to validate |

### Returns

`boolean`

- `true` → Valid URL
- `false` → Invalid URL

Example:

```ts
isValidUrl("https://github.com");
// true

isValidUrl("not-a-url");
// false
```

---

## 🛠️ Built With

- TypeScript
- Node.js

---

## 📄 License

MIT License
