# Production-Ready 3-Tier Azure Web App (React + Django + Azure SQL)

## Overview

This project demonstrates a production-style 3-tier architecture on Microsoft Azure with strong security, private networking, centralized monitoring, and cost governance.

**Frontend:** React hosted on Azure App Service (public HTTPS)  
**Backend:** Django (Python) hosted on Azure App Service (private access via Private Endpoint)  
**Database:** Azure SQL Database (private access only via Private Endpoint)  
**Secrets:** Azure Key Vault accessed via Managed Identity  
**Monitoring:** Azure Monitor + Log Analytics + CPU alert rules  
**Networking:** VNet + subnets + NSGs + Private DNS Zones

## Architecture

**Traffic flow**

1. Users access the React frontend over HTTPS.
2. Frontend calls the backend through private networking (backend resolved to a private IP via Private DNS).
3. Backend retrieves secrets from Key Vault using Managed Identity.
4. Backend connects to Azure SQL privately via Private Endpoint.

## Key Security Features

- Backend App Service private endpoint + public access disabled
- Azure SQL public network access disabled + private endpoint
- Key Vault public access disabled + private endpoint
- Managed Identity used instead of hardcoding secrets
- RBAC used to control access

## Monitoring & Alerts

- Diagnostic settings send logs/metrics to Log Analytics
- Alert rule triggers email notification on high CPU usage

## Cost Controls

- Budget alerts enabled
- Premium App Service tier used only where required (Private Endpoint support)
