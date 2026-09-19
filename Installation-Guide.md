# Installation Guide

Clone git repo.
```bash
git clone https://github.com/FLimeGreen/MyTreeView.git
cd ./MyTreeView
chmod +x ./build.sh ./build_installer.sh ./build_mytree.sh
```

Build software and Installer.

```bash
./build.sh
```

You will find the compiled Software in /MyTreeView/out.

To install:

```bash
cd out
./installer.sh
```

You can either open a new terminal or reload it with the following command:
```bash
source ~/.bashrc    # für bash
source ~/.zshrc     # für zsh
```

Now you can run `mytree` to start the Program.