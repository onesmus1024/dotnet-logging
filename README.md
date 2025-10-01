# .NET OpenTelemetry OTLP Example with Aspire Dashboard

A sample ASP.NET Core application demonstrating OpenTelemetry integration with OTLP (OpenTelemetry Protocol) export to the standalone Aspire Dashboard for observability visualization. This example follows the official Microsoft documentation for .NET observability.

## Features

- **OpenTelemetry Integration**: Complete observability setup with metrics, tracing, and logging
- **OTLP Export**: Export telemetry data using the OpenTelemetry Protocol
- **Aspire Dashboard**: Visualize telemetry data in the standalone Aspire Dashboard
- **Custom Metrics**: Counter for tracking API greetings with ASP.NET Core built-in metrics
- **Distributed Tracing**: Custom activity sources with automatic ASP.NET Core instrumentation
- **Structured Logging**: OpenTelemetry logging integration with formatted messages and scopes

## Technology Stack

- **.NET 9**: Latest .NET framework
- **ASP.NET Core**: Web API framework
- **OpenTelemetry**: Observability framework for metrics, logs, and traces
- **OTLP**: OpenTelemetry Protocol for telemetry data export
- **Aspire Dashboard**: Standalone dashboard for telemetry visualization

## Project Structure

```
dotnet-logging/
├── Program.cs                          # Main application entry point
├── dotnet-logging.csproj              # Project file with NuGet dependencies
├── appsettings.json                   # Application configuration
├── appsettings.Development.json       # Development environment settings
├── Properties/
│   └── launchSettings.json           # Development launch profiles
└── README.md                         # This file
```

## Dependencies

The project uses the following OpenTelemetry NuGet packages:

- `OpenTelemetry` (1.13.0) - Core OpenTelemetry library
- `OpenTelemetry.Exporter.Console` (1.13.0) - Console exporter for development
- `OpenTelemetry.Exporter.OpenTelemetryProtocol` (1.13.0) - OTLP exporter for telemetry data
- `OpenTelemetry.Extensions.Hosting` (1.13.0) - ASP.NET Core hosting extensions
- `OpenTelemetry.Instrumentation.AspNetCore` (1.12.0) - ASP.NET Core automatic instrumentation
- `OpenTelemetry.Instrumentation.Http` (1.12.0) - HTTP client automatic instrumentation

> **Note**: This configuration follows the Microsoft documentation example with updated package versions for .NET 9 compatibility.

## Getting Started

### Prerequisites

