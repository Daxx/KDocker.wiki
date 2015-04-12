/usr/bin/kdocker   (= shell script? - 0.001 [KLOC](http://en.wikipedia.org/wiki/Source_lines_of_code))  
/usr/lib/kdockerd  (daemon does everything)  

/usr/share/dbus-1/services/kdocker-daemon.service  
Can be overridden from [ $HOME/.local/share/dbus-1/services/kdocker-daemon.service ]

    [D-BUS Service]
    Name=com.kdocker
    Exec=/usr/bin/kdockerd  

Invoking a method from the console will try to start the daemon unless running already:

    dbus-send --dest=com.kdocker                     \  
                    /com/kdocker/sample/object/name  \  
                     com.kdocker.ExampleMethod

