pretalx Fontpack Free
==========================

This is a plugin for `pretalx`_.
A collection of free fonts for pretalx

Development setup
-----------------

1. Make sure that you have a working `pretalx development setup`_.

2. Clone this repository, eg to ``local/pretalx-fontpack-free``.

3. Activate the virtual environment you use for pretalx development.

4. Run ``pip install -e .`` within this directory to register this application with pretalx's plugin registry.

5. Add the plugin to the ``core_modules`` setting in the ``[site]`` section of your ``pretalx.cfg``, e.g.
   ``core_modules=pretalx_fontpack_free``. The plugin will provide the fonts to all events on your instance.

6. Restart your local pretalx server. This plugin should show up in the plugin list shown on startup in the console.

Development commands
~~~~~~~~~~~~~~~~~~~~

This plugin uses `just`_ as a task runner and `uv`_ for dependency management.
Run ``just`` with no arguments to list every available command. The most useful ones
are:

``just fmt``
    Auto-format and lint the code.

``just test``
    Run the full test suite with pytest.

Updating the fonts
~~~~~~~~~~~~~~~~~~

To update fonts or add new ones, edit the ``FONTS`` variable in
``scripts/update_fonts.py``, then run::

    uv run scripts/update_fonts.py

Installing pretalx
~~~~~~~~~~~~~~~~~~~~

The tests need pretalx installed in the environment. ``just test`` handles this for
you: if pretalx cannot be imported, it installs the latest version from git before
running the test suite.

If you already have a development version of pretalx around (for example if you want
to test your changes against a specific commit or branch of pretalx), you can also
install pretalx up front yourself:

``just install-pretalx-local /path/to/pretalx``
    Install pretalx from a local checkout as an editable install.

``just install-pretalx``
    Install the latest pretalx from git (runs before tests if no pretalx is installed).


Security
--------

Please report security issues to security@pretalx.com.

License
-------

Copyright 2026 Tobias Kunze

Released under the terms of the Apache License 2.0


.. _pretalx: https://github.com/pretalx/pretalx
.. _pretalx development setup: https://docs.pretalx.org/en/latest/developer/setup.html
.. _just: https://just.systems/
.. _uv: https://docs.astral.sh/uv/
.. _google-webfonts-helper: https://gwfh.mranftl.com/fonts
