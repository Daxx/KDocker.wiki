> ### **What is D-Bus?**
> D-Bus is a message bus system, a simple way for applications to talk to one another.
> In addition to interprocess communication, D-Bus helps coordinate process lifecycle;
> it makes it simple and reliable to code a "single instance" application or daemon,
> and to launch applications and daemons on demand when their services are needed.  
[http://www.freedesktop.org/wiki/Software/dbus/]

### KDocker shell script  
/usr/bin/kdocker   ( 0.001 [KLOC](http://en.wikipedia.org/wiki/Source_lines_of_code) ;)  

Invoking a method from the console will try to start the daemon unless running already:

1. 

        dbus-send  --print-reply=literal --dest=com.kdocker  /KDocker  com.kdocker.exec  string:"-v"

2. 

        qdbus  com.kdocker  /KDocker  exec  "-v"

3. 

        kdocker -v  

### KDocker daemon  
/usr/share/kdocker/kdocker-daemon  (does everything)  

Suffixes of "d" and "-daemon" are common;  
&nbsp;&nbsp;"kdocker-daemon" used so it's easy to globally search & replace, if required.

    $ qdbus com.kdocker /KDocker
    signal void com.kdocker.docking(uint appWindowId)
    signal void com.kdocker.undocking(uint appWindowId)  
    method QString com.kdocker.exec(QString argv)  
    signal void org.freedesktop.DBus.Properties.PropertiesChanged(QString interface_name, QVariantMap changed_properties, QStringList invalidated_properties)  
    method QDBusVariant org.freedesktop.DBus.Properties.Get(QString interface_name, QString property_name)  
    method QVariantMap org.freedesktop.DBus.Properties.GetAll(QString interface_name)  
    method void org.freedesktop.DBus.Properties.Set(QString interface_name, QString property_name, QDBusVariant value)  
    method QString org.freedesktop.DBus.Introspectable.Introspect()  
    method QString org.freedesktop.DBus.Peer.GetMachineId()  
    method void org.freedesktop.DBus.Peer.Ping()  

### Daemon activation-on-demand  
Service file location: /usr/share/dbus-1/services/kdocker-daemon.service  
Can be overridden from [ $HOME/.local/share/dbus-1/services/kdocker-daemon.service ]  
Created by qmake:

    [D-BUS Service]
    Name=com.kdocker
    Exec=/usr/share/kdocker/kdocker-daemon  

An official way to start the service, manually (if necessary):  

    dbus-send --session --print-reply --dest=org.freedesktop.DBus /org/freedesktop/DBus org.freedesktop.DBus.StartServiceByName string:com.kdocker uint32:0

[D-Bus activation from desktop files](http://lists.freedesktop.org/archives/xdg/2013-June/012828.html)  
[D-Bus Activation](http://standards.freedesktop.org/desktop-entry-spec/latest/ar01s07.html) (TODO: .desktop ?)  
http://dbus.freedesktop.org/doc/system-activation.txt  

### Build / Install

Oh dear! Makefiles.  
Normally, compile to a build directory and run from there but d-bus activation requires the .service file to be in either /usr.. or $HOME.. which, logically, would be available only after a full install.  
Moreover, the /usr..service file must Exec=INSTALL_PATH whereas $HOME..service must Exec=BUILD_PATH, so the .service files differ by location and content.  
Once installed to $HOME.. (which overrides /usr..), it would be impertinent to assume that the .service file belongs to us, therefore difficult to delete.  
It might be wiser to detect whether the .service file exists from the kdocker client, otherwise suggest starting it manually - or just recommend to install, first.  Then: How to test a new version without overwriting a live .service file which points to another version in use?  
- Version the service name?  com.kdocker.v5-0  
- Just hope that self-builders read the INSTALL file. 
- make local-service; make local-service-clean  (available but only suggested)

### Introspection  
> D-Bus objects may support the interface org.freedesktop.DBus.Introspectable.
> This interface has one method Introspect which takes no arguments and returns an XML string.
> The XML string describes the interfaces, methods, and signals of the object.  

com.kdocker.xml  
    qmake calls this utility via 
    [qdbusxml2cpp](http://doc.qt.io/qt-5/qdbusxml2cpp.html) com.kdocker.xml -a com_kdocker_adaptor.cpp  
    qdbusxml2cpp com.kdocker.xml -p com_kdocker_proxy.cpp

https://techbase.kde.org/Development/Tutorials/D-Bus/Creating_Interfaces  
https://techbase.kde.org/Development/Tutorials/D-Bus/Accessing_Interfaces#Using_QDBusInterface  
[](https://techbase.kde.org/Development/Tutorials/D-Bus/Accessing_Interfaces#Using_QDBusInterface)  

### ToDo:
appdata.xml  (+ADD+: also provides kdocker-daemon binary)  

### **Further information**:  
[KDBUS To Be Included In The Linux 4.1 Kernel](http://www.phoronix.com/scan.php?page=news_item&px=KDBUS-For-Linux-4.1) (13 April 2015) 
