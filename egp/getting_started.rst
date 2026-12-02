Getting started with EGP
========================

The verified setup is Windows x64 Debug with the workspace's Godot 4.8 Mono
editor, its matching C# SDK, and .NET 10. An engine build uses an x64 Visual
Studio Developer Command Prompt, Python with SCons, CMake, and Ninja.

Fetch the workspace sources
---------------------------

Clone the `workspace repository <https://github.com/ZSG-Studios/EnhancedGodotProject>`__
and run the bootstrap from its root.

.. code-block:: powershell

   .\tools\bootstrap-public.ps1 -Plan
   .\tools\bootstrap-public.ps1 -AvailableOnly

``-Plan`` prints the selected repositories and revisions. ``-AvailableOnly``
fetches the configured pins that are ready. Add ``-IncludeReference`` to fetch
the documentation and website source checkouts.

Check the `module registry <https://github.com/ZSG-Studios/EnhancedGodotProject/blob/HEAD/MODULES.md>`__
for the current EGP build pins before building. A fresh checkout needs the
matching EGP engine and native module sources. Follow the
`project build guide <https://github.com/ZSG-Studios/EnhancedGodotProject/blob/HEAD/egodot-project/README.md>`__
for matching source and tool requirements. Build the editor and its SDK into
``egodot/bin`` before installing the native addons.

Install and test the base addons
--------------------------------

From the workspace root, close other Godot processes that have
``egodot-project`` open, then run the install, import, and readiness steps.

.. code-block:: powershell

   .\tools\build-gdext.bat base debug
   .\egodot\bin\godot.windows.editor.x86_64.mono.console.exe --headless --path .\egodot-project --import
   .\tools\run-readiness.ps1

The first import discovers the installed extension manifests. The readiness
runner launches each scene in a new process and prints the directory for its
logs under ``.egp-data/logs/readiness/``. To run selected checks, pass
``-Check ecs-physics,litenet`` to the readiness script.

On December 2, 2026, the Windows Debug suite passed 161 checks across eight
scenes. This covers ECS-driven 2D and 3D physics, rollback and prediction,
loopback networking, ECS replication, LimboAI, and Opus. Linux, macOS, and
exported game builds are outside that verification.

See :doc:`overview` for the workspace layout and the differences from upstream
Godot.
