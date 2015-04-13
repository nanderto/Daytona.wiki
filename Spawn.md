Spawn has been added to allow for the creation of an actor, with out the virtual Actor framework. its easy to use and inspired by the Erlang and AKKA.NET implementations. As with all things we need a NetMQContext object, to handle the message passing, 

    using (var context = ContextCreate())
    {}

