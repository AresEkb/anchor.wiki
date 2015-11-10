Full guide is available in Russian:

http://habrahabr.ru/company/cit/blog/266433/

http://habrahabr.ru/company/cit/blog/267335/


Here is a short guide...

1) Download, unpack and run [Eclipse Modeling Tools](https://eclipse.org/downloads/)

2) Install Sirius into Eclipse:

Select Help -> Install New Software...

Click "Add..." button and specify location http://download.eclipse.org/sirius/updates/releases/3.0.0/mars

You can specify a more recent version. The list of update sites is available [here](https://wiki.eclipse.org/Sirius/Update_Sites).

Install at least this packages:

![](https://habrastorage.org/files/200/e0f/5cf/200e0f5cf28d45dd8542f9d282e60f45.png)

3) Clone or download Anchor projects from this repository

4) Import the projects into Eclipse (File -> Import... -> General -> Existing Projects into Workspace)

5) Run second instance of Eclipse

Open Java Perspective (Window -> Perspective -> Open Perspective).

Run -> Run Configurations...

![](https://habrastorage.org/files/787/0fc/bd5/7870fcbd5a904634b4c665323ecdcafb.png)

6) Import anchor.tests project into second Eclipse instance

7) Open Sirius Perspective (Window -> Perspective -> Open Perspective)

8) Try to open Performance.anchor file:

![](https://habrastorage.org/files/6a3/250/76f/6a325076f3bb43428da3517e459048f3.png)

9) Double click Performance.aird file, find diagram in "Representations..." subfolfer and open it:

![](https://habrastorage.org/files/fe2/63d/2a5/fe263d2a56534700a162d07518b7a308.png)


# How to create Eclipse plugin

If you don't want to run second instance of Eclipse each time, you can export the projects as jar-files

File -> Export… -> Deployable plugin-ins and fragments

![](https://habrastorage.org/files/3ab/d0e/401/3abd0e401e324747bb2ab7731b0b0602.png)

You can either select "Install into host. Repository". As result Anchor-plugin will be deployed into current workspace.

Alternatively you can export jar-files into some folder and then manually copy them into $ECLIPSE_HOME/dropins folder.