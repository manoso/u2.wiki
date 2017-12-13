Please follow the steps below on how to setup u2 in your project.

1. Install NuGet packages.

   The following nuget packages are required to be installed into your project,
   * u2.Core
   * u2.Caching
   * u2.Umbraco
   * u2.Umbraco.DataType
   * u2.Fixture

   You may install just u2.Fixture, it depends on other u2 packages which will be installed automatically.

2. Set it up with you code.

   There are 2 different approaches to setup u2 in your code, IoC or stand-alone. Although stand-alone approach works in an IoC environment, the IoC approach is the recommended way.

   **IoC**

   If IoC is used throughout your project, do the following, we will use Ninject as the IoC, for other IoCs, the same steps applies.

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
            // register your caching later on.
        }
    }
```

   * Implement IBinder as part of an IoC binding module that has access to the IoC container instance.
     IBinder interface:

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

   Use Ninject as our IoC example, we would need to implement IBinder in one of the NinjectModules as the following shows.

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


   **Stand-alone**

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
            // register your caching later on.
        }
    }
```

    * Add the following line of code to your Application_Start method as the following:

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

3. Setup the mapping

   *


