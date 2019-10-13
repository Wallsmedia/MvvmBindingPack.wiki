1.	Introduction
The decision to develop this binding package had been made in response of minimizing a cost of the quality WPF UI development. The package provides full “Dependency Inversion” between Views and ViewModels.
New in the latest release
Version 3.0.0
Move for support only .Net Core App 3.x.x
Version 2.5.0
Adopted for using .Net Core light weight DI “Microsoft.Extensions.DependencyInjection” and removed dependency on ServiceLocation. 
Example of initialization:

            ServiceCollection services = new ServiceCollection();
            services.AddSingleton<AutoBindingViewModel>();
            services.AddSingleton<IocBindingViewModel>();
            AutoWireVmDataContext.ServiceProvider = services.BuildServiceProvider();
Version 1.8.5
·	[AppendViewModel] - the mapping attribute that appends(extends) the binding list now is supported with:
o	BindEventHandler
o	BindCommand

Version 1.8.2.3
·	Improved the way resolving IoC the View Model Type, Singleton with using with Unity.
      
The order of resolving via the IoC, hosted via adapter that implements ServiceLocation interface:
Version 1.8.1
·	[AutoWireVmDataContext] has been improved:
o	Added a feature that allowed to use interfaces as expected wiring types.
o	New property IncludeInterfaces -   Include interfaces from the loaded assemblies in the list of candidate types. It allows to use via ViewModelNameOverwrite the interfaces that can be resolved via IoC container.

·	Improved the way resolving the View Model Type.
·	Order of resolving via the Resource locater:

Version 1.8.0.1

·	[AppendViewModel] - the new mapping attribute that appends(extends) the binding list candidates from an aggregated object. Value type, boxed value type and types started with "System" .. "MicroSoft" will be ignored. The aggregated object members are appended to a list. They have a low priority in the lookup. Recursive view model appending is not supported.
·	Added Windows 10 universal application support into the NuGet package.

