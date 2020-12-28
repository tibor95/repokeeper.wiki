You can get this error on python update. E.g. when repokeeper was installed under python3.8, but you have python3.9 now:

```
$ repokeeper 
Traceback (most recent call last):
  File "/usr/bin/repokeeper", line 33, in <module>
    sys.exit(load_entry_point('repokeeper==0.3.2', 'console_scripts', 'repokeeper')())
  File "/usr/bin/repokeeper", line 22, in importlib_load_entry_point
    for entry_point in distribution(dist_name).entry_points
  File "/usr/lib/python3.9/importlib/metadata.py", line 524, in distribution
    return Distribution.from_name(distribution_name)
  File "/usr/lib/python3.9/importlib/metadata.py", line 187, in from_name
    raise PackageNotFoundError(name)
importlib.metadata.PackageNotFoundError: repokeeper
```
To verify the issue you can try this:

```
$ find /usr/lib -name repokeeper
/usr/lib/python3.8/site-packages/repokeeper
```
And than find out your current version of python with 'python -V'. Versions will differ probably

The solution can be:
* reinstall the repokeeper with actual python to get it in correct site-packates
* run it with corresponding python version (3.8 in above example)
* copy repokeeper stuff from old site-packages to site-packages of current python (dirty, but should work)
