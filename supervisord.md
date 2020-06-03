### supervisor.conf
```
[supervisord]

[supervisorctl]

[program:<specify-a-process-name>]
command=<command-to-a-foreground-process>
directory=<launch-dir>
autostart=true
autorestart=true
startretries=100

[unix_http_server]
file=/tmp/supervisord/supervisor.sock
chmod=0700

[rpcinterface:supervisor]
supervisor.rpcinterface_factory = supervisor.rpcinterface:make_main_rpcinterface

[supervisorctl]
serverurl=unix:///tmp/supervisord/supervisor.sock
```

### Start script
```
#!/usr/bin/env bash

TOOLS_ENV_DIR=/tmp/tools/tools-venv
SUPERVISORD_EXE=/tmp/tools/tools-venv/bin/supervisord
SUPERVISOR_LAUNCH_DIR=/tmp/supervisord

source "$TOOLS_ENV_DIR/bin/activate"
cd $SUPERVISOR_LAUNCH_DIR
$SUPERVISORD_EXE -c <path-to-conf-file>
```

```
# Launch supervisorctl
source bin/activate
bin/supervisorctl -c <path-to-conf-file>
```