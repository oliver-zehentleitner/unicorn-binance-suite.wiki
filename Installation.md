If you run into errors, please try those hints:

## LINUX/UNIX

### For apt (Ubuntu, Debian...):
```
sudo apt-get install python3-dev gcc make
python3 -m pip install setuptools --upgrade
python3 -m pip install setuptools_rust --upgrade
python3 -m pip install wheel --upgrade
python3 -m pip install unicorn-binance-suite --upgrade
```

### For apt (Ubuntu, Debian...) on Raspberry PI:
```
sudo apt-get install libffi-dev
sudo pip install --upgrade pip
sudo curl https://sh.rustup.rs -sSf | sh
```

### For yum (CentOS, RHEL...):
```
sudo yum install python3-devel gcc make
python3 -m pip install setuptools --upgrade
python3 -m pip install setuptools_rust --upgrade
python3 -m pip install wheel --upgrade
python3 -m pip install unicorn-binance-suite --upgrade
```

### For dnf (Fedora...):
```
sudo dnf install python3-devel gcc make
python3 -m pip install setuptools --upgrade
python3 -m pip install setuptools_rust --upgrade
python3 -m pip install wheel --upgrade
python3 -m pip install unicorn-binance-suite --upgrade
```

### For zypper (openSUSE...):
```
sudo zypper in python3-devel gcc make
python3 -m pip install setuptools --upgrade
python3 -m pip install setuptools_rust --upgrade
python3 -m pip install wheel --upgrade
python3 -m pip install unicorn-binance-suite --upgrade
```

### For apt-cyg (Cygwin...):
```
apt-cyg install python3-devel gcc make
python3 -m pip install setuptools --upgrade
python3 -m pip install setuptools_rust --upgrade
python3 -m pip install wheel --upgrade
python3 -m pip install unicorn-binance-suite --upgrade
```

### For brew (macOS):
Do [this](https://github.com/LUCIT-Systems-and-Development/unicorn-binance-suite/wiki/ssl.SSLCertVerificationError-on-Mac-OS) to avoid the `SSLCertVerificationError` on Mac.
```
python3 -m pip install setuptools --upgrade
python3 -m pip install setuptools_rust --upgrade
python3 -m pip install wheel --upgrade
python3 -m pip install unicorn-binance-suite --upgrade
```

## WINDOWS
Install "Build Tools for Visual Studio": https://visualstudio.microsoft.com/downloads/
```
py -m pip install setuptools --upgrade
py -m pip install setuptools_rust --upgrade
py -m pip install wheel --upgrade
py -m pip install unicorn-binance-suite --upgrade
```
