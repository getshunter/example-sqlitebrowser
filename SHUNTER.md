# DB Browser for SQLite CI converted to Shunter

This repository is a showcase fork of [`sqlitebrowser/sqlitebrowser`](https://github.com/sqlitebrowser/sqlitebrowser) demonstrating how a complex cross-platform C++/Qt desktop application—with **SQLite + SQLCipher backends, OpenSSL, ICU, custom extensions, CTest unit tests, Linux AppImage packaging, and Windows WiX MSI + portable ZIP packaging**—runs through a single structured Flowbook with [Shunter](https://getshunter.github.io/) and [`getshunter/shunter-action@v1`](https://github.com/getshunter/shunter-action).

## Before vs. After

- **Before:** Over 700 lines of split YAML across [`cppcmake.yml`](.github/workflows-upstream/cppcmake.yml), [`cppcmake-ubuntu.yml`](.github/workflows-upstream/cppcmake-ubuntu.yml), and [`cppcmake-windows.yml`](.github/workflows-upstream/cppcmake-windows.yml) (moved to `.github/workflows-upstream/` so only Shunter CI runs in this fork).
- **After:**
  - One structured Flowbook: [`sqlitebrowser.flowbook`](sqlitebrowser.flowbook) organized into composable sub-Flows (`linux-prepare`, `linux-build`, `linux-test`, `linux-package`, `windows-prepare`, `windows-sqlite`, `windows-sqlcipher`, `windows-package`) with JUnit XML test reporting and Linux AppImage / Windows MSI + ZIP artifact collection.
  - One thin GitHub Actions wrapper: [`.github/workflows/shunter-ci.yml`](.github/workflows/shunter-ci.yml) handling OS-level toolchain installation (Qt, MSVC, OpenSSL, ICU) and invoking `sqlitebrowser.flowbook`.

## Debug this CI build locally in Shunter

1. Install [Shunter](https://getshunter.github.io/download/) (Windows x64 or Linux x64).
2. Clone this repository and open `sqlitebrowser.flowbook` in Shunter.
3. On **Windows**, run the **Local Development** Flows in order:
   - **`Check local dev environment`** (`check-dev-env`) — checks Visual Studio, Python, Git, and repo-local dependencies.
   - **`Install local Windows dependencies`** (`install-windows-deps`) — downloads ICU, OpenSSL 3.x, and Qt 5.15.2 into `.shunter/deps/` without modifying system directories or requiring administrator privileges.
   - **`Local Windows build and test`** (`local-windows`) — auto-detects Visual Studio via `vswhere.exe`, builds `sqlite3.dll`, `formats.dll`, and `sqlcipher.dll`, compiles both SQLite and SQLCipher variants of DB Browser for SQLite, and runs both CTest suites through the standard `windows-ci` pipeline.
4. On **Linux**, install the Qt 5 / ICU / OpenSSL dev packages (listed by `check-dev-env`), choose `main` (or `linux-build` / `linux-test`), press **`F10`** to step through tasks with live variable previews, and inspect the HTML build report and **Test Results** tab.
