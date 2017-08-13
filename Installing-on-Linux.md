## Manual installation
- Deploy binaries (_cscs.exe, CSSRoslynProvider.dll_) into `/usr/lib/cs-script/bin` (or `/usr/local/lib/cs-script/bin`)

- Add execute permission 
    ```
    sudo chmod +x /usr/lib/cs-script/bin/cscs.exe
    ``` 

- Create symlink to the script engine file 
    ```
    sudo ln -s /usr/lib/cs-script/bin/cscs.exe /usr/bin/cscs
    ```

- Enable Roslyn: 
    ```
    sudo cscs -config:set:roslyn
    ```
