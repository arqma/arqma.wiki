### ⚙️ Options

| Argument              | Description |
|-----------------------|-------------|
| `--data-dir arg`        | Path to persistent data (defaults to `~/.arqma/storage`) |
| `--config-file arg`     | Path to custom config file (defaults to `storage-server.conf` inside `--data-dir`) |
| `--log-level arg`       | Log verbosity level, see Log Levels below for accepted values |
| `--arqmad-rpc-ip arg`   | RPC IP on which the local Arqma daemon is listening (commonly `localhost`) |
| `--arqmad-rpc-port arg` | RPC port on which the local Arqma daemon is listening |
| `--stagenet`            | Start storage server in stagenet mode |
| `--force-start`         | Ignore the initialisation ready check |
| `-v, --version`         | Print the version of this binary |
| `--help`                | Shows this help message |


## Example:

./arqma-storage xxx.xxx.xxx.xxx 19996 --arqmad-rpc-port 19994

## Minimum arqma daemon
 
./arqmad --service-node --sn-ip xxx.xxx.xxx.xxx --ss-port 19996

