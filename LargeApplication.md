# Locating yourself in a large application

Locating yourself in a large multi-DLL set of applications requires some discipline, consistency, and naming conventions. This page describes the convention used for the RES application collection. You can see some examples of the Browse/Form pairs in the [**RES International**](https://github.com/RobertArtigas/RES_Docs/wiki/International) and [**RES Location**](https://github.com/RobertArtigas/RES_Docs/wiki/Location) screen capture pages.

All procedures that have a window (browse, form, process, report) have a naming convention based on the file name, file prefix and function of the window. This window name and font size is also added to the procedure description line. This ties the procedure to the window, and the template named **RYB Prototype Explorer** creates an include file that contains a listing that can be used for the prototypes in a LIB module but also contains lists for the imported, and local procedures. Since using the **Prototype Exporter** is used in all the applications, you will have an application source file map of the procedures and how they are used in each application that can be searched with a text editor. 

### L001:languages [example]



[Code](https://github.com/RobertArtigas/RYB) 
[Wiki](https://github.com/RobertArtigas/RYB/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)
