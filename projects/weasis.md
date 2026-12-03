---
name: Weasis
slug: weasis
category: Medical
license: EPL-2.0 OR Apache-2.0
open_source: true
type: App
audience: end-user
url: https://weasis.org/
repo: https://github.com/nroduit/Weasis
source_url: https://github.com/nroduit/Weasis/blob/master/LICENSE
checked: 2026-12-03
setup_steps: 3
setup_clarity: 4
setup_tested: 2026-12-03
note: Desktop DICOM viewer for medical images such as CT, MR and X-ray, on your own computer.
summary: Weasis is a desktop viewer for DICOM medical images. It opens studies from a local folder, USB drive or DICOM CD, and can also connect to a PACS or DICOMweb archive. It offers 2D viewing, multiplanar reconstruction, a 3D viewer, measurements and annotations. Installers for Windows, macOS and Linux bundle their own Java runtime.
icon: assets/icons/weasis.svg
icon_credit: Weasis icon from the EPL-2.0 OR Apache-2.0 repository; used to identify the project
icon_source: https://github.com/nroduit/Weasis/blob/master/weasis-distributions/resources/svg/logo/Weasis.svg
fireworks_image: assets/fireworks/cf-weasis-b1.webp
fireworks_date: 2026-12
sources:
  - https://weasis.org/
  - https://github.com/nroduit/Weasis/blob/master/LICENSE
  - https://github.com/nroduit/Weasis/blob/master/LICENSE.EPL-2.0
  - https://github.com/nroduit/Weasis/blob/master/LICENSE.Apache-2.0
  - https://github.com/nroduit/Weasis/blob/master/README.md
  - https://weasis.org/en/getting-started/linux/
  - https://weasis.org/en/getting-started/download-dicom-viewer/
---
## Why it fits

Weasis is dual-licensed: you may use it under the Eclipse Public License 2.0 or the Apache License 2.0. It runs on your own computer and reads image files from your own disk, so medical images do not have to go to a web service.

## Getting started

Prerequisites (from the official docs):

- A Windows, macOS or Linux computer; the Linux packages have a minimum glibc version, see the Linux page
- DICOM files, for example from a CD, a USB drive or an export from your clinic
- No separate Java installation: the package includes its own runtime

Steps (Linux DEB package, as checked):

1. Download the DEB package for your CPU from the download page (we used the release asset `weasis_4.8.1-1_amd64.deb`).
2. Install it, for example with `apt-get install ./weasis_4.8.1-1_amd64.deb`.
3. Start Weasis and open a DICOM file or folder; on the first launch it shows a notice that it is not a certified medical device, which you have to accept to continue.

Watch out: in our container test `apt-get` ended with `E: Sub-process /usr/bin/dpkg returned an error code (1)` and `dpkg -l` showed the package state `iF` (configuration failed). The exact configure error was not recorded; the most likely cause is a post-install desktop step in a minimal container, but that is unverified. Weasis started and displayed an image anyway. Treat this as an installation warning from the container test, not as a failed installation, and check the result on a normal desktop. Flatpak, Snap and RPM packages exist and were not tried.

Official install docs: <https://weasis.org/en/getting-started/linux/>

Download page: <https://weasis.org/en/getting-started/download-dicom-viewer/>

## Notes

Tested with Weasis 4.8.1 (amd64 DEB) on 2026-12-03 in a disposable Ubuntu 24.04 container with a virtual display: the main window opened and one synthetic 256×256 DICOM image loaded. Real studies, the 3D viewer (needs OpenGL), PACS or DICOMweb connections and the `weasis://` protocol were not tested. In that headless container the first start also failed with "Desktop API is not supported on the current platform" until the GTK libraries were installed; that is a container artifact, not an issue seen on a normal desktop, although the DEB does not declare GTK as a dependency.

Weasis shows a notice at first launch that it is not a certified medical device; do not rely on it for clinical decisions unless your own regulatory situation allows it. License: the repository LICENSE file states "EPL-2.0 OR Apache-2.0" and the source files carry the same SPDX line. No trademark terms for the Weasis name or icon were found.
