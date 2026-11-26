# InstanceReplicator

Replica of standard Instance replication, with the ability to filter changes before
 they cross the server-client boundary.  Filtered changes will not be transmitted,
 and should a descendant be created and filtered, its changes will not be transmitted.

Instances to be replicated must be in a non-replication zone for standard Instance
 replication, such as `ServerStorage` or `ServerScriptService`.