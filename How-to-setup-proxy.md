1. Following variables needs to be set accordingly in the [iitd-login.py](http://github.com/) script:

For example -
```python
PROXY_BASE_URL = 'xen03.iitd.ac.in'
userid = 'mcs21xxxx'
passwd = None
```
> **NOTE**: if `passwd` variable is set to None, then user input will be asked on execution of script.

2. Setting up following proxy variables in `/etc/environment` file and in `~/.bashrc` file.:

For example -
```bash
export http_proxy=http://xen03.iitd.ac.in:3128
export https_proxy=http://xen03.iitd.ac.in:3128
export HTTP_PROXY=http://xen03.iitd.ac.in:3128
export HTTPS_PROXY=http://xen03.iitd.ac.in:3128
export NO_PROXY=http://xen03.iitd.ac.in:3128
```

3. For executing script in the background execute following command from shell:
```bash
env -u http_proxy -u https_proxy -u HTTP_PROXY -u HTTPS_PROXY python3 iitd-login.py
```
> **NOTE**: logs will be redirected to syslog.

4. For executing script in the foreground (for debugging purposes) execute following command from shell:
```bash
env -u http_proxy -u https_proxy -u HTTP_PROXY -u HTTPS_PROXY python3 iitd-login.py -d
```
> **NOTE**: logs will be redirected to stdout for debugging.