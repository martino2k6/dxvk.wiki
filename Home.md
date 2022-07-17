_**DXVK with macOS Wine changes**_

# Intro
This repository contains DXVK with changes and CrossOver patches that make it play a bit nicer with some games under macOS.

Have a look [here](https://github.com/doitsujin/dxvk/wiki) for technical details on DXVK.

# Installation
1. Download a package, either from the [Releases](https://github.com/martino2k6/dxvk/releases) or [Actions](https://github.com/martino2k6/dxvk/actions) (actions are more likely to be bleeding edge and thus unstable)
2. Enable the _DXVK Backend for D3D11_ option in the CrossOver Bottle Settings to set up the necessary Wine library overrides
3. Copy all DLL files from the `x64` folder of the downloaded package to the Bottle's `/drive_c/windows/system32` directory, overwriting any existing files

N.B. The _DXVK Backend for D3D11_ setting will be disabled after the files are copied over and CrossOver is restarted, as CrossOver checks the files to figure out whether the DXVK libraries are installed or the default WineD3D is being used. If you select the option then CrossOver's DXVK libraries will be installed, so it's like an easy revert.

## MoltenVK
The patched builds linked below should work better with the DXVK builds published in this project, but mileage may vary depending on the game. Always make a backup of the original libraries, just in case.

1. Download patched MoltenVK from https://www.applegamingwiki.com/wiki/CrossOver#Upgrading_DXVK_and_MoltenVK 
2. Copy `Package/Release/MoltenVK/dylib/macOS/libMoltenVK.dylib` from the downloaded package to `/Applications/Crossover.app/Contents/SharedSupport/CrossOver/lib64`, overwriting the existing file
3. Restart CrossOver, if running

## Notes
Do not report issues to CodeWeavers when using any of the above files. You are using these at your own risk. Only report issues to CodeWeavers when using the umodified files packaged with CrossOver.

# Credits
* Original source: https://github.com/doitsujin/dxvk
* macOS-specific changes: https://github.com/marzent/dxvk
* Async patch: https://github.com/Sporif/dxvk-async
* CrossOver DXVK patches: https://media.codeweavers.com/pub/crossover/source/