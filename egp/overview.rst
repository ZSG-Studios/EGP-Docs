Enhanced Godot Project
======================

Enhanced Godot Project (EGP) is a desktop Godot Mono fork and C# integration
workspace using .NET 10. Friflo ECS provides gameplay simulation state. Box2D
and Box3D provide physics, with BoxLN coordinating prediction, rollback and
correction over LiteNet. LimboAI provides behavior trees and state machines;
Opus handles audio coding.

.. toctree::
   :maxdepth: 1

   getting_started

Workspace layout
----------------

The `workspace repository <https://github.com/ZSG-Studios/EnhancedGodotProject>`__
contains integration source and the shared root ``xmake.lua`` entrypoint. The
`module registry <https://github.com/ZSG-Studios/EnhancedGodotProject/blob/main/MODULES.md>`__
records exact source selection; the committed root and nested Git trees bind
those revisions. The
`public bootstrap manifest <https://github.com/ZSG-Studios/EnhancedGodotProject/blob/main/egp-tools/public-dependencies.json>`__
identifies the pinned source checkouts.

* ``egp-engine/`` owns native engine, editor and matching managed SDK source.
* ``egp-gde/`` owns addon integrations and ``egp-gde/godot-cpp/`` native bindings.
* ``egp-tools/`` owns shared xmake adapters, validation and packaging tools.
* ``egp-project/`` owns the integration consumer; ``egp-validation/`` owns fixtures.
* ``egp-docs/`` and ``egp-website/`` own documentation and website source.
* ``.egp-data/`` holds generated builds, dependency caches, logs and scratch consumers.

Vendor source and integration
-----------------------------

First-party builds use xmake. Pinned third-party sources retain their own
backend build files behind the dependency adapters. Product ``.csproj``,
``.props``, ``.targets`` and package manifests remain required .NET metadata.
Follow the root
`dependency guide <https://github.com/ZSG-Studios/EnhancedGodotProject/blob/main/DEPENDENCIES.md>`__
for current source/package pins, licensing and redistribution boundaries.
Do not upgrade dependencies or redistribute private vendor payloads merely
because they are available in a development checkout.

Native addons, matching managed wrappers and the engine bundle require physical
producer receipts. Build and runtime results qualify named source/configuration
cohorts, not arbitrary artifacts with similar names. See :doc:`getting_started`
for entrypoints and platform routing. GitHub Actions remain intentionally
disabled; source publication does not deploy the website or activate a runtime
in a downstream game.

Scope of the upstream manual
----------------------------

The rest of this manual is upstream Godot documentation. Use it for retained
Godot APIs such as the scene tree, resources, C# and Forward+ rendering.
Upstream migration chapters describe upstream compatibility; they do not promise
EGP platform or feature support. The current EGP build omits GDScript, OpenGL,
Android, iOS, web exports and Godot's built-in networking modules. Networking
uses the installed LiteNet bridge.

The xmake migration covers the existing engine/SDK/addon profile. A future
built-in-module/ECS/scene architecture requires its own implementation and
qualification; changing the build entrypoint does not implement that design.

See the `official Godot manual <https://docs.godotengine.org/>`__ for upstream
versions and platform support.
