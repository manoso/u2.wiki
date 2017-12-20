Before starting, please be aware that u2 requires your Umbraco contents to be structured in a certain way. That is every site managed by the Umbraco instance needs to have its own single site root node. All contents for the same site need to be placed under the site root node. 

For example, the following diagram shows an Umbraco instance that manages 2 sites, Au and Nz. As we can see the there are 2 site root nodes created, Root AU and Root NZ. All contents for site Au should be under Root AU and all contents for site Nz should be under Root NZ.

Content<br/>
|<br/>
->Root AU (site Au)<br/>
|<br/>
---> Contents for site Au<br/>
|<br/>
->Root NZ (site Nz)<br/>
|<br/>
---> Contents for site Nz<br/>

Although u2 requires your contents to be structured in a certain way, it is NOT path-sensitive. This means you are free to move your contents within the same root nodes at any time and u2 can still retrieve them correctly.

Please follow the steps below on how to setup u2 in your project.

## 1. Install NuGet packages.

   To use u2, the following Nuget packages are required to be installed into your project,
   * u2.Core
   * u2.Caching
   * u2.Umbraco
   * u2.Fixture
   * u2.Umbraco.DataType (Optional)

   You may just install the u2.Fixture package, all other packages will be installed as dependencies except u2.Umbraco.DataType which is optional.

## 2. Set it up with you code.

   There are 2 different approaches to setup u2 in your code, IoC or stand-alone. Although stand-alone also works in an IoC environment, the IoC approach is the recommended way.

###    IoC

   Please follow the steps in this section if IoC is used throughout your project. We will use Ninject in our example.

   * Implement IUmbracoConfig.

```c#
    public interface IUmbracoConfig
    {
        string ExamineSearcher { get; }
    }
```
     This is to get the ExamineSearcher name you would like to use. You may choose to hardcode it in your implementation like the following or read it from a config file.

```c#
    public class UmbracoConfig : IUmbracoConfig
    {
        public string ExamineSearcher { get; } = "ExternalSearcher";
    }
```

   * Implement ICacheConfig.

```c#
    public interface ICacheConfig
    {
        int CacheInSeconds { get; }
    }
```
     Similar to IUmbracoConfig this is to get the default cache time in seconds. The following implementation hardcoded it.

```c#
    public class CacheConfig : ICacheConfig
    {
        public int CacheInSeconds { get; } = 600;
    }
```

   * Implement IMapBuild and create a placeholder class as the following:

```c#
    public class MapBuild : IMapBuild
    {
        public void Setup(IRegistry registry)
        {
            //register your mapping later on.
        }
    }
```

   * Implement ICacheBuild and create a placeholder class as the following:

```c#
    public class CacheBuild : ICacheBuild
    {
        public void Setup(ICacheRegistry registry)
        {
            // register your caching later on.
        }
    }
```

   * Implement IBinder as part of an IoC binding module that has access to the IoC container.

     The IBinder interface.

```c#
    public interface IBinder
    {
        void Add<TContract, TImplement>(bool isSingleton = false, Func<TImplement> func = null)
            where TContract : class
            where TImplement : TContract;

        T Get<T>() where T : class;

        string Host { get; }
    }
```

   The following example use Ninject as our IoC, we would need to implement IBinder in one of the NinjectModules.

```
using Ninject;
using Ninject.Extensions.Conventions;
using Ninject.Modules;
...
using u2.Core.Contract;
using u2.Fixture;
...

    public class WebModule : NinjectModule, IBinder
    {
        public override void Load()
        {
            // your normal Ninject binding here...

            // The Config method from BindConfig type will config the bindings properly for us
            new BindConfig(this).Config<Site, UmbracoConfig, CacheConfig, MapBuild, CacheBuild>();
        }

        public void Add<TContract, TImplement>(bool isSingleton = false, Func<TImplement> func = null)
            where TContract: class
            where TImplement: TContract
        {
            var binding = func == null
                ? Bind<TContract>().To<TImplement>()
                : Bind<TContract>().ToMethod(context => func());
            if (isSingleton)
                binding.InSingletonScope();
        }

        public T Get<T>() where T : class
        {
            return Kernel?.Get<T>();
        }

        public string Host => HttpContext.Current.Request.Url.Host;
    }
```

   * Implement IRoot as the following, you may either make your class name the same as the root content type alias in Umbraco or explicitly specify the alias in your custom mapping.

