Follow the steps below to configure App Insights as a logging service. It is included the instructions for setting up App Insights in case you decide to register eShopOnContainers logs locally, or for instance in a cluster environment with Kubernetes.

> **CONTENT**

- [Add Application Insights to a Java app](#add-application-insights-to-a-java-app)
- [Add Application Insights to a Python app](#add-application-insights-to-a-python-app)
- [Create an App Insights service](#create-an-app-insights-service)
- [Setting up Application Insights locally](#setting-up-application-insights-locally)
- [Setting up Application Insights in Kubernetes](#setting-up-application-insights-in-kubernetes)
- [Application Insights filters](#application-insights-filters)

## Add Application Insights to a Java app

Download the [applicationinsights-agent-3.4.10.jar](https://github.com/microsoft/ApplicationInsights-Java/releases/download/3.4.10/applicationinsights-agent-3.4.10.jar) file.

In case of deploying your app in a cluster environment, you can enable monitoring for your Java apps running on Azure Kubernetes Service (AKS) without instrumenting your code by using the [Java standalone agent](https://learn.microsoft.com/en-us/azure/azure-monitor/app/opentelemetry-enable?tabs=java).

## Add Application Insights to a Python app

Install the latest [azure-monitor-opentelemetry-exporter](https://pypi.org/project/azure-monitor-opentelemetry-exporter/) PyPI package.

Enable OpenTelemetry in a Python service:

``` Python
import os
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor

from azure.monitor.opentelemetry.exporter import AzureMonitorTraceExporter

exporter = AzureMonitorTraceExporter(connection_string="<Your Connection String>")

trace.set_tracer_provider(TracerProvider())
tracer = trace.get_tracer(__name__)
span_processor = BatchSpanProcessor(exporter)
trace.get_tracer_provider().add_span_processor(span_processor)

with tracer.start_as_current_span("hello"):
    print("Hello, World!")
```

## Create an App Insights service

Go to the Azure portal and create the service:

- Create Azure AppInsights

  ![](images/Application-Insights/create-insights.png)

In case of using App Insights for logging KARN in a cluster environment, Multi-role application map must be enabled:
- Enable Multi-role application map

   ![](images/Application-Insights/settings-insights.png)

Retrieve the Instrumentation Key generated to be used later on. Go to properties in the portal and copy the key.

## Setting up Application Insights locally

## Setting up Application Insights in Kubernetes

## Application Insights filters

- Go to the App Insights Search option in the Azure portal and check all the telemetry and traces that your app is generating.
- In a cluster environment with multiple containers with their own set of instances, notice that we can actually filter and trace logs by this service and instances: 

![](images/Application-Insights/appinsights-screenshot.png)
