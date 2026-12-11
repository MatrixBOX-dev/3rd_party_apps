This is a curated collection of 3rd party apps for MatrixBOX.
The apps are not associated with the official software.
Be sure to review the code before installation.

## How an app gets on this list

Each app has a folder here with one small file, `__init__.py`. It only says
where the app's real code is (`_RAW`, `_API`, `_PREFIX`); the board downloads
the code from the author's own repository when someone installs the app. So
the author decides what is installed, and can change it at any time.

## Rules for apps on this list

An app must:

1. **Leave on a long press of the button.** Holding the button must always
   end the app (`check_if_button_pressed()` returns 2, then set
   `load_settings.app_running = False`), also while it waits for WiFi or data.
2. **Use only paths inside its own folder** (relative paths such as
   `"settings.json"`), never the folder's full path. The system decides where
   an app's folder is, and that can change between system versions.
3. **Write only inside its own folder.** It does not change the system
   (`/lib`, `main.py`, `settings.txt`) or another app's files.
4. **Have a name of its own**: lower case, one word, not the name of a Python
   module or of an official app, and not `apps`, `fonts` or `lib`.
5. **Have a version file** in its folder (`v0.1`, `v1.2`, ...) with a
   `"description"` and the changes of each version, so the Apps page can show
   them. If it needs a certain system version or shared fonts, it says so
   there (`"system": "1.020"`, `"fonts": ["compact"]`).
6. **Work on the board sizes it says it supports**, and say which those are
   in its description if it is not all of XS, X, XL and 2X.
7. **Say what it sends and where**: any server it calls other than the
   source of its data, and anything it stores about the user.

An app should also follow the
[app design guide](https://github.com/MatrixBOX-dev/matrixbox/blob/main/docs/app-design.md)
for the LED display and its web page. It uses its own name and logo, not the
MatrixBOX logo.

An app that breaks rules 1 to 3 is taken off the list.
