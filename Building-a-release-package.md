Building a release package to-do list:
1. Run `ReleasePackagingTool -s -n NEW_VERSION`
1. Build RedisServer.sln in Release mode for x64 from Visual Studio, or via `msvs\Build.bat` - for testing first.
1. Run `src\create_windows_links.bat Release` - to create symlinks to release binaries in `src` (used during tests in next step)
1. Run tests from Cygwin with `tclsh tests/test_helper.tcl --clients 8`
1. Update `RELEASENOTES.txt` with information about new version
1. When all are OK - commit changes, create tag and push changes to Git repo.
1. From Cygwin run `src/mkreleasehdr.sh` to update `src/release.h` with proper revision hash.
1. Build final release via `msvs\Build.bat`, prepare ZIP package via `ReleasePackagingTool`, and upload ZIP+MSI to Github.