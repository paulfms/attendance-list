# Attendance List

**English** · [Português](./README.pt-BR.md)

## About

Enter a name to record an arrival. Each card pairs the name with the time it was added. The list lasts for the current page session.

## Screenshots across devices

![Attendance List · Desktop](./docs/screenshots/desktop.jpg)

| Tablet | Mobile |
| --- | --- |
| ![Attendance List · Tablet](./docs/screenshots/tablet.jpg) | ![Attendance List · Mobile](./docs/screenshots/mobile.jpg) |

## Technologies and structure

| Location | Responsibility |
| --- | --- |
| [`src/pages/Home/index.jsx`](./src/pages/Home/index.jsx) | React state holds the attendance list. A separate request loads the header profile from GitHub. |
| [`src/Components/Card`](./src/Components/Card) | Renders the name and timestamp for one entry. |

[Original project notes and acknowledgments](https://github.com/paulfms/Applistadepresenca/blob/ad58394451971961c1e6ccbd8dbee3f89a35ce73/README.md)

## How to test locally

Use Node.js 22 and npm. Open the local address printed by Vite.

```sh
npm ci
npm run dev
```

Add two different names and compare the timestamps. Reload to start a new list.
