Getting started with EGP
========================

Use the matching workspace Godot 4.8 Mono editor/C# SDK, private .NET SDK
11.0.100/runtime 11.0.0 and net11.0 packages with pinned xmake. Windows builds require the x64 Visual Studio tools/Windows SDK and
Python/zstandard. CMake/Ninja are vendor-only backend tools. Windows x64 and
Linux x86_64 use Vulkan and Forward+ only. Select exact matching, qualified
editor/SDK/addon receipts; build and runtime acceptance remain distinct.

Fetch the workspace sources
---------------------------

Clone the `workspace repository <https://github.com/ZSG-Studios/EnhancedGodotProject>`__
and run the bootstrap from its root.

.. code-block:: powershell

   .\egp-tools\bootstrap-public.ps1 -Plan
   .\egp-tools\bootstrap-public.ps1 -AvailableOnly

``-Plan`` prints the selected repositories and revisions. ``-AvailableOnly``
fetches the configured pins that are ready. Add ``-IncludeReference`` to fetch
the documentation and website source checkouts.

Check the `module registry <https://github.com/ZSG-Studios/EnhancedGodotProject/blob/HEAD/MODULES.md>`__
for the current EGP build pins before building. A fresh checkout needs the
matching EGP engine and native module sources. Follow the
`project build guide <https://github.com/ZSG-Studios/EnhancedGodotProject/blob/HEAD/egp-project/README.md>`__
for matching source and tool requirements. Build ``egp-editor`` for a matching
generated editor/GodotSharp bundle; use its verified receipt for actual paths,
not the retired ``egp-engine/bin`` output convention.

Install and launch Signal Recovery
----------------------------------

In the assigned native Windows workspace on the configured build server, select isolated
xmake configuration/global caches under ``.egp-data/cache/xmake`` and build the
required generated profile. New server builds use all 32 logical CPUs and
OS-available RAM without application caps or memory-based compiler throttling:

.. code-block:: powershell

   $env:XMAKE_CONFIGDIR = "$PWD/.egp-data/config/windows-debug"
   $env:XMAKE_GLOBALDIR = "$PWD/.egp-data/cache/xmake/global"
   xmake f -p windows -a x64 -m debug -o "$PWD/.egp-data/work/windows-debug/build" --egp_graphics=vulkan --egp_generated_root="$PWD/.egp-data/work/windows-debug/.egp-data"
   xmake build -j32 egp-editor
   xmake build -j32 egp-base
   xmake build -j32 egp-project

These commands do not install into or import a live game. The default addon
prefix is ``.egp-data/build/xmake/<platform>/x86_64/<mode>/install/project/addons``;
``egp-project`` prepares an isolated managed consumer. The owning project
coordinator separately approves physical-copy/hash and consumer checks before
activation. All Windows and Linux compilation and headless/import/CPU/network
tests run on the configured build server: Windows uses native NTFS workspaces, Linux uses
Fedora WSL2 ext4. Physical Windows GPU tests alone run on the assigned Windows GPU host;
physical Linux GPU tests run on the assigned Linux GPU host. Neither GPU host compiles
or runs standalone headless tests. Preserve live sessions and use immutable
hash-qualified artifacts with the assigned GPU guards. Windows editor-mode
import needs a suitable scheduled server runner;
headless editor initialization may open sockets. Unsupported/all-addon/platform
and actual game/GPU/runtime gates are not cleared by build routing.

After an activation handoff, use the matching qualified generated bundle editor.
Open the game project in the matching editor and press **F5** to launch
Signal Recovery. See the
`validation guide <https://github.com/ZSG-Studios/EnhancedGodotProject/blob/HEAD/egp-validation/README.md>`__
for fixtures and headless checks in a separately staged project.

See :doc:`overview` for the workspace layout and the differences from upstream
Godot.