```c#
    public class Root : CmsModel, IRoot
    {
        public string CacheName { get; set; }
        public IEnumerable<string> Hosts { get; set; }

        ...//other properties
    }

```
   * Go to your Umbraco backoffice and add 2 textstring fields using "CacheName" and "Hosts" as aliases to the root content type. 


###    Stand-alone

   * Implement IUmbracoConfig.

```c#
    public interface IUmbracoConfig
    {
        string ExamineSearcher { get; }
    }
```
     to get the ExamineSearcher name you would like to use, like the following:

```c#
    public class UmbracoConfig : IUmbracoConfig
    {
        public string ExamineSearcher { get; } = "ExternalSearcher";
    }
```

   * Implement ICacheConfig.

```c#
    public interface ICacheConfig
    {
        int CacheInSeconds { get; }
    }
```
     to get the default cache time in seconds, like the following:

```c#
    public class CacheConfig : ICacheConfig
    {
        public int CacheInSeconds { get; } = 600;
    }
```

   * Implement IMapBuild and create a placeholder class as the following:

```c#
    public class MapBuild : IMapBuild
    {
        public void Setup(IRegistry registry)
        {
            //register your mapping later on.
        }
    }
```

   * Implement ICacheBuild and create a placeholder class as the following:

```c#
    public class CacheBuild : ICacheBuild
    {
        public void Setup(ICacheRegistry registry)
        {
            // register your caching later on
        }
    }
```

   * Add the following line of code to your Application_Start method to initialize the u2 context.

```c#
    public class WebApiApplication : UmbracoApplication
    {
        protected void Application_Start()
        {
            ...
            Context.Init<Site>(new CacheConfig(), new UmbracoConfig(), new MapBuild(), new ResolverCacheBuild());
        }
    }

```

   * Implement IRoot, you may either make your class name the same as the root content type alias in Umbraco or explicitly specify the alias in your custom mapping.

```c#
    public class Root : CmsModel, IRoot
    {
        public string CacheName { get; set; }
        public IEnumerable<string> Hosts { get; set; }

        ...//other properties
    }

```
   * Go to your Umbraco backoffice and add 2 textstring fields using "CacheName" and "Hosts" as aliases to the root content type. CacheName field value must be a string contains numbers and letters only without any whitespaces and has to be unique for each root. Hosts field value is a comma separated list of host names that any web request has will come to this root.

## 3. Register the mappings

   * Register your mappings inside the MapBuild.Setup method like the following code shows.

```c#
    public class MapBuild : IMapBuild
    {
        public void Setup(IRegistry registry)
        {
            registry.Register<Site>()
                .Map(root => root.Hosts, mapFunc: x => x.Split<string>());
            ...
        }
    }
```

## 4. Register caching - Optional

Objects mapped from CMS using u2 are cached automatically. However, you might want to cache data from other sources to link with your CMS objects, it can be done as the following code shows.

```c#
    public class CacheBuild : ICacheBuild
    {
        [Inject]
        public IDataProvider DataProvider { get; set; }

        public void Setup(ICacheRegistry registry)
        {
            registry.Add(DataProvider.Get<Products>);
            ...
        }
    }
```

## 5. Finally, use it

Same as how we set up u2, there are 2 approaches to use it in your code as well, IoC and Stand-aline context.

###     IoC

If an IoC is available in your project, use it to inject an ICache instance for you. Again we will use Ninject in our example.

```c#
    public class DataService
    {
        private readonly ICache _cache;

        public DataService(ICache cache)
        {
            _cache = cache;
        }
    }
```

As we can see from the above code, IoC will inject the ICache instance via the constructor. Then we can use the ICache instance to get CMS objects in our instance methods like the following.

```c#
    public class DataService
    {
        private readonly ICache _cache;

        public DataService(ICache cache)
        {
            _cache = cache;
        }

        // async version
        public async Task<IEnumerable<View>> GetViews()
        {
            return await _cache.FetchAsync<View>().ConfigureAwait(false);
        }

        //sync version
        public IEnumerable<View> GetViews()
        {
            return _cache.Fetch<View>();
        }
    }
``` 

###     Stand-alone Context

If IoC is not used throughout the project, you can use the static Context to access the ICache instance like the following.

```c#
    public class DataService
    {
        public async Task<IEnumerable<View>> GetViews()
        {
            return await Context.Cache.FetchAsync<View>().ConfigureAwait(false);
        }

        //sync version
        public IEnumerable<View> GetViews()
        {
            return Context.Cache.Fetch<View>();
        }
    }
```