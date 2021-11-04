## Post Installation Checks

1. Generate a static site by locally executing:  "esmf-profiler -t /path/to/test-traces/atm-ocn -n myname -o out" from the venv (set up in previous step)
2. Perform these UI checks in Chrome, Firefox, and IE:
    -  Open out/index.html in the browser from the local file system
    -  Verify that the site title is correctly displayed at the top of the page and in the browser tab or title bar
    -  Verify that the timestamp is correctly displayed at the top of the page
    -  Verify that version number displayed in upper right matches installed version
    -  Verify the menu items (currently only Load Balance) work as expected
    -  Verify left menu expand/collapse option works correctly
    -  Test drill down functionality of Load Balance chart:
         - Drill down until reaching max depth.  Verify error message is displayed.
         - Verify breadcrumb functions correctly.  Navigate up and down the levels.  Jump between depth levels.
    - Verify Select All / Select None function properly at several different levels
    - Verify that turning on/off individual items in the legend works and chart updates as expected
    - Verify chart image download options work as expected (PNG, JPEG, etc.)
    - Verify view in full screen chart option works as expected
3. Open Javascript console in Chrome and reload page several times.
   - Check for any errors or warnings in the console while clicking through the site.

## Local Install
1. Clone the [latest stable branch](https://github.com/esmf-org/esmf-profiler.git) from the [esmf-profiler repository](https://github.com/esmf-org/esmf-profiler).

2. cd into the appliction path
```bash
cd esmf-profiler
```

3.  Ensure that the ```install_dependencies.sh``` and ```install.sh``` have executable permissions
```bash
chmod +x ./install_dependencies.sh 
chmod +x ./install.sh
```

4.  Execute both scripts as shown below.  A ```venv``` folder will be created on success.
```bash
./install_dependencies.sh && ./install.sh
```

5.  Activate the [virtual environment](https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/).
```bash
source ./venv/bin/activate
```

6.  For pre-release, install the *esmf-profiler* using [pip editable install](https://pip.pypa.io/en/latest/cli/pip_install/#editable-installs).  Running tests require access to [PyPi Public Repositories](https://pypi.org/).  This step is optional, but encouraged.  
```bash
pip install -e . or pip install -e .[test] // to run tests
```

7.  Confirm the installation was successful.  If so, you should now be able to type ```esmf-profiler``` into your terminal and see the help output.
```bash
python -m pytest // optional, to run tests
esmf-profiler
```

8.  Verify All Installation Checks

## Docker Image Build and Run

1. Build the image
```bash
docker build -t esmf-profiler-image .
```

2. Process a test trace using the newly built image
```bash
docker run -it -v $(pwd)/traces:/home/traces esmf-profiler-image esmf-profiler -t /home/traces -n 'automatedtest' -o /home/traces/output
```

3. Verify All Installation Checks

## Push Profile to GitHub

1. Follow procedures for local install

2. Create a new empty repository on Github.

3. Run the following to run a trace and push the results to the repo you created
```bash
esmf-profiler -t tests/fixtures/test-traces -n 'profilepushtest' -o ./out -p git@github.com:<repo-url>
```

4. Verify the output has been published to the repository

5. Verify the branch renders the GUI correctly when accessed via GitHub Pages using the GITHUBPAGES-URL/USERNAME/REPORTNAME URL schema to access.
*You will need to enable Github Pages for the repository*

6. Verify All Installation Checks


## Local file system static site UI testing
TBD - under active development