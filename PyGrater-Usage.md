### Requirements

- [Python 3](https://www.python.org/)
- [beautifulsoup4](https://pypi.org/project/beautifulsoup4/)
- [Requests](https://pypi.org/project/requests/)
- [lxml](https://pypi.org/project/lxml/)

### How to Use PyGrater in Linux(Recommended)
This is the recommended way of using PyGrater.
```Bash
git clone https://github.com/d0ntblink/pygrater
cd pygrater/Bash
pygrater <yourquestions>
```
You can also always use -h for further information
```Bash
pygrater -h
```
There is currently a Makefile in the works to automatically install PyGrater and its dependencies in you local bin folder so you can use pygrater anywhere in your CLI.
For now, just move the Bash folder and its content from  this repository to /usr/local/bin.
### How to Use PyGrater on Other Platforms
Other platforms should use python directly to interact with PyGrater.
```Bash
git clone https://github.com/d0ntblink/pygrater
cd pygrater
python main.py
```