- [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)
- [Docker](https://www.docker.com/) for running the Aspire Dashboard
- Optional: Visual Studio 2022 17.12+ or Visual Studio Code with C# Dev Kit

### Running the Application

1. **Clone or navigate to the project directory**:
   ```bash
   cd dotnet-logging
   ```

2. **Restore dependencies**:
   ```bash
   dotnet restore
   ```

3. **Build the project**:
   ```bash
   dotnet build
   ```

4. **Start the Aspire Dashboard**:
   ```powershell
   docker run --rm -it `
   -p 18888:18888 `
   -p 4317:18889 `
   --name aspire-dashboard `
   mcr.microsoft.com/dotnet/aspire-dashboard:latest
   ```

   > **Note**: The dashboard is secured with authentication. Copy the login URL from the console output and replace `0.0.0.0` with `localhost`. The token changes each time you start the container.

5. **Run the application**:
   ```bash
   dotnet run
   ```

6. **Test the endpoint**:
   ```bash
   curl http://localhost:5178
   ```

The application will start and listen on `http://localhost:5178` by default, and telemetry data will be sent to the Aspire Dashboard at `http://localhost:18888`.

### Development Mode

For development with hot reload:

```bash
dotnet watch
```

## Aspire Dashboard Integration

### Starting the Dashboard

The standalone Aspire Dashboard provides an OTLP endpoint and visualization capabilities without requiring .NET Aspire. It works with any application that can send telemetry via OTLP.

```powershell
docker run --rm -it `
-p 18888:18888 `
-p 4317:18889 `
--name aspire-dashboard `
mcr.microsoft.com/dotnet/aspire-dashboard:latest
```

### Dashboard Features

The Aspire Dashboard provides three main views:

- **Logs**: Structured logs with property extraction and correlation
- **Metrics**: Real-time metrics visualization with filtering and percentiles
- **Traces**: Distributed tracing with span hierarchy and details

### Security

The dashboard is secured by default with token authentication. The login token is displayed in the console when starting the container and changes each time you restart it.

## OpenTelemetry Configuration

### Metrics

The application collects the following metrics:

- **Custom Metrics**:
  - `greetings.count`: Counter tracking the number of greeting requests (using meter name "OTel.Example")
- **ASP.NET Core Metrics**:
  - `Microsoft.AspNetCore.Hosting`: HTTP request duration and count
  - `Microsoft.AspNetCore.Server.Kestrel`: Server connection metrics

### Tracing

Distributed tracing is configured for:

- **ASP.NET Core requests**: Automatic instrumentation for incoming HTTP requests
- **HTTP client calls**: Automatic instrumentation for outbound HTTP requests
- **Custom activities**: Manual `GreeterActivity` spans using the "OTel.Example" activity source

### Logging

OpenTelemetry logging is configured with:

- Formatted message inclusion (`IncludeFormattedMessage = true`)
- Logging scopes support (`IncludeScopes = true`)
- Integration with ASP.NET Core's `ILogger`
- Automatic export to OTLP endpoint when configured

## OTLP Configuration

The application is configured to export telemetry data via OTLP (OpenTelemetry Protocol) when the endpoint is specified.

### Configuration Files

The OTLP settings are configured in `appsettings.Development.json`:

```json
{
  "OTEL_EXPORTER_OTLP_ENDPOINT": "http://localhost:4317",
  "OTEL_SERVICE_NAME": "OTLP-Example"
}
```

### Environment Variables

You can also configure OTLP via environment variables:

```bash
# Windows (PowerShell)
$env:OTEL_EXPORTER_OTLP_ENDPOINT="http://localhost:4317"
$env:OTEL_SERVICE_NAME="OTLP-Example"

# Windows (Command Prompt)
set OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
set OTEL_SERVICE_NAME=OTLP-Example

# Linux/macOS
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
export OTEL_SERVICE_NAME=OTLP-Example
```

### Additional Configuration

You can add additional OpenTelemetry configuration using:

- `OTEL_RESOURCE_ATTRIBUTES`: Define resource attributes (e.g., `service.version=1.0.0,environment=development`)
- Other [.NET OTLP Exporter configuration options](https://github.com/open-telemetry/opentelemetry-dotnet/tree/main/src/OpenTelemetry.Exporter.OpenTelemetryProtocol#exporter-configuration)

> **Important**: If `appsettings.Development.json` is present, it takes precedence over `appsettings.json` when running in development mode.

## Viewing Telemetry Data

### Dashboard Access

1. Start the Aspire Dashboard using the Docker command above
2. Copy the login URL from the console output
3. Replace `0.0.0.0` with `localhost` in the URL
4. Access the dashboard (e.g., `http://localhost:18888/login?t=<token>`)

### Logs View

The dashboard shows structured logs with:
- Log level and timestamp
- Extracted properties from log messages
- Correlation with traces via trace/span IDs
- Filtering capabilities

### Metrics View

Metrics are displayed per resource with:
- Real-time visualization
- Counter values and trends
- Histogram percentiles (P50, P90, P99)
- Dimensional filtering (e.g., by HTTP method or route)
- Exemplars linking to traces for outlier investigation

### Traces View

The tracing view provides:
- List of traces with summary information
- Span hierarchy visualization
- Individual span details with tags and properties
- Timeline view of span execution
- Navigation between related logs and metrics

## Example Observability Backends

While this example uses the Aspire Dashboard, you can also export to other OTLP-compatible backends:

### Jaeger (Docker)

```bash
docker run -d --name jaeger \
  -p 16686:16686 \
  -p 14250:14250 \
  -p 4317:4317 \
  jaegertracing/all-in-one:latest
```

Access Jaeger UI at: http://localhost:16686

### Prometheus + Grafana

For production scenarios, consider using Prometheus for metrics and Grafana for visualization, following the [official .NET observability guidance](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/observability-prgrja-example).

## API Endpoints

### GET /

Returns a greeting message while generating telemetry data:

- **Response**: `"Hello World!"`
- **Metrics**: Increments `greetings.count` counter
- **Tracing**: Creates `GreeterActivity` span with custom tags
- **Logging**: Logs informational message

**Example Request**:
```bash
curl http://localhost:5178/
```

**Example Response**:
```
Hello World!
```

## Development Notes

### Building and Running

- The project uses .NET 9 and requires the corresponding SDK
- Hot reload is available during development using `dotnet watch`
- The application uses ASP.NET Core's minimal API pattern

### Troubleshooting

1. **Build Errors**: Ensure all NuGet packages are restored with `dotnet restore`
2. **Port Conflicts**: Check if port 5178 is available or modify in `Properties/launchSettings.json`
3. **OTLP Export Issues**: 
   - Verify the Aspire Dashboard is running and accessible at `localhost:4317`
   - Check the `OTEL_EXPORTER_OTLP_ENDPOINT` configuration
   - Ensure Docker port mapping is correct (`-p 4317:18889`)
4. **Dashboard Access**: 
   - Copy the exact login URL with token from Docker console output
   - Replace `0.0.0.0` with `localhost` in the URL
   - Token changes each time you restart the container

### Key Implementation Notes

- **Meter Name**: Uses `"OTel.Example"` as recommended in Microsoft documentation
- **Activity Source**: Named `"OTel.Example"` to match the meter for consistency
- **Conditional OTLP Export**: Only exports to OTLP when endpoint is configured
- **Standard Configuration**: Follows Microsoft's official example patterns

### Extending the Application

To add more observability features:

1. **Custom Metrics**: Create additional meters and instruments
2. **Custom Spans**: Add more activity sources for detailed tracing
3. **Structured Logging**: Enhance log messages with structured data
4. **Health Checks**: Add health check endpoints with metrics

## License

This project is for demonstration purposes. Feel free to use and modify as needed.

## Resources

- [Microsoft .NET Observability with OpenTelemetry](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/observability-with-otel)
- [OpenTelemetry OTLP Example (Official Microsoft Documentation)](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/observability-otlp-example)
- [Aspire Dashboard Standalone](https://learn.microsoft.com/en-us/dotnet/aspire/fundamentals/dashboard/standalone)
- [OpenTelemetry .NET Documentation](https://opentelemetry.io/docs/instrumentation/net/)
- [OpenTelemetry Protocol Specification](https://opentelemetry.io/docs/specs/otlp/)
- [.NET OTLP Exporter Configuration](https://github.com/open-telemetry/opentelemetry-dotnet/tree/main/src/OpenTelemetry.Exporter.OpenTelemetryProtocol#exporter-configuration)