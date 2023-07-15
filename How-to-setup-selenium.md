## Install Selenium package using pip:

### Note that this installation is specific to chrome only

- First install the selenium package using pip
```bash
pip3 install selenium
```

- Install Chrome and ChromeDriver:

```basg
sudo apt-get install google-chrome-stable
sudo apt-get install chromium-chromedriver
```

- Note: It's important to have compatible version of chromedriver with the current chrome. If chrome is already install, then check the version of chrome and then check [this](https://chromedriver.chromium.org/downloads) to get the right version of chromedriver. Note `sudo apt-get install chromium-chromedriver` is optional, you can also download from [here](https://chromedriver.chromium.org/downloads) by checking the compatible version with the existing chrome browser.

- Import Selenium in your Python script:

```python
from selenium import webdriver
```

- Set up the Chrome driver in your script:

```python
driver = webdriver.Chrome()
```

- You can also specify the path to the ChromeDriver executable if it's not in the default location:

```python
driver = webdriver.Chrome(executable_path='/path/to/chromedriver')
```

- Start using Selenium for web automation. For example, you can open a webpage using the driver:

```python
driver.get("https://www.example.com")
```

- You can perform various actions and interact with the webpage using Selenium's API.

## Permission to executable

- To set the appropriate permissions for the chromedriver executable file, you can use the chmod command. Here's an example of how to set the permissions:

- Open a terminal in Ubuntu.

- Navigate to the directory where the chromedriver file is located. For example, if the chromedriver file is in the `/path/to/chromedriver/` directory, you would use:

```bash
cd /path/to/chromedriver/
```

- Set the executable permissions for the file using the chmod command:

```bash
chmod +x chromedriver
```

- The +x flag sets the executable permission for the file.

- Verify the permissions by using the `ls -l` command. The output should show the executable permission for the chromedriver file:

```bash
ls -l chromedriver
```

- The result should look similar to:

```bash
-rwxr-xr-x 1 user group 12345678 Jul 15 10:00 chromedriver
```

- The -rwxr-xr-x indicates that the file has executable permissions for the owner, group, and others.

- By setting the executable permission using `chmod +x`, you allow the chromedriver file to be executed as a program.

- Note: Replace `/path/to/chromedriver/` with the actual path to the chromedriver file in your system. Additionally, ensure that you have the necessary permissions to modify the file's permissions.