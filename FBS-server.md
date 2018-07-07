FBS (aka Font-Bitmap server), is a server in Symbian, for handling bitmap and fonts. You can create bitmap, destroy bitmap and load typeface font as bitmap.

- Fonts
    * Fonts are usually store in Z:\\Resource\\fonts. Apps which have font requested to install font through the server. The server will write the config, which contains all the path to all the fonts. (I do not know the file right now).
    * This is not also confirm, but font are loaded as bitmap and store in the FBS shared chunk.