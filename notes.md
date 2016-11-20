    read -s -p "Enter Password: " mypassword
    echo $mypassword

    docker run --log-driver=syslog --log-opt syslog-address=tcp://192.168.0.42:123
    https://docs.docker.com/engine/admin/logging/overview/
    https://docs.docker.com/engine/admin/logging/overview/#/gelf-options

    ip a
    traceroute 8.8.8.8