Here's an upstart script for gcp.

Assuming the following:

1. System user/group "gcp" exists
2. gcp-cups-connector is located at /usr/local/bin/gcp-cups-connector
3. gcp user has execute rights to /usr/local/bin/gcp-cups-connector
4. cups-connector.config.json is located at /etc/gcp_cups_connector/cups-connector.config.json
5. gcp user has read rights to /etc/gcp_cups_connector/cups-connector.config.json

Create upstart script (from: https://github.com/fhd/init-script-template/blob/master/template by https://github.com/loisaidasam)

    vim /etc/init.d/gcp

 

    #!/bin/sh
    ### BEGIN INIT INFO
    # Provides:          gcp
    # Required-Start:    $local_fs $remote_fs $network $syslog $named
    # Required-Stop:     $local_fs $remote_fs $network $syslog $named
    # Default-Start:     2 3 4 5
    # Default-Stop:      0 1 6
    # X-Interactive:     true
    # Short-Description: Start/stop Google Cloud Print CUPS Connector - "https://github.com/google/cups-    connector/wiki/Systemd"
    ### END INIT INFO
 
    cmd="/usr/local/bin/gcp-cups-connector -config-filename /etc/gcp_cups_connector/cups-connector.config.json"
    user="gcp"
 
    name=`basename $0`
    pid_file="/var/run/$name.pid"
    stdout_log="/var/log/$name.log"
    stderr_log="/var/log/$name.err"

    get_pid() {
        cat "$pid_file"
    }
 
    is_running() {
        [ -f "$pid_file" ] && ps `get_pid` > /dev/null 2>&1
    }
 
    case "$1" in
        start)
        if is_running; then
            echo "Already started"
        else
            echo "Starting $name"
            if [ -z "$user" ]; then
                sudo $cmd >> "$stdout_log" 2>> "$stderr_log" &
            else
                sudo -u "$user" $cmd >> "$stdout_log" 2>> "$stderr_log" &
            fi
            echo $! > "$pid_file"
            if ! is_running; then
                echo "Unable to start, see $stdout_log and $stderr_log"
                exit 1
            fi
        fi
        ;;
        stop)
        if is_running; then
            echo -n "Stopping $name.."
            kill `get_pid`
            for i in {1..10}
            do
                if ! is_running; then
                    break
                fi
 
                echo -n "."
                sleep 1
            done
            echo
 
            if is_running; then
                echo "Not stopped; may still be shutting down or shutdown may have failed"
                exit 1
            else
                echo "Stopped"
                if [ -f "$pid_file" ]; then
                    rm "$pid_file"
                fi
            fi
        else
            echo "Not running"
        fi
        ;;
        restart)
        $0 stop
        if is_running; then
            echo "Unable to stop, will not attempt to start"
            exit 1
        fi
        $0 start
        ;;
        status)
        if is_running; then
            echo "Running"
        else
            echo "Stopped"
            exit 1
        fi
        ;;
        *)
        echo "Usage: $0 {start|stop|restart|status}"
        exit 1
        ;;
    esac
 
    exit

Change file permissions

    chmod 755 /etc/init.d/gcp

To start Google Cloud Print CUPS Connector service

    /etc/init.d/gcp start

To check the status of the Google Cloud Print CUPS Connector service

    /etc/init.d/gcp status