Getting started with EGP
========================

EGP uses the workspace's pinned xmake 3.1.3 entrypoint for first-party
engine, matching C# SDK, addon, validation and package work. It requires .NET 10
and a native desktop toolchain. Linux uses Vulkan; Windows uses Direct3D 12.
CMake and Ninja are retained as third-party backend prerequisites. First-party
SCons, CMake, Make and Rake graphs are retired.

Fetch the workspace sources
---------------------------

Clone the `workspace repository <https://github.com/ZSG-Studios/EnhancedGodotProject>`__
and run the public bootstrap from its root in PowerShell.

.. code-block:: powershell

   .\egp-tools\bootstrap-public.ps1 -Plan
   .\egp-tools\bootstrap-public.ps1 -AvailableOnly

``-Plan`` prints the selected repositories and revisions. ``-AvailableOnly``
fetches the configured pins that are ready. Add ``-IncludeReference`` to fetch
the documentation and website checkouts. Preserve the committed root and nested
submodule pins; do not substitute moving upstream branch heads.

Check the `module registry <https://github.com/ZSG-Studios/EnhancedGodotProject/blob/main/MODULES.md>`__
and `build guide <https://github.com/ZSG-Studios/EnhancedGodotProject/blob/main/README.md>`__
for the selected source revisions, exact tool/package requirements and remaining
qualification gates. The registry describes source selection; physical artifact
receipts establish compatibility and platform acceptance separately.

Build a matching editor and addons
----------------------------------

Use an isolated configuration and output namespace under ``.egp-data``. With the
pinned xmake executable available, an explicit Linux editor configuration starts
from the workspace root:

.. code-block:: bash

   export DOTNET_CLI_TELEMETRY_OPTOUT=1
   export XMAKE_CONFIGDIR="$PWD/.egp-data/cache/xmake/editor-linux"
   export XMAKE_GLOBALDIR="$PWD/.egp-data/cache/xmake/global"
   export NUGET_PACKAGES="$PWD/.egp-data/cache/nuget/packages"
   xmake f -p linux -a x86_64 -m debug --egp_engine_target=editor --egp_graphics=vulkan --egp_mono=y
   xmake build -j "$(getconf _NPROCESSORS_ONLN)" egp-editor
   xmake build -j "$(getconf _NPROCESSORS_ONLN)" egp-base
   xmake build egp-addon-bindings

Use the native host's available cores with measured memory admission; reduce
concurrency only when the actual memory budget requires it. Do not copy the
Linux job count or configuration onto a different host. Windows builds use
``-p windows -a x64 --egp_graphics=d3d12`` with x64 Visual Studio C++ tools and
the matching Windows SDK.

``egp-editor`` composes the native editor and matching GodotSharp bundle.
``egp-base`` builds the required addons into an isolated prefix. A bare engine
binary, a version string, or a populated output folder does not establish that
an editor, SDK and addon set match. Select immutable physical artifacts using
the producer, bundle and prefix receipts; do not install into a live game by
default or replace loaded binaries.

Test the selected candidate
----------------------------

The root graph exposes ``egp-native-tests``, ``egp-validation``,
``egp-project-import`` and ``egp-sdk-source-generator-tests`` as explicit targets.
Use the build guide and each target's input contract for the selected candidate;
compilation, headless checks, GPU rendering, exports and packaged runtime are
separate acceptance gates. Historical results do not qualify newly merged
sources or another platform.

Keep Linux builds and tests on Linux. Windows compilation and headless
CPU/import/network/internal/managed/package checks run on an eligible isolated
Windows Server runner. The Windows desktop GPU host receives immutable
server-built binaries and helpers for graphics validation only; it must not
compile or run CPU/network fallback tests. Preserve socket-free, NoFocus and
strict exact-target cleanup rules for desktop GPU checks.

See :doc:`overview` for the workspace layout and differences from upstream Godot.
