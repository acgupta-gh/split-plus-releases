# Split+ releases

Split+ by AC GUPTA splits textbooks, question banks and sample-paper books
(scanned or digital) into one clean PDF per chapter, paper or marking scheme.

**This repository holds installers and the update feed only.** The source
code of each version is in
[split-plus-source](https://github.com/acgupta-gh/split-plus-source), under
the GNU Affero General Public License 3.0 (Split+ uses PyMuPDF, which is AGPL).
Split+ comes with NO WARRANTY.

- **Download:** open [Releases](../../releases) and download the newest
  `SplitPlus_Setup_<version>.exe`, then run it.
- **"Windows protected your PC":** the installer is not code-signed yet, so
  the first run shows this. Click **More info**, then **Run anyway**. The
  publisher shown in Installed apps is AC GUPTA.
- **Updates:** Split+ checks `latest.json` in this repository and offers new
  versions itself. Each update is checked against its size and SHA-256
  fingerprint before it installs.

Files here are written by the Split+ release tool. Please do not edit them by
hand: a wrong `latest.json` would offer the wrong installer to everyone.
