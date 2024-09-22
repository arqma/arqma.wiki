SN Daemon commands

------------------

--service-node                        
  
Run as a Arqma Network Service Node, options 'service-node-public-ip' and 'storage-server-port' must be set

--service-node-public-ip arg          

Public IP address on which this service node's services (such as the Arqma storage server) are accessible. This IP address will be advertised to the network via the service node uptime proofs. Required if operating as a service node.

--storage-server-port arg (=0)

The port on which this service node's storage server is accessible. A listening storage server is required for service nodes.

--store-quorum-history arg (=0)

Store the Service Node Quorum history for the last N blocks. Specify the number of blocks or 1 to store the entire history.
