This is a mod intended to add a truckload of gun parts to your game, everything from AR handguards to magazines. 500 items and counting!

Please report all bugs in the issues tab.

## SPT 5.0.x

Install WTT CommonLib 4.0.0 for SPT 5.0, including its client and server components. This branch targets EFT 48982. Use a separate test profile when checking the converted bundles. The optional Project Refresh shader plugin targets the old Mono client and is excluded from the 5.0 solution builds.

### Build from source

Use .NET SDK 11 for WTT and the .NET 10 targeting packs for SPT. Run the following from the repository root to build the pinned WTT server dependency once. The local NuGet package is for compilation. The runtime still needs WTT installed.

```powershell
git clone https://github.com/WelcomeToThursday/WTT-CommonLib.git EpicsAIO/bin/wtt
git -C EpicsAIO/bin/wtt checkout --detach 6ca265b36ebde81273f36c7c72e766d13d50e895
dotnet pack EpicsAIO/bin/wtt/WTT-ServerCommonLib -c Release -o EpicsAIO/bin/packages
dotnet build EpicsAIO.sln -c Release
```

Debug builds deploy to `SPT_Runtime/user/mods/EpicsAIO` when the repository is in `<SPT>/Development`. Use `-p:DeployToSpt=false` to skip deployment. To deploy a release build elsewhere, run `dotnet build EpicsAIO.sln -c Release -p:DeployToSpt=true "-p:SptRoot=E:\SPT 5.0.x"` with the path to your game. Deployment preserves unrelated files. Install only one copy of EPIC AIO.

### Install a packaged release

1. Download the latest release from the releases tab.
2. Open the downloaded 7z file with your choice of archive manager (DO NOT USE THE BUILT IN WINDOWS ONE)
3. Put the contents of the zip file into your base SPT folder
4. Enjoy!


LICENSE APPLICATION:
- The license contained within license-assets.md is intended to cover the assets within the /bundles folder.
- The license contained within license-code.md is intended to cover the .dll file in the mod root and the config files within the /db folder.
