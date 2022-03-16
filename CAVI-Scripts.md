# Cumulus Grid Download

The initialization of the `rtsutils` package provides a template script (`cumulus.py`) that can be used as-is or copied.  Any changes to the template script will be overwritten if the initialization script (`rtsutil_init.py`) is executed.  `rtsutil_update.py` only updates any changes to the [rts-utils](https://github.com/USACE/rts-utils) repository; modified scripts in the CAVI watershed are safe and not overwritten.  Configurations for the Cumulus script are also safe because each script, and copy of that script, creates its own configuration dependency.  A `HEADLESS` option is provided in the code allowing the user to create the configuration (HEADLESS = False) and then executing without the GUI (HEADLESS = True).  There are parameters that the user may need to change but in most cases these should be good.

```
params_ = {
    "Host": "cumulus-api.corps.cloud",
    "Scheme": "https",
    "Timeout": 150  # default is 300
}
```

`Timeout` can be increased to facilitate long download times or completely left out of the configuration to default to 300 seconds.  `Host` should already be set properly.  The `Scheme` should not be modified.  The time window is determined by the CAVI and active tab.  If the active tab is `Modeling` and no forecast open, an exception is raised and the program stops.


# Watershed Extract

The initialization of the `rtsutils` package provides a template script (`extract.py`) that can be used as-is or copied.  Any changes to the template script will be overwritten if the initialization script (`rtsutil_init.py`) is executed.  `rtsutil_update.py` only updates any changes to the [rts-utils](https://github.com/USACE/rts-utils) repository; modified scripts in the CAVI watershed are safe and not overwritten.  Configurations for the Extract script are also safe because each script, and copy of that script, creates its own configuration dependency.  A `HEADLESS` option is provided in the code allowing the user to create the configuration (HEADLESS = False) and then executing without the GUI (HEADLESS = True).  There are parameters that the user may need to change but in most cases these should be good.

```
params_ = {
    "Host": "cumulus-api.corps.cloud",
    "Scheme": "https",
    "Timeout": 150  # default is 300
}
```

`Timeout` can be increased to facilitate long download times or completely left out of the configuration to default to 300 seconds.  `Host` should already be set properly.  The `Scheme` should not be modified.  The time window is determined by the CAVI and active tab.  If the active tab is `Modeling` and no forecast open, an exception is raised and the program stops.

# CWMS Radar 2 DSS


# Get USGS

