SN Daemon commands
---------

--service-node                        
  
Run as a Arqma Network Service Node, options 'service-node-public-ip' and 'storage-server-port' must be set

--sn-ip arg

Public IP address on which this service node's services (such as the Arqma storage server) are accessible. This IP address will be advertised to the network via the service node uptime proofs. Required if operating as a service node.
  
--ss-port arg (=0)

The port on which this service node's storage server is accessible. A listening storage server is required for service nodes.

--store-quorum-history arg (=0)

Store the Service Node Quorum history for the last N blocks. Specify the number of blocks or 1 to store the entire history.

Arqma Storage
---------

Options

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


Example:

./arqma-storage xxx.xxx.xxx.xxx 19996 --arqmad-rpc-port 19994

Minimum arqma daemon
 
./arqmad --rpc-bind-ip xxx.xxx.xxx.xxx --rpc-bind-port 19994 --p2p-bind-port 19993 --service-node --sn-ip xxx.xxx.xxx.xxx --ss-port 19996


