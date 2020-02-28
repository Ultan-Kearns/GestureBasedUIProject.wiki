## Environment

In order to to make a reproducible environment `virtualenv` in the following steps (make sure you have Python 3 installed):

1. Upgrade pip3
2. Install virtualenv
3. Create environment
4. Clone repo
5. Activate environment
6. Install requirements

### Linux Instruction Commands

```bash
$ pip3 install --upgrade pip # 1
$ pip3 install virtualenv # 2
$ virtualenv -p python3 venv # 3
$ git clone https://github.com/Ultan-Kearns/GestureBasedUIProject # 4
$ source ./venv/bin/activate # 5
$ pip3 install -r ./GestureBasedUIProject/requirements.txt
```

## Running

Once the virtual environment is set up the project and activated, it can be run via the `python3` command:

```bash
$ python3 GestureBasedUIProject/SimonApp.py
```