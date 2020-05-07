**Info by and for developers**

The following assumes standard relative location of Cylc component repositories:
```bash
~/cylc/
~/cylc/cylc-flow
~/cylc/cylc-uiserver
~/cylc/cylc-ui
```

# cylc-flow

...

# cylc-uiserver

It may be helpful to start the UIS without JupyterHub:
```
cylc-uiserver --port=50625 -s $HOME/cylc/cylc-uiserver/../cylc-ui/dist
```

# bulk memory profiling with memory_profiler
```bash
pip install memory_profiler
pip install matplotlib
# run the process to be profiled:
mprof run cylc-uiserver --port=50625 -s /home/oliverh/cylc/cylc-uiserver/../cylc-ui/dist
# after the process is stopped or killed, generate the profile plot:
mprof plot --output memory-profile.png
# and view it:
eog memory-profile.png
```
