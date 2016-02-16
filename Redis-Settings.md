Redis database is mandatory for mithqtt. Client's session state, subscriptions, in-flight messages and etc are persisted in redis. Both mithqtt broker and mithqtt http interface requires redis database. Redis version 2.8.x, 3.0.x are supported at the moment.

##### Redis Standalone Setup
[Install](http://redis.io/download) and [config](http://redis.io/topics/config) redis database as standalone server. Standalone means there will be no fail-over, if your redis server goes offline new incoming messages will be dropped, if your redis server is broken data maybe lost. So standalone setup is not recommended for production enviroment.

Mithqtt broker and http interface use **redis.properties** to config redis database. For the standalone setup, you need config settings below:

The implementation class name should be RedisSyncSingleStorage.

    # Storage implementation (full qualified class name)
    storage.sync.class = com.github.longkerdandy.mithqtt.storage.redis.sync.RedisSyncSingleStorage

