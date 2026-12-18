# Third party notices: the C engine

The code written for webcompiler.online is licensed under the GNU Affero General
Public License, version 3 or later (AGPL-3.0-or-later); see `../LICENSE`. Nothing
below is relicensed by it, and every component is redistributed unmodified.

| Component | Licence | Where | Notice |
|---|---|---|---|
| browsercc 0.1.1 wrapper | MIT | `runtime/browsercc-0.1.1/` | `licenses/browsercc-MIT.txt` |
| Clang and LLD 20.1.2 | Apache-2.0 WITH LLVM exceptions | `runtime/browsercc-0.1.1/clang.wasm`, `lld.wasm` | `licenses/LLVM-20.1.2-LICENSE.txt` |
| @bjorn3/browser_wasi_shim 0.4.2 | MIT OR Apache-2.0 | `runtime/browser-wasi-shim-0.4.2/` | `licenses/browser-wasi-shim-MIT.txt`, `licenses/browser-wasi-shim-Apache-2.0.txt` |
| WASI sysroot from wasi-sdk 25 | wasi-libc: Apache-2.0 WITH LLVM exceptions / Apache-2.0 / MIT; musl: MIT; cloudlibc: BSD-2-Clause; dlmalloc: CC0; musl-fts: BSD-3-Clause | `runtime/browsercc-0.1.1/sysroot.tar` | `licenses/` (the wasi-libc texts) |
| Emscripten-generated JavaScript in the toolchain | MIT / University of Illinois-NCSA | `runtime/browsercc-0.1.1/clang.js`, `lld.js` | `licenses/emscripten-LICENSE-reference.txt` |

The sysroot archive holds headers and libraries and no notice files of its own, so
the texts its components require are in `licenses/`. Every licence above allows the
binaries to be redistributed as part of this site as long as the notices travel with
them, which is what this folder does.
