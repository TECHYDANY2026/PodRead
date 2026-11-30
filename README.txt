Get PODREAD-Setup.exe (Windows) and PODREAD-Setup.app (Mac) - no terminal, no Python on your PC
==============================================================================================
Windows and Mac programs can only be built on Windows and Mac machines, so GitHub builds them for you for free.

1. Make a free account at github.com and create a new repository (any name).
2. Open the repository > "Add file" > "Upload files". Drag in EVERYTHING from this folder
   (PODREAD-Setup.pyw, icon.ico, icon.icns and the .github folder). Press "Commit changes".
   If the .github folder did not upload: "Add file" > "Create new file", type the name
   .github/workflows/build.yml  and paste the text from build.yml.txt.
3. Open the "Actions" tab. Wait a few minutes until "Build PODREAD installers" shows a green tick
   (or press "Run workflow").
4. Open that run and download the files at the bottom under "Artifacts":
   PODREAD-Windows-exe  -> unzip -> PODREAD-Setup.exe
   PODREAD-Mac-app      -> unzip -> PODREAD-Setup-Mac.zip -> unzip -> PODREAD-Setup.app

First run warnings (the files are not code-signed):
  Windows: "Windows protected your PC" > More info > Run anyway.
  Mac: right-click PODREAD-Setup.app > Open > Open.
