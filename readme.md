[`dotnet new` templates](https://github.com/dotnet/templating/wiki/%22Runnable-Project%22-Templates) for NServiceBus.


## Templates

| Template                     | Short name    | Documentation  |
|------------------------------|---------------|----------------|
| NServiceBus Endpoint         | `nsbendpoint` | [NServiceBus Endpoint](https://docs.particular.net/nservicebus/dotnet-templates#nservicebus-endpoint) |
| NServiceBus Message Handler  | `nsbhandler`  | [NServiceBus Handler](https://docs.particular.net/nservicebus/dotnet-templates#nservicebus-handler) |
| NServiceBus Saga             | `nsbsaga`     | [NServiceBus Saga](https://docs.particular.net/nservicebus/dotnet-templates#nservicebus-saga) |

The `nsbendpoint` template creates a console application by default. [Windows Service](https://docs.particular.net/nservicebus/hosting/windows-service) and [Docker container](https://docs.particular.net/nservicebus/hosting/docker-host/) hosting are also available (`--hosting WindowsService` or `--hosting Docker`).


## Testing locally

After building the project, the templates can be installed using the following:

```
dotnet new uninstall ParticularTemplates
dotnet new install <path to project>\nugets\ParticularTemplates.<version>.nupkg
```
