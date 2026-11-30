
# Power BI Flow Export Connector

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power Automate](https://img.shields.io/badge/Power%20Automate-0066FF?style=for-the-badge)
![Version](https://img.shields.io/badge/Version-1.0-blue?style=for-the-badge)
![License](https://img.shields.io/badge/Source-Closed-red?style=for-the-badge)

## Overview

Power BI Flow Export Connector is a custom Power BI visual designed to bridge the gap between Business Intelligence and Business Process Automation.

It enables users to initiate workflows and transfer report data directly from Power BI to Power Automate, transforming dashboards from passive reporting tools into actionable business interfaces.

## Product Demonstration

### Report Integration

![Product Preview](preview.png)

The custom visual provides a dedicated export action directly within the Power BI report.

### Workflow Configuration

![Visual Configuration](configuration.png)

The workflow endpoint can be configured through the Power BI formatting pane without modifying the source code.

*Demonstration using synthetic data. Live workflow execution is not demonstrated.*

## Key Features

- Direct data export from Power BI reports
- User-triggered workflow execution
- Configurable Power Automate endpoint
- JSON-based data transmission
- Batch data processing
- Incremental data retrieval
- Endpoint validation
- Integration with downstream business processes

## Architecture

```mermaid
flowchart LR
    A[Power BI Report] --> B[Custom Visual]
    B --> C[Data Processing]
    C --> D[HTTP Request]
    D --> E[Power Automate]
    E --> F[Business Workflow]
```

## Business Value

- Reduces manual data export activities
- Enables automation directly from analytical reports
- Connects analytics with operational processes
- Supports data-driven business actions
- Improves operational efficiency

## Potential Use Cases

- Operational workflow automation
- Data quality remediation
- Exception management
- Management reporting automation
- Business process integration
- Data-driven action management

## Technology Stack

| Technology | Purpose |
|---|---|
| Power BI Custom Visuals API | Visual integration |
| JavaScript | Application logic |
| HTML & CSS | User interface |
| HTTP & JSON | Data communication |
| Power Automate | Workflow orchestration |

## Project Information

| Attribute | Details |
|---|---|
| Project Type | Custom Power BI Visual |
| Development Year | 2024 |
| Version | 1.0.0.0 |
| Category | BI Engineering & Automation |
| Distribution | Closed Source |

## About the Developer

Developed by Evangelia Papavasileiou.

Focus areas include Data Engineering, Business Intelligence, Data Governance, Process Automation and Technology Innovation.

[Professional Portfolio](https://epapavasileiou.github.io/)

## Intellectual Property

This repository is intended for project demonstration and professional portfolio purposes only.

The source code and executable package are not publicly distributed.

