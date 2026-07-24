# mumble-auto-follow

This repository contains a patch and a GitHub Actions workflow that applies an "auto-follow" change to the Mumble client (mumble-voip/mumble) and builds a Windows (MSVC) release with the patch applied.

What it does
- When the local user is moved between channels (including TransportShard channels), the Mumble client will automatically select and scroll to the channel in the channel tree UI without stealing window focus.
- Adds a checkbox in Interface settings: "Auto-follow channel changes" (default: enabled).
- Provides a workflow to build Mumble 1.5.915 on Windows (MSVC) in GitHub Actions and upload the built artifact.

How it works
- The workflow clones mumble-voip/mumble@v1.5.915, applies patches/auto-follow.patch, runs the CMake build for MSVC and Qt, then uploads the resulting executable as an artifact.

See patches/auto-follow.patch for the concrete code changes and .github/workflows/build-windows.yml for the CI build.
