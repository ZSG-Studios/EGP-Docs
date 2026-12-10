Enhanced Godot Project
======================

Enhanced Godot Project (EGP) is a Godot 4.8 Mono fork and a C# game workspace.
The supported platforms are Windows x64 and Linux x86_64, using Vulkan only.
The workspace uses private .NET SDK 11.0.101/runtime 11.0.1 with net11.0
packages and the Forward+ renderer. The dummy renderer is
reserved for headless/server tests; no Direct3D, Metal or OpenGL product is supported. Friflo ECS owns gameplay
simulation state. Box2D and Box3D provide physics, with BoxLN coordinating
prediction, rollback, and correction over LiteNet. LimboAI provides behavior
trees and state machines, and Opus encodes and decodes audio.

.. toctree::
   :maxdepth: 1

   getting_started
   extensions

Workspace layout
----------------

The `workspace repository <https://github.com/ZSG-Studios/EnhancedGodotProject>`__
contains the game project, integration source, and build tools.
The `module registry <https://github.com/ZSG-Studios/EnhancedGodotProject/blob/HEAD/MODULES.md>`__
shows which repositories and exact revisions the workspace uses. The
`bootstrap configuration <https://github.com/ZSG-Studios/EnhancedGodotProject/blob/HEAD/egp-tools/public-dependencies.json>`__
controls which pins a clean checkout can install.

* ``egp-engine/`` and ``egp-gde/godot-cpp/`` contain the engine and native
  binding sources.
* ``egp-project/`` contains the C# Signal Recovery game.
* ``egp-validation/project-overlay/`` contains fixtures staged onto an isolated
  game copy for validation.
* ``egp-gde/gde-*/`` contains the Godot build and integration layers, including
  extension manifests, C# wrappers, and compatibility APIs. Built addons load from
  ``egp-project/addons/``.
* ``.egp-data/`` holds generated builds, test workspaces, logs, and caches.

All Windows and Linux compilation and headless/CPU/import/network tests run on
the configured build server, using native Windows NTFS workspaces or Fedora WSL2 ext4 for Linux.
New server builds use all 32 logical CPUs and OS-available RAM without application
caps or memory-based compiler throttling. Physical Windows GPU checks run only
on the assigned Windows GPU host; physical Linux GPU checks run only on the assigned Linux GPU host.
GPU consumers use immutable hash-qualified artifacts and assigned guards; preserve
live sessions and output ownership. No build result substitutes for actual GPU
or game acceptance.

Vendor source and integration
-----------------------------

EGP tracks upstream libraries directly at exact revisions where their public
APIs cover the integration. LimboAI's upstream Godot extension loads without
source patches. The EGP layer prepares its manifest, icons, and C# bindings.
The Opus wrapper and the LiteNet Godot transport bridge live in their respective
EGP addons.

The Windows validation workspace used these upstream source revisions.

* LimboAI: `267f061 <https://github.com/limbonaut/limboai/commit/267f061c97f3a3f49115fbac24847cf0323ffef1>`__
* Opus: `20d68ddd <https://github.com/xiph/opus/commit/20d68ddd27e124a046f77b27c9cc7b97e9605044>`__
* Native Box2D: `a394b5b <https://github.com/erincatto/box2d/commit/a394b5b698e40bdd3e14f005018deb44d7630f6c>`__
* Friflo ECS: `3929d8e <https://github.com/friflo/Friflo.Engine.ECS/commit/3929d8ea29c1f80baa48fc21866969a198f321c9>`__

LiteNet's managed addon resolves LiteNetLib 2.1.5 and LiteEntitySystem 1.3.0.
Networking and ECS replication use separate Godot integration modules. The
physics integration uses Box2D's public snapshot API and refreshes the
Godot-facing body state on restore. The validated Box3D checkout includes a
small native addition for in-process rollback snapshots.

Scope of the upstream manual
----------------------------

The rest of this manual is upstream Godot documentation. Use it for retained
Godot APIs such as the scene tree, resources, C#, and Forward+ rendering.
Use this EGP section for differences in the fork. The current EGP build
omits GDScript, OpenGL, Android, iOS, web exports, and Godot's built-in
networking modules. Networking in the EGP workspace uses the installed
LiteNet bridge.

See the `official Godot manual <https://docs.godotengine.org/>`__ for upstream
versions and platform support.
