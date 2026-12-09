# 👋🧩 Furiously Patched

Personal patches for Android apps I use, built for [Morphe](https://morphe.software).

## ❓ About

Furiously Patched is my personal Morphe patch bundle. It contains patches I write and maintain
for apps I use day to day. It is not affiliated with, endorsed by, or maintained by the Morphe project.

### How to use these patches

Click the button below, or manually add this repository URL to Morphe Manager:

https://github.com/FuriouslyRed/Furiously-Patched

<a href="https://morphe.software/add-source?github=FuriouslyRed/Furiously-Patched">
  <img src=".github/assets/add-to-morphe.svg" alt="Add to Morphe" height="48">
</a>

## 🩹 Patches list

<!-- PATCHES_START -->

<!-- The patch list is generated when release.yml creates a release. -->

<!-- PATCHES_END -->

## 🧑‍💻 Development

- Work on the `dev` branch; merge `dev` into `main` with a merge commit for a stable release.
- Build the bundle with `./gradlew buildAndroid`; the output is `patches/build/libs/patches-*.mpp`.
- Test the bundle in Morphe Desktop, or add it to Manager as a local source.
- Use semantic commits: `feat:`, `fix:`, `bump:`, `chore:`.
- Releases are created by `.github/workflows/release.yml`. Do not hand-edit
  `patches-list.json`, `patches-bundle.json`, `PATCHES.md`, `CHANGELOG.md`, or the generated
  section of this README.

See the [Morphe patcher documentation](https://github.com/MorpheApp/morphe-patcher/blob/main/docs/README.md)
for the patch API.

## 📜 License

Furiously Patched is licensed under the [GNU General Public License v3.0](LICENSE).
