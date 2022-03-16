rts-utils wiki

## Getting started

_Please note, script_downloader has been replaced by the new process below._

`rtsutils` has been refactored to act more like an installed Python package within the CAVI virtual environment.  Code that once added `rtsutils` to the `PYTHONPATH`, within each script, has been removed and CAVI configurations modified by the installer placing the package in the `PYTHONPATH`.  This allows for traditional `import` statements accessing `rtsutils` modules.  A single `include` statement will be added to the CWMS installation CAVI configuration file during the installation process.

### How to install:
1. Copy the contents of [rtsutils_init.py](https://raw.githubusercontent.com/USACE/rts-utils/stable/dist/rtsutils_init.py)
2. Create a new script in the CWMS CAVI/HEC-RTS called **rtsutils_init**
3. Paste the contents of Step 1 into the new script, saving the script.
4. Run **rtsutils_init** (recommend running with console output to in case of errors)

Upon successful setup completion, you should see the following:

![Screen Shot 2022-03-16 at 11 04 27 AM](https://user-images.githubusercontent.com/46494851/158621544-b00c16df-4da1-4c3f-9d6d-1d9dc3f58e83.png)

After restarting the CAVI, you should now have the following scripts available:

![Screen Shot 2022-03-16 at 11 07 41 AM](https://user-images.githubusercontent.com/46494851/158622288-47de3a62-b11c-4920-bfbb-878f3c0092d1.png)




### How to update:
- Initialization of the **rtsutils** package provides a script (**rtsutils_update.py**) to update changes in the `rts-utils` repo
- Running **rtsutils_update.py** executes a `Go` implementation of `git pull` updating the local copy of any changes
- The user is presented with a message dialog returning results but it is good practice to review the `Console Output`

Successful execution with repository up-to-date
```
2022/03/16 11:16:29 Service up: https://github.com
2022/03/16 11:16:29 Initiating 'git' command
2022/03/16 11:16:30 Repository already up-to-date
```


## Script Documentation
- [Cumulus Grid Download](CAVI-Scripts#cumulus-grid-download)
- [Watershed Extract](CAVI-Scripts#watershed-extract)
- [CWMS RADAR](CAVI-Scripts#cwms-radar-2-dss)
- [Get USGS](CAVI-Scripts#get-usgs)
