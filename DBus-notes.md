> ### **What is D-Bus?**
> D-Bus is a message bus system, a simple way for applications to talk to one another.
> In addition to interprocess communication, D-Bus helps coordinate process lifecycle;
> it makes it simple and reliable to code a "single instance" application or daemon,
> and to launch applications and daemons on demand when their services are needed.  
- http://www.freedesktop.org/wiki/Software/dbus/

### KDocker script  
/usr/bin/kdocker   ( 0.001 [KLOC](http://en.wikipedia.org/wiki/Source_lines_of_code) ;)  

Invoking a method from the console will try to start the daemon unless running already:

    dbus-send --dest=com.kdocker                     \  
                    /com/kdocker/sample/object/name  \  
                     com.kdocker.ExampleMethod

### KDocker daemon  
/usr/share/kdocker/kdocker-daemon  (does everything)  

Suffixes of "d" and "-daemon" are common;  
&nbsp;&nbsp;"kdocker-daemon" used so it's easy to globally search & replace, if required.

### Daemon activate on-demand  
/usr/share/dbus-1/services/kdocker-daemon.service  
Can be overridden from [ $HOME/.local/share/dbus-1/services/kdocker-daemon.service ]  
Created by qmake:

    [D-BUS Service]
    Name=com.kdocker
    Exec=/usr/share/kdocker/kdocker-daemon  


### Introspection  
> D-Bus objects may support the interface org.freedesktop.DBus.Introspectable.
> This interface has one method Introspect which takes no arguments and returns an XML string.
> The XML string describes the interfaces, methods, and signals of the object.  

com.kdocker.xml  
    [qdbusxml2cpp](http://doc.qt.io/qt-5/qdbusxml2cpp.html) com.kdocker.xml -a com_kdocker_adaptor.cpp  
    qdbusxml2cpp com.kdocker.xml -p com_kdocker_proxy.cpp

### ToDo:
appdata.xml  (+ADD+: also provides kdocker-daemon binary)  

**Further information**:  
http://lists.freedesktop.org/archives/xdg/2013-June/012828.html  
https://techbase.kde.org/Development/Tutorials/D-Bus/Creating_Interfaces
