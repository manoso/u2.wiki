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

   There are 2 different approaches to setup u2 in your code, IoC or stand-alone.

   IoC

   Although stand-alone approach works in a IoC environment, the IoC approach is the recommended way.
   If IoC is used throughout your project