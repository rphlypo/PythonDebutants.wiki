### Prerequisites

As usual, we will use `#` to denote sudo rights (root), and `$` to denote regular user rights at the prompt

* A working Ubuntu installation (I used Ubuntu 18.10)
* An iso-file of an Ubuntu flavour (I chose Ubuntu 18.10, but this also worked with LUbuntu 18.04)
* A free usb port and a usb key with at least 8 GB of storage space (will all be wiped !)
* Installing the utilities
  * CUBIC: Custom Ubuntu ISO creator
    ```bash
    # apt-add-repository ppa:cubic-wizard/release
    # apt update
    # apt install cubic
    ```
  * mkusb: graphical wrapper for dd
    ```bash
    # apt-add-repository ppa:mkusb/ppa
    # apt update
    # apt install mkusb usb-pack-efi
    ```
* /!\ you must permit root to use X, which may be done through the following command in the (emulated) terminal
  ```bash
  $ xhost +
  ```
* create a file `install.sh` with the following content:
  ```bash
  #!/bin/bash

  # add a user with password 'grenoble' and add user to sudo'ers
  useradd -m -s /bin/bash -p $(mkpasswd -H md5 grenoble) -c 'python Formation Continue' pythonfc
  usermod -aG sudo pythonfc

  # get visual code from the snap store and install
  # gconf-2-4 dependency - not in standard repositories, needs universe
  sudo add-apt-repository universe
  apt update
  # get vscode and install
  if ! command -v code >/dev/null; then
      wget https://go.microsoft.com/fwlink/?LinkID=760868 -O vscode.deb
      dpkg -i vscode.deb
      apt install -y -f 
  fi

  # some visually more attractive shell theme
  # add-apt-repository triggers apt update, no need to invoke explicitely
  add-apt-repository ppa:daniruiz/flat-remix -y
  apt install -y flat-remix flat-remix-gtk

  # install vim, git, and whois (whois provides 'mkpasswd')
  apt install -y vim git whois

  # change active user to pythonfc and cd to its home directory to continue
  su pythonfc<<'EOF'
  cd $HOME
  echo changed working directory to $HOME

  # set the flat-remix as the desktop interface
  gsettings set org.gnome.desktop.interface icon-theme "Flat-Remix-Dark"
  gsettings set org.gnome.desktop.interface gtk-theme "Flat-Remix-GTK-Darker"

  # configure vscode for the user
  code --install-extension ms-python.python
  code --list-extensions

  # install python 3.7 with additional packages using miniconda3 64bit
  if [ ! -d "$HOME/miniconda3" ]; then 
      wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh -O miniconda3.sh
      bash miniconda3.sh -b -p $HOME/miniconda3
      echo ". $HOME/miniconda3/etc/profile.d/conda.sh" >> $HOME/.bashrc
      echo "conda activate" >> $HOME/.bashrc
      . $HOME/miniconda3/etc/profile.d/conda.sh
      conda activate
      conda install -y numpy scipy scikit-learn scikit-image pandas statsmodels jupyter matplotlib plotly bokeh
  fi

  # get the course material
  if [ ! -d "$HOME/PythonDebutants" ]; then
      git clone https://github.com/rphlypo/PythonDebutants.git
  fi
  EOF
  cd $HOME
  echo changed working directory back to $HOME
  ```

<script src="https://gist.github.com/rphlypo/5a61e4c34f1d9a0315cf196ed5e9b014.js"></script>


### Making the custom USB iso-image

* in the terminal where everyone has been given rights to use X, invoke cubic
  ```bash
  $ cubic
  ```
    * choose a project directory
    * point to your downloaded Ubuntu image
    * rename the Release Name if you'd like so
    * after copying and extracting the files, you will be taken to a `#chroot` running Ubuntu locally
        * drag-and-drop `install.sh` (get it [here](https://gist.github.com/rphlypo/5a61e4c34f1d9a0315cf196ed5e9b014)) on the chroot console
       ```bash
       # bash install.sh
       ```
    * click `next` until the new iso is written with its md5 sum
    * you may delete project files before finishing up

### Writing the freshly brewn iso-image to a usb stick

```bash
$ mkusb
```
* use `dbus` when requested
* options : 
    * `install (i)`
    * `persistent live (p)`
    * On a 16GB USB stick I chose 50% of usage for the operating system, 50% of mass storage (available under windows and linux, may come in handy !) 
    * I did not check any additional installs such as `usb-pack-efi`
    * be patient and wait (yes, it is a little more than 5 seconds &hellip;)
 

