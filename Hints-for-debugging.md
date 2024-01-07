# Looking Glass

In Gnome the Looking Glass can be opened with `Alt`+`F2` and typing `lg` and `ENTER`.

## Getting PaperWMs internal state

In Gnome 45 you can get to PaperWMs internal state using:

```js
PaperWM = await import("file://" + global.userdatadir + "/extensions/paperwm@paperwm.github.com/imports.js")
```

From there you have access to most other modules. You can also import other files if necessary.

In Gnome 44 and older you have to use:

```js
PaperWM = Main.extensionManager.lookup("paperwm@paperwm.github.com").imports
```

The available modules are slightly different. Prior to Gnome 45 we did not have an `imports.js` module. The `.imports` refers to the importer which has all files in the PaperWM directory available.