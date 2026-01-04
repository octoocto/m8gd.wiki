# How to make a release

1. Let GitHub Actions compile the `libm8gd` GDExtension, and download the artifact `libm8gd.zip`.
2. Extract and copy the binaries from `libm8gd.zip` into the project.
3. Export the project for all platforms via the editor or the `build.py` script.
4. Draft a new GitHub release, create a new tag and version name.
5. Files to upload to the GitHub release:
   - `libm8gd.zip`
   - `m8gd_windows.zip`
   - `m8gd_linux.zip`
   - `m8gd_macos.zip`
6. Done