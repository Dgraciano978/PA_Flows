# I&O Server Inventory Testing - Power Automate Flow

A Power Automate cloud flow that automatically collects server inventory and warranty information from Axonius and updates a SharePoint list with device details.

## Overview

**Flow ID**: `8fc165b1-b88d-494b-bb53-31c2fbdf3ac7`  
**Display Name**: I&O Server Inventory Testing  
**Type**: Cloud Flow (Scheduled)  
**Trigger**: Daily at 3:00 PM UTC  
**Status**: Active

## Purpose

The flow:
1. Queries Axonius for all device assets
2. Retrieves detailed device information (OS, network, location, platform)
3. Determines server type (Physical vs. Virtual)
4. Calculates warranty information
5. Updates or creates records in a SharePoint list

## Data Flow

```
Axonius API
    ↓
Get all device IDs
    ↓
For each device:
  - Fetch detailed info
  - Extract OS, network, location
  - Detect platform (AWS, Azure, VMWARE, HPE)
  - Calculate warranty status
    ↓
SharePoint List
  - Update or create record
  - Store in list: 17656246-c6db-48b8-b228-5da70df079bf
```

## Key Features

- **Device Detection**: Identifies physical vs. virtual servers via adapters
- **Platform Classification**: Detects cloud platforms and HPE infrastructure
- **Warranty Calculation**: Extracts OS end-of-support dates and calculates days remaining
- **Multi-source Fallback**: Uses fallback chains for hostname, DNS, and location fields
- **Concurrent Processing**: Processes 2 devices in parallel to optimize runtime
- **Upsert Logic**: Updates existing records or creates new ones

## SharePoint Fields Updated

- **Title** - Hostname
- **OS** - Operating system and version
- **Network** - Primary IP address
- **DNS** - FQDN/hostname
- **Location** - Geographic location
- **Platform** - AWS, Azure, VMWARE, HPE, or Unknown
- **ServerType** - Physical or Virtual
- **InternalAxonID** - Axonius unique ID
- **WarrantyExpiration** - Support end date
- **WarrantyStartDate** - OS release date
- **WarrantyStatus** - ACTIVE or EXPIRED
- **WarrantyDaysRemaining** - Days until warranty expires
- **WarrantyType** - Type of warranty coverage

## Axonius Fields Queried

The flow requests the following from each device:
- `hostName`, `ad_name`, `fqdn` - Device names
- `os_family`, `os.*` - OS information and support dates
- `network_interfaces` - Network adapters and IPs
- `ad_site_location`, `location` - Location data
- `cloud_provider`, `cloud_provider_enum` - Cloud platform info
- `ad_object_type`, `device_type` - Device classification
- `adapters` - Connected data sources (ESX, HPE OneView, Azure AD, AWS, etc.)

## Warranty Logic

**Warranty Type** is determined by platform:
- HPE platform → "HPE/Dell"
- Azure platform → "Azure"
- VMWARE/AWS → "OS"
- Default → "OS"

**Status**: 
- ACTIVE if `os.is_end_of_support = false`
- EXPIRED if `os.is_end_of_support = true`
- N/A for virtual machines

**Days Remaining**: Calculated as `(Warranty_Expiration - Now) / 86,400,000,000,000 ticks`

## Known Limitations

1. **OS-Based Warranty Only** - Warranty data comes from OS support dates, not hardware or support contracts
2. **Virtual Machines** - All warranty fields set to N/A
3. **Storage/Appliance Devices** - No warranty data available for SAN/NAS devices (requires vendor-specific Axonius connectors)
4. **Single IP Display** - Only first IP shown; multi-NIC devices need to be checked in Axonius directly
5. **Location Filtering** - Records with "Unknown Location" are not synced to SharePoint

## Dependencies

- **Axonius API** - Device data source with API key authentication
- **SharePoint Online** - Target list for inventory records
- **Cloud Flow License** - Power Automate cloud flow capability

## Files

- `Microsoft.Flow/flows/90f4c332-1544-477e-8a82-0c78ae2c4a8d/definition.json` - Flow definition
- `Microsoft.Flow/flows/manifest.json` - Flow manifest
- `Microsoft.Flow/flows/90f4c332-1544-477e-8a82-0c78ae2c4a8d/connectionsMap.json` - Connection references
- `Microsoft.Flow/flows/90f4c332-1544-477e-8a82-0c78ae2c4a8d/apisMap.json` - API references

## How to Use

1. Download or clone this repository
2. Import the flow definition from `Microsoft.Flow/flows/90f4c332-1544-477e-8a82-0c78ae2c4a8d/definition.json` into Power Automate
3. Update API credentials (Axonius key/secret)
4. Update SharePoint site and list references
5. Enable the flow to run on schedule

## Support

For issues or questions about:
- **Axonius API**: Check API key/secret validity and connector configuration
- **SharePoint**: Verify list permissions and field names match
- **Warranty Data**: Ensure Axonius has proper OS data; storage devices require vendor connectors
