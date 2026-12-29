# ChenER Studio Desktop

Draw Chen notation entity–relationship diagrams in a Windows desktop workspace. Arrange entities, attributes and relationships across multiple pages, route connectors, and export diagrams as PNG or PDF.

## Windows downloads

Choose **Setup** for an installed copy or **Portable** to run without installing from [GitHub Releases](https://github.com/Luka-Beradze/ChenER-Studio-Desktop/releases). Both builds target Windows x64 and are unsigned.

The editor saves your workbook locally. Browser and desktop storage are separate. Use the square bracket keys to move selected shapes back or forward one layer.

## Development

With Node.js 24 and npm installed, run the following in the project directory.

```sh
npm ci
npm test
npm run build
npm start
```

Use `npm run dev` for browser development or `npm run dist:win -- --publish never` on Windows to build both executables in `build-desktop/`.

Based on [ChenER Studio](https://github.com/Luka-Beradze/ChenER-Studio). Released under the [MIT license](LICENSE).
