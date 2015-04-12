/usr/share/dbus-1/services/kdocker-daemon.service  
Can be overridden from [ $HOME/.local/share/dbus-1/services/kdocker-daemon.service ]

    [D-BUS Service]
    Name=com.kdocker
    Exec=/usr/bin/kdockerd  

    dbus-send --dest=com.kdocker  /com/kdocker/sample/object/name  com.kdocker.ExampleMethod
