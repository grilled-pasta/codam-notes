[GitHub](https://github.com/grilled-pasta/the_codex/)
## Resources

[Stack Overflow: How to determine if Python is running inside a virtualenv?](https://stackoverflow.com/a/1883251)
[The Python Standard Library: How venvs work](https://docs.python.org/3/library/venv.html#how-venvs-work)
~~
[Stack Overflow: How do I find the location of my Python site-packages directory?](https://stackoverflow.com/a/12950101)
[The Hitchhiker’s Guide to Packaging](https://the-hitchhikers-guide-to-packaging.readthedocs.io/en/latest/introduction.html)
[Installing Python Modules](https://docs.python.org/3.14/installing/index.html)
[Python, Debian, and the install locations](https://ffy00.github.io/blog/02-python-debian-and-the-install-locations/)
~~
[Stack Overflow: module 'importlib' has no attribute 'util'](https://stackoverflow.com/a/66797745)
[Stack Overflow: How to check if a module is installed in Python and, if not, install it within the code?](https://stackoverflow.com/a/76719356)

## Snippets

```python
def in_venv():
    return sys.prefix != sys.base_prefix
```

> _Using the `VIRTUAL_ENV` environment variable is not reliable_. It is set by the virtualenv `activate` shell script, but a virtualenv can be used without activation by directly running an executable from the virtualenv's `bin/` (or `Scripts`) directory, in which case `$VIRTUAL_ENV` will not be set. Or a non-virtualenv Python binary can be executed directly while a virtualenv is activated in the shell, in which case `$VIRTUAL_ENV` may be set in a Python process that is not actually running in that virtualenv.

```python
>>> import site; site.getsitepackages()
['/usr/local/lib/python2.7/dist-packages', '/usr/lib/python2.7/dist-packages']
```

## Questions
> What does a virtual environment actually isolate, and what does it not isolate? And why would you ever choose Poetry over a plain requirements.txt ?
