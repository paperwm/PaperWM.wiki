You might have reached this page by clicking on a warning notification like **"Running on unsupported version of gnome shell"**. This notification appears because the GNOME Shell version you are running is not officially supported by the branch/commit of PaperWM you have checked out locally.

You should not see this notification on a fresh install of PaperWM because the version compatibility should be checked during installation. However, if you later update PaperWM or GNOME, it is possible you will encounter this notification.

### Approaches to resolve the warning

In case there are no further error notifications from PaperWM, you can likely ignore the warning. However it is possible that some of the functionality of PaperWM does not work correctly. If you are running the latest GNOME Shell, please also report any bugs you find. We will update PaperWM with new GNOME Shell versions if we are confident that PaperWM properly works on it (and have resolved most major bugs).

However, if you also get error notifications, it likely means that PaperWM can't run on the version of GNOME you have installed. In this case you can probably update (i.e. `git pull`/`git checkout`) PaperWM to a branch that supports your GNOME Shell version. See the [README](https://github.com/paperwm/PaperWM#installation) for a list of which branch of PaperWM supports which GNOME Shell version. The `develop` branch only supports the latest Gnome Shell version(s).
