<h1 align="center">Nativefy</h1>

<p align="center">Turn any website into a native Electron desktop application with a single command on Linux, BSD, or other Unix-like systems.</p>

##

## Features
- Create native desktop apps from any website.
- Automatic setup (installs Node.js, npm, and Nativefier if missing).
- Adds the app to your system PATH for easy launching.
- Simple and lightweight shell script.

## Installation
Download and install the script with:

```sh
sudo curl -sL "https://raw.githubusercontent.com/ganeshkumar0x/Nativefy/refs/heads/main/nativefy" -o /usr/local/bin/nativefy
sudo chmod +x /usr/local/bin/nativefy
```

## Usage
Run the script in the terminal:

```sh
nativefy
```

Enter the website URL and the application name when prompted.
After the build, launch your new app directly by typing its name.

## Uninstallation
To remove the script, run:

```sh
sudo rm /usr/local/bin/nativefy
```

## Supported Platforms
- Linux
- BSD
- Other Unix-like systems

## License
This project is licensed under the [MIT License](LICENSE).
