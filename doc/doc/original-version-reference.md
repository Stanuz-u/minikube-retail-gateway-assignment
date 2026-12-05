# Original Version Reference

Project: AWS Retail Store Sample Application

Original UI image:
public.ecr.aws/aws-containers/retail-store-sample-ui:1.2.1

UI Helm chart version:
ui-1.2.1

Namespace:
- retail
- gateway-system
- testing

Original UI resources:
- Deployment: ui
- Service: ui

The original UI configuration was used as the
reference for creating the Canary version.

Adaptations:
- Added Stable version labels.
- Created a separate Canary Deployment.
- Created a separate Canary Service.
- Configured Gateway API traffic splitting.
