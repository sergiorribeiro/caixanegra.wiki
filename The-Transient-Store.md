The transient store is a class interface that is used by **caixanegra** in order to perform the necessary data transports to feed the flow designer from your application and vice-versa.  

```ruby
module Caixanegra
  class TransientStore
    def get(uid)
      # override this to get a flow definition from somewhere
    end

    def hold(uid, definition: {})
      # override this to hold a flow definition somewhere
    end

    def new_uid
      # override this to instruct caixanegra how to calculate the next flow uid
    end
  end
end
```

Let's say you're using Redis. Here's one implementation suggestion:

```ruby
class RedisAsTransientStore < Caixanegra::TransientStore
  def initialize
    @redis = Redis.new
  end

  def get(uid)
    JSON.parse(@redis.hget(:caixanegra, uid) || "{}")
  end

  def hold(uid, definition: {})
    @redis.multi do |pipeline|
      pipeline.hset(:caixanegra, uid, JSON.dump(definition))
      pipeline.expire(:caixanegra, 1.hour)
    end
  end

  def new_uid
    SecureRandom.uuid.gsub('-', '')
  end
end
```

With this example, **caixanegra manager** will store all the necessary transient data on Redis.  
Saving the flow on the designer will update the transient store. Your application must use the **caixanegra manager** to retrieve the last flow definition from the transient store and save it on persistent storage. 