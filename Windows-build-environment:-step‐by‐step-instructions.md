# Preamble

This page is intended for those looking for step-by-step instructions to set up a Windows build environment, which will be done with [WSL](https://learn.microsoft.com/en-us/windows/wsl/install). If you are already proficient with Git and Unix shell in general, [you will probably want to follow the Quickstart instead](https://github.com/beyond-all-reason/spring/wiki/SpringRTS-Build-Environment-(Docker)#quickstart).

# Quick primer

Recoil must be compiled to an executable (e.g. `spring.exe`) for it to actually run on a target platform (e.g. Windows). The compilation process itself is actually easier from Linux, for both Linux and Windows targets. In the past this situation would have been handled with virtual machines or a dual boot, but fortunately, nowadays Windows developers can easily obtain access to a Linux environment with WSL.

WSL (Windows Subsystem for Linux) lets developers run a GNU/Linux environment directly on Windows. Under the hood, WSL is actually a lightweight virtual machine automatically managed by Windows, so there is no need to worry about anything (such as how to transfer files between WSL and Windows).

In this tutorial, we will:

- [Install WSL and prerequisites](#install-wsl-and-prerequisites)
- [Clone Recoil in WSL](#clone-recoil-in-wsl)
- [Build Recoil for Windows from WSL](#build-recoil-for-windows-from-wsl)
- [Automatically using latest build in Windows game](#automatically-using-latest-build-in-windows-game)

# Install WSL and prerequisites

## Install WSL

- Open PowerShell in administrator mode, using either of these methods:
  - Press `⊞ Win` + `X` then `A`
  - Search for `powershell` in the Start menu and right-click > `Run as administrator`
- Run the following command:

```powershell
wsl --install
```

- Restart Windows.
- Search for `ubuntu` in the Start menu and run it. This is the Ubuntu shell.
  - Remember how to find it, or pin it your Start menu / taskbar: you will need it every time you want to interact with Recoil / WSL.
- Ubuntu shell will ask you to create a username and password for your Linux distribution.
  - You will need to remember that password, so the easiest is to use the same username and password as your current Windows account.
  - Nothing will be displayed while entering the password: this is normal.

Congratulations, you now have a Linux system on Windows!

## Install prerequisites

### Docker

- From Ubuntu shell, run the following commands, entering your WSL password when asked:

```sh
# install docker dependencies
sudo apt update
sudo apt install ca-certificates wget curl gnupg

# add Docker GPG key
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# set up Docker APT repository
echo \
  "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# install Docker Engine
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# set up user to run docker commands without sudo
sudo groupadd docker
sudo usermod -aG docker $USER
newgrp docker
```

- Docker Engine should now be installed. You can verify that everything worked by running the following command:

```sh
docker run hello-world
```

- Docker will now do Docker things (starting with pulling the `hello-world:latest` image). If successful, you should see this message somewhere:

```console
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

### Git

- Download and install [Git for Windows](https://gitforwindows.org/).
  - During the installation process, Git will ask your preference for various things. If you're unsure, just click `Next` to pick the default option.
  - The only requirement is **NOT** to change the default option when asked to choose a credential helper: stick to the default option `Git Credential Manager`.
- From Ubuntu shell, run the following commands:

```sh
sudo apt install git
git config --global credential.helper "/mnt/c/Program\ Files/Git/mingw64/bin/git-credential-manager.exe"
```

### VS Code

This step is optional but highly recommended if you either intend to use VS Code for browsing the source code or do not know what to use for browsing the source code.

- Download and install [VS Code](https://code.visualstudio.com/download).
- When prompted to `Select Additional Tasks` during installation, be sure to check the `Add to PATH` option so you can easily open a folder in WSL using the `code` command.
- Install the [Remote Development](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack) extension pack.

# Clone Recoil in WSL

- From Ubuntu shell, run the following commands:

```sh
cd
git clone https://github.com/beyond-all-reason/spring -b BAR105 --recursive
```

- The Recoil repository is now cloned in WSL. You can access it in multiple ways:
  - Directly from VS Code: `Ctrl`+`⇧ Shift`+`P` > `Connect to WSL` > `Open Folder` > `/home/<username>/spring`
  - From Ubuntu shell: `cd ~/spring` (shorthand for `/home/<username>/spring`) and `code .` to open the Recoil repository in a WSL window on VS Code.
  - From Windows File Explorer: navigate to `\\wsl$\Ubuntu\home\<username>\spring`
    - Note that if you try to open `\\wsl$\Ubuntu\home\<username>\spring` in VS Code, a notification recommending you to switch to a WSL window will be displayed, with the option to `Reopen Folder in WSL`.

# Build Recoil for Windows from WSL

## First compilation

- Compile the engine for the first time, from Ubuntu shell:

```sh
cd ~/spring/docker-build
./init_container.sh
./build.sh
```

- This will take a long time.
- After the compilation is done, the build artifacts will be located in `~/spring/build-windows-64-RELWITHDEBINFO/install`. Check that everything is sound by running the `ls ~/spring/build-windows-64-RELWITHDEBINFO/install` command, which should output something like this:

```console
$ ls ~/spring/build-windows-64-RELWITHDEBINFO/install
AI              base           fonts       libIL.dll       libfontconfig-1.dll  libiconv-2.dll   libvorbis-0.dll      maps                  spring-headless.exe
LuaUI           cmdcolors.txt  games       libILU.dll      libfreetype-6.dll    libintl-8.dll    libvorbisenc-2.dll   pr-downloader.exe     spring.exe
OpenAL32.dll    ctrlpanel.txt  glew32.dll  libbz2.dll      libgcc_s_seh-1.dll   libogg-0.dll     libvorbisfile-3.dll  share                 springsettings.cfg
README-SDL.txt  doc            include     libcurl.dll     libglib-2.0-0.dll    libpcre-1.dll    libwinpthread-1.dll  socket.lua            unitsync.dll
SDL2.dll        examples       lib         libexpat-1.dll  libharfbuzz-0.dll    libpng16-16.dll  luaui.lua            spring-dedicated.exe  zlib1.dll
```

- Note the presence of `spring.exe` there. Congratulations, you now have successfully compiled Recoil!

## Recompiling

Recompilations are much faster as the compilation cache is stored locally. After making changes in the repository (or switching to another branch, etc.), you can recompile by re-running `./build.sh` in almost the same way as above, from Ubuntu shell:

```sh
cd ~/spring/docker-build
./build.sh
```

Note that `./init_container.sh` does not need to be run again, `./build.sh` will automatically detect if the container image is outdated and will tell you to run `./init_container.sh` again when needed.

Let's try to make a simple change and recompile:

- From VS Code, open the file `rts/System/SpringApp.cpp` and `Ctrl`+`F` for `InitWindow`, then change the default window name to something else (e.g. `HelloSpring`).
- Now recompile using the instructions above, and notice how much faster it is.

# Automatically using latest build in Windows game

The build artifacts located in WSL at `~/spring/build-windows-64-RELWITHDEBINFO/install` can automatically be made available in your local Windows game environment by creating a symbolic link that points to them under `<game directory>\data\engine\local-build`, exploiting the fact WSL exposes them to Windows via `\\wsl$\Ubuntu\home\<username>\spring\build-windows-64-RELWITHDEBINFO\install`.

- Open PowerShell in administrator mode, using either of these methods:
  - Press `⊞ Win` + `X` then `A`
  - Search for `powershell` in the Start menu and right-click > `Run as administrator`
- Run the following command, replacing `<game directory>` and `<username>`:

```powershell
New-Item -ItemType SymbolicLink -Name "<game directory>\data\engine\local-build" -Target "\\wsl$\Ubuntu\home\<username>\spring\build-windows-64-RELWITHDEBINFO\install"
```

- After the symbolic link has been created, the latest locally compiled engine build will always be available to use with the game.