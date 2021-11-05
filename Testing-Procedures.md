## Set up branch for testing

Clone the repository and check out the branch to be tested.
Assume the branch to be tested is called `feature/new` and the final desired result is for `feature/new` to be merged into the `development` branch.  We need to merge locally to test.

**Important:  Always create a fresh clone in a new directory**
```bash
git clone git@github.com:esmf-org/esmf-profiler.git
cd esmf-profiler
git checkout feature/new
git checkout development
git merge feature/new
```

## Local Install

1.  Ensure that the ```install_dependencies.sh``` and ```install.sh``` have executable permissions
```bash
chmod +x ./install_dependencies.sh 
chmod +x ./install.sh
```

2.  Execute install_dependencies.sh
```bash
./install_dependencies.sh
```
- [ ] `./dependencies/INSTALL/swig-4.0.2` exists
- [ ] `./dependencies/INSTALL/babeltrace2-2.0.4` exists
- [ ] `./dependencies/INSTALL/babeltrace2-2.0.4/bin/babeltrace2` executes and produces a usage message

3.  Execute install.sh
```bash
./install.sh
``````
- [ ] directory `./venv` is created
- [ ] verify `./venv/bin/activate` has `PYTHONPATH` and `LD_LIBRARY_PATH` correctly set at bottom of script and that those paths exist

3.  Activate the [virtual environment](https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/).
```bash
source ./venv/bin/activate
```

4.  Install the *esmf-profiler* using [pip editable install](https://pip.pypa.io/en/latest/cli/pip_install/#editable-installs).  
```bash
pip install -e .[test] 
```

- [ ] verify version tag of esmf-profiler python package is as expected


5.  Run pytests
```bash
python -m pytest 
```
- [ ] verify all pytest tests pass

6.  Run esmf-profiler
```bash
esmf-profiler
```

- [ ] verify esmf-profiler usage message is displayed with no command line args



## Docker Image Build and Run

1. Build the image
**Important:  use `--no-cache` argument to rebuild all layers**
```bash
docker build -t esmf-profiler-image . --no-cache
```
- [ ] verify docker build completes without error


2. Process a test trace using the newly built image
```bash
docker run -it -v $(pwd)/testout:/home/testout esmf-profiler-image esmf-profiler -t /home/esmf-profiler/tests/fixtures/test-traces/atm-ocn-concurrent -n 'automatedtest' -o /home/testout
```
- [ ] verify `testout` directory contains static site files
- [ ] verify `testout/data` has `load_balance.json` and `site.json` files




## Push Profile to GitHub

1. Follow procedures for local install

2. Create a new empty repository on GitHub or use an existing one.  **Enable Github Pages for the repository.**

3. Process a trace and push the results to the remote repository.
```bash
esmf-profiler -t tests/fixtures/test-traces -n 'profilepushtest' -o ./out -p git@github.com:<repo-url>
```
- [ ] verify that static site is committed and pushed to remove repo (navigate to GitHub to confirm commit is there)
- [ ] verify that static site is in the correct place in the directory structure (username/name)
- [ ] verify that the site GUI is displayed as expected at the URL


## Profile Site UI Testing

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