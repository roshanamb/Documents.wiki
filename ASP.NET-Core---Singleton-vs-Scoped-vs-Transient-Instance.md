# Why we require
The lifetime of the service depends on when the dependency is instantiated and how long it lives. The DI Container has to decide whether to return a new object of the service or consume an existing instance. The lifetime of the Service depends on how we instantiate the dependency. We define the lifetime when we register the service.

# Methods define lifetime of services
* **AddTransient** - Transient lifetime services are created each time they are requested. This lifetime works best for lightweight, stateless services.
* **AddScoped**    - Scoped lifetime services are created once per request within the scope of a given http request but a new instance across different http requests. It is equivalent to a singleton in the current scope. 
* **AddSingleton** - Singleton lifetime services are created the first time they are requested and then every subsequent request will use the same instance.

>     services.AddScoped<IAuthService,AuthService>();
>     services.AddTransient<ICronJobService,CronJobService>();
>     services.AddSingleton<ILoggingService, LoggingService>();

# Scoped
* we get the same instance within the scope of a given http request but a new instance across different http requests.
* In this service, with every HTTP request, we get a new instance. Same instance is provided for the entire scope of that request.
* This is a better option when you want to maintain a state within a request.
* It is recommended that DbContext and repositories that interact with DbContext should be wired up with a Scoped lifetime because a DbContext is obviously a stateful construct. So you'd not want to use a Singleton because you'd end up with all kinds of concurrency issues. 
* And since most repositories are called by controllers, it really makes sense to use a Scoped lifetime. It's conceivable that a DbContext could be invoked multiple times during a single action method as part of a transation.

# Transient
* A new instance is provided every time an instance is requested whether it is in the scope of same http request or across different http requests.
* This is a good approach for the multithreading approach because both objects are independent of one another.
* The instance is created every time they will use more memory and resources and can have a negative impact on performance
* Utilize for the lightweight service with little or no state.

# Singleton
* An instance is created, when service is first requested and that single instance will be used by all subsequent http request in application.
* Only one service instance was created throughout the lifetime. Reuse the same instance in future, wherever the service is required
* Since it's a single lifetime service creation, memory leaks in these services will build up over time.
* Also, it has memory efficient as they are created once reused everywhere.

# When to use which Service
* Singleton : can use this for logging service, feature flag(to on and off module while deployment), and email service
* Scoped    : This is a better option when you want to maintain a state within a request.
* Transient : Use for the lightweight service with little or no state. Classes used for some computational work which require memory for minimum time

![image](https://github.com/roshanamb/Documents/assets/11040128/8a89d65b-2ad1-462d-b5f9-5498e03b9fb8)

# Summary
Like others have said, performance should not make your decision here: performance will not be dramatically impacted either way. What should be your consideration is dependencies, both managed and unmanaged. Singletons are best when you're utilizing limited resources, like sockets and connections. If you end up having to create a new socket every time the service is injected (transient), then you'll quickly run out of sockets and then performance really will be impacted.

Transient scope is better when resource usage is temporary and of minimal impact. If you're only doing computation, for instance, that can be transient scoped because you're not exhausting anything by having multiple copies.

You also want to use singleton scope when state matters. If something needs to persist past one particular operation, then transient won't work, because you'll have no state, because it will essentially start over each time it's injected. For example, if you were trying to coordinate a concurrent queue, using semaphores for locks, then you'd definitely want a singleton scoped service. If state doesn't matter, then transient is probably the better scope.

Finally, you must look at other services your service has a dependency on. If you need access to scoped services (such as things that are request-scoped), then a singleton is a bad fit. While you can possibly use a service-locator pattern to access the scoped services, that's a faux pas, and not recommended. Basically, if your service uses anything but other singleton services, it should likely be scoped or transient instead.

Long and short, use a transient scope unless you have a good, explicit reason to make it a singleton. That would be reasons like mentioned above: maintaining state, utilizing limited resources efficiently, etc. If the service will work in a transient scope, and there's no good reason to do otherwise, use transient scope.

