General D-Bus debug tools such as d-feet or bustle can be used to debug the portal D-Bus apis.

Several of the portals use the flatpak permission store to make their data persistent. There is a simple
[permission-viewer](https://github.com/matthiasclasen/permission-viewer) tool that can be used to inspect and, to some extent, modify the permission store.

The format of the permission store tables is described [here](../The-Permission-Store)