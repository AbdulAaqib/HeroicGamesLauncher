# Diagnosing embedded browser failures with Wine on macOS

A blank embedded browser or an early browser process crash can have several causes. On Apple Silicon, a standalone AppContainer probe can check two Windows API entry points. A Chromium Embedded Framework (CEF) sample can then exercise off-screen rendering with a local page.

## Check AppContainer support

Save the following as `appcontainer-probe.c` in a scratch directory. This probe looks up one export and calls the other with deliberately invalid arguments.

```c
#include <stdio.h>
#include <windows.h>

typedef HRESULT (WINAPI *create_profile_fn)(PCWSTR, PCWSTR, PCWSTR,
    PSID_AND_ATTRIBUTES, DWORD, PSID *);

int main(void)
{
    HMODULE userenv = LoadLibraryW(L"userenv.dll");
    if (!userenv) return 1;

    printf("DeriveAppContainerSidFromAppContainerName: %s\n",
        GetProcAddress(userenv, "DeriveAppContainerSidFromAppContainerName")
            ? "exported" : "missing");

    create_profile_fn create = (create_profile_fn)(void *)
        GetProcAddress(userenv, "CreateAppContainerProfile");
    if (!create) {
        puts("CreateAppContainerProfile: missing");
        return 1;
    }

    PSID sid = NULL;
    HRESULT result = create(NULL, NULL, NULL, NULL, 0, &sid);
    printf("CreateAppContainerProfile(NULL): 0x%08lX\n", (unsigned long)(DWORD)result);
    if (sid) FreeSid(sid);
    return 0;
}
```

Build it with an x86-64 MinGW-w64 compiler. Set `wine_bin` to the Wine executable selected in Heroic. Use the `wineserver` from the same build and a fresh prefix for each runner you compare. See [Heroic's Wine and Proton guide](https://github.com/Heroic-Games-Launcher/HeroicGamesLauncher/wiki/How-To:-Wine-and-Proton).

```sh
x86_64-w64-mingw32-gcc -O2 appcontainer-probe.c -o appcontainer-probe.exe

wine_bin='/absolute/path/to/wine'
wine_server='/absolute/path/to/wineserver'
probe_prefix=$(mktemp -d "${TMPDIR:-/tmp}/heroic-browser-probe.XXXXXX")
"$wine_bin" --version
WINEPREFIX="$probe_prefix" WINESERVER="$wine_server" \
  WINEDLLOVERRIDES=winemenubuilder.exe=d \
  "$wine_bin" "$PWD/appcontainer-probe.exe"
```

| Result                        | Interpretation                                                                                              |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------- |
| An export is missing          | The runner does not expose that API by name.                                                                |
| `0x80004001` (`E_NOTIMPL`)    | The call is unimplemented in that runner.                                                                   |
| `0x80070057` (`E_INVALIDARG`) | The call rejected the deliberately invalid input. This result alone cannot establish browser compatibility. |

For example, Wine Staging 11.23 on Apple Silicon returned `E_NOTIMPL` and did not export `DeriveAppContainerSidFromAppContainerName`. The [Wine implementation](https://github.com/wine-mirror/wine/blob/master/dlls/userenv/userenv_main.c) shows the `CreateAppContainerProfile` stub.

## Compare off-screen rendering

Use a built Windows x86-64 `cefclient.exe` and keep the CEF runtime files with it. See the [CEF off-screen rendering example](https://github.com/chromiumembedded/cef/blob/master/docs/general_usage.md#off-screen-rendering).

Put a small HTML page with visible text at `drive_c/heroic-browser-probe.html` inside the test prefix. Run `cefclient.exe` directly through the selected Wine runner and then as a sideloaded Windows application in Heroic. Use the same runner, prefix, environment, and arguments for both launches.

```text
--off-screen-rendering-enabled --url=file:///C:/heroic-browser-probe.html
```

Record whether the page renders or the browser process exits in each launch. A failure in both launches provides a starting point for Wine or CEF troubleshooting. A failure specific to the Heroic launch gives maintainers a way to compare the two launch environments. Useful report details include the Heroic and macOS versions, the Wine build, the graphics backend, and the standalone probe output.
