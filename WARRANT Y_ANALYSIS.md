# Warranty Data Analysis for SAN Devices

## Device Summary

### LHC-IT-SAN-P03
- **Internal Axon ID**: ba4d0b26e14cbc9038b801cb71deb3a6
- **IP Address**: 172.17.20.225
- **Location**: GB/London
- **Device Type**: Storage Array / SAN (Nimble Storage)
- **Hostname**: lhc-it-san-p03.mcsltd.internal

### BHC-IT-SAN-P03
- **Internal Axon ID**: 5a5cd065f1e2a619e9c124b17e8ce1e8
- **IP Address**: 172.16.20.225
- **Location**: US/Boston
- **Device Type**: Storage Array / SAN
- **Hostname**: bhc-it-san-p03.mcsltd.internal

---

## Current Axonius Adapters

Both devices have the following adapters:
1. **active_directory_adapter_0** - Limited warranty data
2. **classification_0** - Classification data
3. **crowd_strike_falcon_discover_adapter_0** - Security/discovery data
4. **epss_enrichment_0** - Vulnerability enrichment
5. **msrc_enrichment_0** - Microsoft security data
6. **netbox_adapter_0** - **Network/Infrastructure data** ⭐
7. **static_analysis_nvd_0** - NVD vulnerability data
8. **tenable_security_center_adapter_0** - Security/vulnerability data

---

## Key Findings

### ✅ NetBox Adapter (Primary Source)
The **netbox_adapter_0** contains infrastructure/network data:
- Device status: Active
- Network interface information
- Description: "Virtual Management Interface for LHC Nimble SAN"
- NetBox URL: https://lhc-it-nbx-p01.mcsltd.internal/api/

**However**: The NetBox adapter currently does NOT provide warranty/support contract information.

### ❌ No Warranty Data Found
- NO warranty expiration fields
- NO support contract end date fields
- NO maintenance agreement fields
- The devices are detected as physical SAN arrays with "Unknown OS" (correct, as they're appliances)

---

## Recommended Next Steps

### Option 1: Query NetBox API Directly
Since NetBox is already integrated with Axonius, check if warranty data exists in NetBox:

```
NetBox API URL: https://lhc-it-nbx-p01.mcsltd.internal/api/

Search for devices with serial numbers or asset tags that might link to vendor warranty systems
```

### Option 2: Add Vendor-Specific Connectors
You may need to configure one of these in Axonius:
- **Nimble Storage Connector** (if using Nimble/HPE arrays)
- **Dell EMC Connector** (if Dell/EMC arrays)
- **Pure Storage Connector** (if Pure arrays)
- **NetApp Connector** (if NetApp arrays)

These vendor connectors would provide:
- Warranty expiration dates
- Support contract information
- Maintenance agreements
- Hardware serial numbers and specifications

### Option 3: Manual Data Entry or External Lookup
Create a separate warranty lookup table in your SharePoint list for:
- SAN array serial numbers
- Vendor and support contract information
- Warranty dates pulled from:
  - Vendor portals (Nimble/HPE, Dell, Pure, NetApp)
  - Email contracts and agreements
  - Asset management database

---

## How to Update the Flow

To properly handle these SAN devices, update your Power Automate flow to:

1. **Detect SAN devices** by device_type instead of just looking for OS data
2. **Query the NetBox adapter** for infrastructure details
3. **Add conditional logic** for non-OS devices:
   - If device_type = "StorageDevice" or similar → look in vendor-specific adapters
   - Set warranty fields differently for appliances

4. **Alternative approach**: Query all available fields from adapters and map warranty data from whatever source is available (NetBox or vendor connectors)

---

## API Endpoints Summary

**Axonius Device Query Endpoints:**
```
GET https://mimecast-16b12a5cd8990fe4.on.axonius.com/api/v2/assets/devices/{internal_axon_id}

Headers:
  - api-key: VSEZ49dqZsQeB4NXn1FX3-O3ynv4nMMCTeKqFvHd6qs
  - api-secret: 1n6QrReKUUbchT3nRXgCkVtMcLHU29jTWAxK34qyxSg
  - Content-Type: application/vnd.api+json
```

**Available Adapters for Warranty Data:**
- `adapters[].plugin_unique_name` = "netbox_adapter_0" - Infrastructure/Network data
- Check for vendor adapters if installed (dell_emcxxx, nimble_xxx, netapp_xxx, pure_xxx)

