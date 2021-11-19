# Windows AppVeyor CI Builds
On Windows, you can download builds for any commit made within the past 6 Months.

## Download Latest Master Build
Instructions for installing the latest available `master` build.  

1. Go to the [latest commit](https://github.com/equalsraf/neovim-qt/commit/master).
2. Click on the link left of the commit title. Either :heavy_check_mark: or :x:.
3. Click on the "Details" link for AppVeyor. The AppVeyor icon is Blue/Teal.  
<img alt="Screenshot" src="https://user-images.githubusercontent.com/11207308/114269191-6e250080-99d3-11eb-8617-798a465dc68e.png" width="500"/><br/>

4. From the AppVeyor page, select either toolchain (MSVC or GCC should both work).  
<img alt="Screenshot" src="https://user-images.githubusercontent.com/11207308/114269102-df17e880-99d2-11eb-9e1a-e4b8cc5cd717.png" width="500"/><br/>
5. Scroll down on the next page, and click on the `Artifacts` tab.
6. Click on the generated zip file, `neovim-qt.zip` and the file will start downloading.  
<img alt="Screenshot" src="https://user-images.githubusercontent.com/11207308/114269101-df17e880-99d2-11eb-8eda-ede6afe137e7.png" width="500"/><br/>

**NOTES:**  
Builds marked :x: are not necessarily bad.  
Builds with a :heavy_check_mark: next to AppVeyor should work. 
 
Generally, the latest `master` commit is in a good state. If you experience problems, please open an Issue.

## Selecting an Arbitrary Commit
You can also download commits other than the latest one.

1. Go to the [neovim-qt homepage](https://github.com/equalsraf/neovim-qt)
2. Click the `N commits` button.  
<img alt="Screenshot" src="https://user-images.githubusercontent.com/11207308/114269490-623a3e00-99d5-11eb-9f8f-e086a3416669.png" width="500"/><br/>
3. Click the :heavy_check_mark: or :x: for any commit.
4. Follow steps 3 - 6 above.

## Extracting and Installing
Instructions for installation of the `neovim-qt.zip` folder.

If your `%PATH%` includes a copy of `nvim.exe` you can simply extract the folder to any location and run `nvim-qt.exe`.

Here is installation an example:
1. Download the latest version of Neovim: [Nighly Release](https://github.com/neovim/neovim/releases/tag/nightly) or [Stable Release](https://github.com/neovim/neovim/releases/tag/stable).
2. Extract `nvim-win64.zip`.
3. Extract `neovim-qt.zip`.
4. From `neovim-qt`, copy the contents of `bin` and `share` to `nvim-win64`. Conflicts will occur, overwrite.
5. Run `nvim-qt.exe` from the `nvim-win64` folder.
6. Optional: Add the `nvim-win64\bin` folder to your `%PATH%` variable.