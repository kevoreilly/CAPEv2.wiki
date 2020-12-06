#### ToDo
* Add TOC

Here we will collect all our small tips and tricks which isn't documentad and you can find them only by reading code

### Stop CAPE for maintenance
* Details can be found in this [commit](https://github.com/kevoreilly/CAPEv2/commit/0b1e56782cd3e05cf8ac203588547e107f306952)
* To stop it just execute
    * `ps aux|grep "python3 cuckoo.py"|awk '{ print $2 }'| xargs kill -1`

### How to debug analyzer and any script that executes inside of the virtual machine
0. Ensure that you stopped all required services as `systemctl stop cape.service`
1. Start cape as `CAPE_DBG=1 python3 cuckoo.py -d`
2. Add a new task, DISABLE __human interaction emulation__ checkbox, set very high __timeout__ like 1000
3. Once task start, core will upload analyzer folder to virtual machine
4. Attach to virtual machine
5. Start __analyzer.py__ by hand in cmd.exe with admin privilages:
    * Ex: c:\\windows\py.exe c:\\tmp<path>\analyzer.py
6. You will see what fails, and if you don't, add more debugging lines or attach `pdb` or any other tool that you like

### How to `git pull` with private changes, without leaking them?
```
git add --all
git commit -m '[STASH]'
git pull --rebase origin master
# fix conflict (rebase) if needed
git reset HEAD~1
```