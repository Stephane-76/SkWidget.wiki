Welcome to the SkWidget wiki!
# SkWidget

SkWidget is a C++ widget library. It paints the whole interface with Skia, so a button, a tree, a menu, or a page looks and behaves the same way on macOS, Windows, Linux, and in the browser through WebAssembly.

The interface is an XML file styled like CSS. SkDesigner edits that file visually. SkExample shows the widgets the library already covers.

The code is on GitHub: https://github.com/Stephane-76/SkWidget

## Contributors

The project is looking for contributors. Skia, C++, widgets, layout, and WebAssembly are the areas where help is most useful.

A contribution can be any of the following:

- A new widget, or a fix to one that already exists: painting, layout, properties, and the XML tag must stay in agreement with the widget factory.
- SkDesigner, so that a save writes the same file the application reads back.
- A screen or a sample in SkExample.
- The desktop build (macOS, Windows, Linux) or the WebAssembly build.
- Documentation: how to load the XML, find a widget, and connect its signals. The current guide is `doc/cpp.md`.
- A bug report with the platform, the Skia commit, and the XML that shows the problem.

Skia is not in the repository. The build expects it in `third-party/skia`, at commit `3a8e3ab9939d532ba50cab7a91d145e767e193dd`. See the README for the build commands.

Open an issue before a large change, then send a pull request. The license is MIT.