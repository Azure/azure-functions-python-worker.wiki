Functions lets the Python worker use shared memory to improve throughput. When the function app is hitting bottlenecks, shared memory can be enabled by setting `FUNCTIONS_WORKER_SHARED_MEMORY_DATA_TRANSFER_ENABLED` to `1` in [application settings](https://docs.microsoft.com/en-us/azure/azure-functions/functions-app-settings#functions_worker_shared_memory_data_transfer_enabled) and `DOCKER_SHM_SIZE` to `268435456` (which is equivalent to 256MB). This is available in Premium subscriptions.

### Architecture

By default, the data used between functions host and Python worker is transferred through GRPC channel. However, as the data size increases, the GRPC channels become a bottleneck.

### Diagrams

Existing design
![Existing design](https://microsoft-my.sharepoint.com/:i:/p/shbatr/EcOxzjAzMCBOq4wyACxpkbgB5dms7Yd4kuaGHFB-bmP-Ng?e=qP5YJq)

Shared memory design
![Shared memory design](https://microsoft-my.sharepoint.com/:i:/p/shbatr/EaNuvbiDrq9BshA5gzOTAqMBhCXHlhI3vV-kpIFrLirkbw?e=0J1gW8)