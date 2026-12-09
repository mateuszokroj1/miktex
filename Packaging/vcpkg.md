# vcpkg

The root manifest installs the dependencies required to build the library
package. Configure with the vcpkg toolchain to enable manifest-mode dependency
installation:

```powershell
cmake -S . -B build-vcpkg `
  -DCMAKE_TOOLCHAIN_FILE="$env:VCPKG_ROOT\scripts\buildsystems\vcpkg.cmake" `
  -DVCPKG_TARGET_TRIPLET=x64-windows `
  -DMIKTEX_VCPKG_PACKAGE_ONLY=ON
cmake --build build-vcpkg --config Release --target install
```

The overlay port in `ports/miktex` packages the shared MiKTeX libraries and
development headers only. It excludes applications and tests. To install it
from another project, pass this repository's `ports` directory as an overlay:

```powershell
vcpkg install miktex --classic --overlay-ports="C:\path\to\miktex\ports" --triplet x64-windows
```

The port's default dependency set covers only those libraries. Dependencies
used by MiKTeX applications and TeX engines are available through the optional
`application-dependencies` feature:

```powershell
vcpkg install "miktex[application-dependencies]" --classic --overlay-ports="C:\path\to\miktex\ports" --triplet x64-windows
```

The GitHub Actions workflow builds and validates the package for Windows,
Linux, and macOS. It uploads platform archives for each run and attaches them
to GitHub Releases when a `v*` tag is pushed.
