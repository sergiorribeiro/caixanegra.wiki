<p align="center"><img width="250" alt="image" src="https://user-images.githubusercontent.com/28826157/228679790-65ef4054-2268-4dd7-8da3-49b81cad1237.png"></p>

**caixanegra** is an unopinionated, flow oriented blackbox designer and executor to interface your service classes.

# Getting Started
**caixanegra** implements a self-contained flow designer and executor.  
To get started, the only thing you need is to point to your [transient store](https://github.com/sergiorribeiro/caixanegra/wiki/The-Transient-Store) implementation and point out which classes on your codebase should represent units.

First, mount the engine. Add the line below to `routes.rb` file:

```ruby
mount Caixanegra::Engine, at: "/caixanegra", as: :caixanegra
```

Then, let's create a `caixanegra.rb` initializer (or any name you prefer)

```ruby
Caixanegra.setup do |config|
  config.units = [
    Caixanegra::Units::AwesomeUnit,
    Some::Other::Namespace::AnotherAwesomeUnit,
    Caixanegra::Units::SuperUnit,
  ]
  config.transient_store = GreatTransientStore.new
end
```

With the designer configured, you can use `Caixanegra::Manager` to handle the previously stored definition (or an empty one).  
This will give you the UID that **caixanegra** designer will understand, using transient store.  

```ruby
my_flow = somewhere.get_flow # get from your own persistence or transport solution
uid = Caixanegra::Manager.handler(my_flow || {})
```

You can then safely navigate to the designer.

```ruby
link_to "Some flow", "/caixanegra/design/#{@uid}?unit_scope=optional_scope,another_optional_scope", target: :_blank
```

Saved changes will update the flow definition through the transient store, and you must then persist them. You can get the flow definition for any specified **caixanegra** handled UID, given that the transient store is able to correctly sort them out:

```ruby
updated_flow = Caixanegra::Manager.get(my_uid)
persist_flow(updated_flow) # your own persistence or transport solution. It's a JSON
```
