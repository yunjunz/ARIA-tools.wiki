Welcome to the ARIA-tools wiki!


Error msg:

```bash
LinkError: post-link script failed for package conda-forge::rise-5.7.1-py310hff52083_2
location of failed script: /home/yunjunz/tools/mambaforge/envs/unavco/bin/.rise-post-link.sh
==> script messages <==
<None>
==> script output <==
stdout: 
stderr: Traceback (most recent call last):
  File "/home/yunjunz/tools/mambaforge/envs/unavco/bin/jupyter-nbextension", line 10, in <module>
    sys.exit(main())
  File "/home/yunjunz/tools/mambaforge/envs/unavco/lib/python3.10/site-packages/jupyter_core/application.py", line 285, in launch_instance
    return super().launch_instance(argv=argv, **kwargs)
  File "/home/yunjunz/tools/mambaforge/envs/unavco/lib/python3.10/site-packages/traitlets/config/application.py", line 1043, in launch_instance
    app.start()
  File "/home/yunjunz/tools/mambaforge/envs/unavco/lib/python3.10/site-packages/notebook/nbextensions.py", line 972, in start
    super().start()
  File "/home/yunjunz/tools/mambaforge/envs/unavco/lib/python3.10/site-packages/jupyter_core/application.py", line 274, in start
    self.subapp.start()
  File "/home/yunjunz/tools/mambaforge/envs/unavco/lib/python3.10/site-packages/notebook/nbextensions.py", line 882, in start
    self.toggle_nbextension_python(self.extra_args[0])
  File "/home/yunjunz/tools/mambaforge/envs/unavco/lib/python3.10/site-packages/notebook/nbextensions.py", line 855, in toggle_nbextension_python
    return toggle(module,
  File "/home/yunjunz/tools/mambaforge/envs/unavco/lib/python3.10/site-packages/notebook/nbextensions.py", line 470, in enable_nbextension_python
    return _set_nbextension_state_python(True, module, user, sys_prefix,
  File "/home/yunjunz/tools/mambaforge/envs/unavco/lib/python3.10/site-packages/notebook/nbextensions.py", line 368, in _set_nbextension_state_python
    m, nbexts = _get_nbextension_metadata(module)
  File "/home/yunjunz/tools/mambaforge/envs/unavco/lib/python3.10/site-packages/notebook/nbextensions.py", line 1107, in _get_nbextension_metadata
    m = import_item(module)
  File "/home/yunjunz/tools/mambaforge/envs/unavco/lib/python3.10/site-packages/traitlets/utils/importstring.py", line 38, in import_item
    return __import__(parts[0])
  File "/home/yunjunz/tools/mambaforge/envs/unavco/lib/python3.10/site-packages/rise/__init__.py", line 3, in <module>
    __version__ = pkg_resources.require("rise")[0].version
  File "/home/yunjunz/tools/mambaforge/envs/unavco/lib/python3.10/site-packages/pkg_resources/__init__.py", line 968, in require
    needed = self.resolve(parse_requirements(requirements))
  File "/home/yunjunz/tools/mambaforge/envs/unavco/lib/python3.10/site-packages/pkg_resources/__init__.py", line 829, in resolve
    dist = self._resolve_dist(
  File "/home/yunjunz/tools/mambaforge/envs/unavco/lib/python3.10/site-packages/pkg_resources/__init__.py", line 870, in _resolve_dist
    raise DistributionNotFound(req, requirers)
pkg_resources.DistributionNotFound: The 'webcolors>=1.11; extra == "format-nongpl"' distribution was not found and is required by jsonschema

return code: 1

()
```