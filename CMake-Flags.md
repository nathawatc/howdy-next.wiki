Pass `HOWDY_*` flags at configure time with `-D<FLAG>=<VALUE>`, for example:

```bash
cmake --preset release -DCMAKE_INSTALL_PREFIX=/usr -DHOWDY_PAM_DIR=/usr/lib/security
```

## Build and Test Flags

| Flag | Type | Default | Description |
| --- | --- | --- | --- |
| `HOWDY_GIT_COMMIT` | `STRING` | `""` (auto from `git rev-parse --short=10 HEAD`) | Override the commit hash in version output. Must be at least 10 hex characters (lowercased and truncated to 10). |
| `HOWDY_WARNINGS_AS_ERRORS` | `BOOL` | `OFF` | Treat GCC/Clang compiler warnings as errors (`-Werror`). |
| `HOWDY_USE_CCACHE` | `BOOL` | `ON` | Use `ccache` as `CMAKE_CXX_COMPILER_LAUNCHER` when available and no launcher is already set. |
| `HOWDY_ENABLE_PRIVILEGED_TESTS` | `BOOL` | `OFF` | Enable installed PAM/setuid end-to-end tests. Requires `BUILD_TESTING=ON` and `CMAKE_INSTALL_PREFIX` matching `/opt/howdy-installed-pam-e2e-*`. |
| `HOWDY_ENABLE_FUZZING` | `STRING` | `AUTO` (`AUTO`, `ON`, `OFF`) | Build libFuzzer targets when `BUILD_TESTING=ON`. `AUTO` enables them if `-fsanitize=fuzzer` links (Clang); `ON` fails if unsupported; `OFF` disables them. |

## Install and Path Flags

| Flag | Type | Default | Description |
| --- | --- | --- | --- |
| `HOWDY_PAM_DIR` | `PATH` | `${CMAKE_INSTALL_FULL_LIBDIR}/security` | Destination directory for `pam_howdy.so`. |
| `HOWDY_CONFIG_DIR` | `PATH` | `${CMAKE_INSTALL_FULL_SYSCONFDIR}/howdy` | Configuration directory (`config.ini` is installed and read at `${HOWDY_CONFIG_DIR}/config.ini`). |
| `HOWDY_MODELS_DIR` | `PATH` | `${CMAKE_INSTALL_FULL_DATADIR}/howdy/models` | Directory for OpenCV ONNX face-detection and recognition models. |
| `HOWDY_USER_MODELS_DIR` | `PATH` | `${HOWDY_CONFIG_DIR}/models` | Directory for enrolled per-user face models. |
| `HOWDY_LOG_PATH` | `PATH` | `/var/log/howdy` | Log directory compiled into runtime binaries. |
| `HOWDY_INSTALL_AUTH_HELPER_SETUID` | `BOOL` | `ON` | Install `howdy-auth-helper` with setuid permissions (`04755`). Set to `OFF` when packaging supplies an external setuid wrapper (such as NixOS). |
| `HOWDY_AUTH_HELPER_PATH` | `FILEPATH` | `${CMAKE_INSTALL_FULL_LIBEXECDIR}/howdy/howdy-auth-helper` | Path executed by `pam_howdy.so` for the privileged auth helper (override for external wrappers such as `/run/wrappers/bin/howdy-auth-helper`). |
| `HOWDY_LICENSES_INSTALL_DIR` | `STRING` | `${CMAKE_INSTALL_DOCDIR}` | Destination directory for license and third-party notice files. |

> [!NOTE]
>
> - **Empty cache defaults:** `HOWDY_PAM_DIR`, `HOWDY_CONFIG_DIR`, `HOWDY_MODELS_DIR`,
>   `HOWDY_USER_MODELS_DIR`, and `HOWDY_AUTH_HELPER_PATH` default to `""` in the CMake cache and
>   resolve to the defaults shown above during configure.
> - **Relative paths:** Relative values for `HOWDY_PAM_DIR`, `HOWDY_CONFIG_DIR`, `HOWDY_MODELS_DIR`,
>   `HOWDY_USER_MODELS_DIR`, `HOWDY_LOG_PATH`, and `HOWDY_AUTH_HELPER_PATH` resolve against
>   `CMAKE_INSTALL_PREFIX`. Install destinations reject quotes, semicolons, backslashes, newlines, and
>   CMake expression syntax (`${`, `$ENV{`, `$CACHE{`, `$<`).
> - **Privileged test prefix isolation:** When both `BUILD_TESTING=ON` and
>   `HOWDY_ENABLE_PRIVILEGED_TESTS=ON`, unset path flags default under `${CMAKE_INSTALL_PREFIX}`
>   (`lib/security`, `etc/howdy`, `share/howdy/models`, `etc/howdy/models`) and an unmodified
>   `HOWDY_LOG_PATH` becomes `${CMAKE_INSTALL_PREFIX}/var/log/howdy`. All install and runtime paths
>   must remain inside `CMAKE_INSTALL_PREFIX`.

## See Also

- [[Home]]
- [[Configuration]]
- [[NixOS]]
