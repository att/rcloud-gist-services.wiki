# Overview

The service maintains the following runtime caches:

| *Cache name* | *Description* |
| ------------ | ------------- |
| gists | holds responses returned by `/gists/{gistid}` and `/{gistId}/{commitId}` `GET` endpoints |
| comments | holds responses returned by `/gists/{gistId}/comments` and `/gists/{gistId}/comments/{commentId}` `GET` endpoints |
| commentstore | cache for a comment store |
| metadatastore | cache for a metadata store |
| historystore | caches commits extracted from gist (git) repository |
| filecontentcache | caches content of files stored in gist (git) repository |
| sessionkeys | caches authenticated session keys |


# Default Configuration

Default configuration of caches is located in [application.yml](/att/rcloud-gist-services/blob/master/rcloud-gist-service/src/main/resources/application.yml) and it looks like this:

```
caches:
  - 
    name: 'sessionkeys'
    evictionPolicy: LRU
    ttl: 60
    maxSize: 100
    maxIdleSeconds: 60
  - 
    name: 'gists'
    evictionPolicy: LRU
    ttl: 300
    maxSize: 200
    maxIdleSeconds: 300
  - 
    name: 'comments'
    evictionPolicy: LRU
    ttl: 300
    maxSize: 200
    maxIdleSeconds: 300
  - 
    name: 'commentstore'
    evictionPolicy: LRU
    ttl: 300
    maxSize: 200
    maxIdleSeconds: 300
  - 
    name: 'metadatatore'
    evictionPolicy: LRU
    ttl: 300
    maxSize: 200
    maxIdleSeconds: 300
  - 
    name: 'historystore'
    evictionPolicy: LRU
    ttl: 300
    maxSize: 200
    maxIdleSeconds: 300
  - 
    name: 'filecontentcache'
    evictionPolicy: LRU
    ttl: 300
    maxSize: 200
    maxIdleSeconds: 300    
    
```

## Cache Properties

Each cache has the following properties:
| Property | Description | Accepted Values |
| -------- | ----------- | ------ |
| evictionPolicy | which entries should be deleted if eviction of elements is requested | NONE (no eviction), LRU (Least Recently Used), LFU (Least Frequently Used) |
| ttl | (time to live) Maximum number of seconds for each entry to stay in the cache. Entries that are older than `ttl` value and not updated for `ttl` will get automatically evicted | Integer between 0 and Integer.MAX_VALUE. Zero means infinite. |
| maxSize | Maximum number of elements in the cache. When `maxSize` is reached, elements are evicted using the `evictionPolicy` | Integer between 0 and Integer.MAX_VALUE. Zero means Integer.MAX_VALUE. |
| maxIdleSeconds | Maximum number of seconds for each entry to stay idle in the map. Entries that are not touched (idle) for more than the specified amount of time will get evicted | Integer between 0 and Integer.MAX_VALUE. Zero means infinite. |

# Configuration
To change the cache configuration add the `caches` element to `/opt/rcloud-gist-service/application.yml` with all caches configurations, and modify properties of the caches that you wish to override.

> Note - you need to include all caches configuration, even if you just want to change settings of a single element. If not, the changes won't take an effect.

## Example

To change default settings of `filecontentcache`, so `maxIdleSeconds` and `ttl` is `300000` seconds, add the following section to `/opt/rcloud-gist-service/application.yml` file:

```
caches:
  - 
    name: 'sessionkeys'
    evictionPolicy: LRU
    ttl: 60
    maxSize: 100
    maxIdleSeconds: 60
  - 
    name: 'gists'
    evictionPolicy: LRU
    ttl: 300
    maxSize: 200
    maxIdleSeconds: 300
  - 
    name: 'comments'
    evictionPolicy: LRU
    ttl: 300
    maxSize: 200
    maxIdleSeconds: 300
  - 
    name: 'commentstore'
    evictionPolicy: LRU
    ttl: 300
    maxSize: 200
    maxIdleSeconds: 300
  - 
    name: 'metadatatore'
    evictionPolicy: LRU
    ttl: 300
    maxSize: 200
    maxIdleSeconds: 300
  - 
    name: 'historystore'
    evictionPolicy: LRU
    ttl: 300
    maxSize: 200
    maxIdleSeconds: 300
  - 
    name: 'filecontentcache'
    evictionPolicy: LFU
    ttl: 30000
    maxSize: 2000
    maxIdleSeconds: 30000
```

> You need to restart the service for the changes to take an effect.