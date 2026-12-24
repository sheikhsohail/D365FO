# Sales Order API Stress Testing Application

## 1. Overview

The **StessApplication** is a C#-based stress testing utility designed to simulate multiple sales order creation requests against an existing sales order service/API.

The application generates sales order JSON payloads dynamically, manages concurrent request execution, and submits requests to the configured service. It helps evaluate API performance, throughput, response times, and system stability under different workloads.

The application is built using **.NET Framework 4.7.2** and uses **Newtonsoft.Json** for JSON generation and manipulation.

## 2. Key Features

- Dynamic sales order JSON payload generation.
- Configurable number of sales orders.
- Configurable sales order line count.
- Parallel request execution.
- Configurable submission interval.
- Asynchronous request processing.
- CancellationToken support for graceful cancellation.
- Integration with an existing sales order service.
- Success and failure tracking.
- Execution performance monitoring.

## 3. Technology Stack

| Component | Technology |
|---|---|
| Programming Language | C# |
| Framework | .NET Framework 4.7.2 |
| JSON Processing | Newtonsoft.Json 13.0.3 |
| Asynchronous Processing | Task / async / await |
| Concurrency | Task-based parallel execution |
| Cancellation | CancellationToken |

## 4. Application Architecture

The application follows a modular architecture.

### Program.cs – Main Orchestrator

Responsible for:
- Reading stress testing configuration.
- Initializing the execution process.
- Generating sales order payloads.
- Managing parallel request execution.
- Controlling submission intervals.
- Handling cancellation.
- Collecting execution results.

### SalesOrderGenerator.cs – Payload Generation

Responsible for:
- Reading the base sales order JSON template.
- Generating multiple sales order payloads.
- Creating sales order lines dynamically.
- Assigning unique order identifiers.
- Maintaining the expected JSON structure.

### ItemProvider.cs – Item Data Provider

Responsible for:
- Maintaining available item details.
- Providing item information for sales order lines.
- Supplying item identifiers and descriptions.
- Supporting dynamic sales order generation.

### Sales Order Service Method

Responsible for:
- Connecting to the existing sales order creation service/API.
- Submitting generated payloads.
- Handling service responses.
- Propagating failures and cancellation.

## 5. Execution Flow

1. Application starts.
2. Configuration parameters are initialized.
3. Base sales order JSON template is loaded.
4. Sales order payloads are generated.
5. Each payload is assigned a unique request/order number.
6. Requests are scheduled for execution.
7. Requests are submitted using asynchronous parallel processing.
8. Submission intervals control the rate at which requests are initiated.
9. Service responses are collected.
10. Success and failure statistics are displayed.

## 6. Configuration Parameters

The following parameters control the stress testing execution.

| Parameter | Description |
|---|---|
| Total Orders | Number of sales orders to generate |
| Lines Per Order | Number of lines in each sales order |
| Max Concurrent Requests | Maximum number of requests executing simultaneously |
| Submission Interval | Delay between request submissions, in seconds |
| Cancellation Token | Controls graceful cancellation |

Actual configuration property names may differ depending on the implementation.

## 7. Prerequisites

Before running the application:

- Windows operating system.
- Visual Studio.
- .NET Framework 4.7.2 Developer Pack.
- NuGet package manager.
- Access to the target sales order service/API.
- Valid authentication and service configuration, if required.

## 8. NuGet Dependencies

Install Newtonsoft.Json:

```powershell
Install-Package Newtonsoft.Json -Version 13.0.3
```

Newtonsoft.Json is used for parsing, modifying, and serializing sales order JSON payloads.

## 9. Running the Application

1. Open `StessApplication.sln` in Visual Studio.
2. Restore NuGet packages.
3. Verify the base sales order JSON template.
4. Configure the number of orders and lines.
5. Configure concurrency and submission intervals.
6. Connect the existing sales order service method.
7. Build the solution.
8. Run the application.

## 10. Error Handling

The application should account for the following scenarios:

- Invalid JSON templates.
- Missing or invalid item details.
- Service/API connection failures.
- Request timeouts.
- HTTP or business validation errors.
- Cancellation during execution.
- Unexpected exceptions during payload generation.

Each failed request should be identifiable through its request/order number and corresponding error details.

## 11. Performance Metrics

The following metrics should be monitored during stress testing:

| Metric | Purpose |
|---|---|
| Total Requests | Total requests submitted |
| Successful Requests | Successfully processed orders |
| Failed Requests | Requests that failed |
| Average Response Time | Average service response time |
| Minimum Response Time | Fastest response |
| Maximum Response Time | Slowest response |
| Throughput | Requests processed per second |
| Total Execution Time | Overall test duration |

## 12. Important Considerations

- Start with a low request volume before increasing concurrency.
- Ensure the target environment is approved for stress testing.
- Avoid running uncontrolled tests against production.
- Monitor application CPU and memory consumption.
- Monitor service/API performance and database utilization.
- Use unique sales order identifiers to avoid duplicate-order conflicts.
- Ensure all outstanding tasks are handled when cancellation is requested.
- Distinguish between transport-level failures and business validation failures.

## 13. Future Enhancements

Potential enhancements include:

- Configurable test scenarios.
- Randomized sales order data.
- Multiple concurrent execution profiles.
- Automatic retry for transient failures.
- Detailed request/response logging.
- CSV or Excel execution reports.
- Response-time distribution and percentile metrics (P50, P90, P95, P99).
- Real-time execution dashboard.
- Configurable test duration and ramp-up/ramp-down profiles.

---

**Project:** StessApplication  
**Purpose:** Sales Order API Stress Testing  
**Framework:** .NET Framework 4.7.2  
**JSON Library:** Newtonsoft.Json  
**Language:** C#
