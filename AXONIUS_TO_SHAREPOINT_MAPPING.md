# Axonius to SharePoint Field Mapping

## Overview
This document maps fields from the Axonius API to the SharePoint Online list, showing the transformation logic and data flow.

---

## Direct Field Mappings

| Axonius Path | Axonius Type | SharePoint Field | SP Type | Logic | Notes |
|---|---|---|---|---|---|
| `specific_data.hostName` | String | Title | Text | Primary hostname | Used with fallback chain |
| `specific_data.os_family` | String | OS | Text | OS family string | With version info |
| `first(network_interfaces[].ips)` | String | Network | Text | First IP address | Only one IP displayed |
| `specific_data.fqdn` | String | DNS | Text | FQDN hostname | With fallback chain |
| `specific_data.ad_site_location` \| `specific_data.location` | String | Location | Text | Location field | Location filtering |
| `adapters[].data.device_type` | String | ServerType | Choice | Physical \| Virtual | Device type classification |
| `cloud_provider_enum` | String | Platform | Choice | AWS, Azure, VMWARE, HPE, Unknown | Platform detection |
| `internal_axon_id` | String | InternalAxonID | Text | Axonius unique ID | Record linking key |

---

## Complex Field Mappings

### 1. OS Field Extraction

**Axonius Path**: `specific_data.os` object

```json
{
  "os_str": "windows server 2022 standard 10.0 (20348)",
  "sp": "Service Pack 1",
  "release_date": "2021-08-18T00:00:00Z",
  "end_of_support": "2026-10-13T00:00:00Z",
  "is_end_of_support": false,
  "end_of_life": "2026-10-13T00:00:00Z",
  "is_end_of_life": false,
  "end_of_extended_support": null
}
```

**SharePoint Mapping**:
- **OS** ← `os_family` OR `os.os_str` OR `os.sp`
- **WarrantyStartDate** ← `os.release_date`
- **WarrantyExpiration** ← `os.end_of_support`
- **WarrantyStatus** ← `os.is_end_of_support` (ACTIVE if false, EXPIRED if true)
- **WarrantyDaysRemaining** ← Calculated from ticks difference

---

### 2. Server Name (Multi-step Fallback)

**Processing Flow**:
```
Try: hostName
  ↓ (if empty)
Try: ad_name
  ↓ (if empty)
Try: hostname
  ↓ (if empty)
Use: "Unknown Server"
```

**Axonius Fields Used**:
- `specific_data.hostName`
- `specific_data.ad_name`
- `adapters[0].data.hostname` (alternative source)

**SharePoint**: Title field

---

### 3. DNS Name (Multi-step Fallback)

**Processing Flow**:
```
Try: fqdn
  ↓ (if empty)
Try: dns
  ↓ (if empty)
Try: hostName
  ↓ (if empty)
Try: hostname
  ↓ (if empty)
Try: ad_name
  ↓ (if empty)
Use: "No DNS Name Found"
```

**Axonius Fields Used**:
- `specific_data.fqdn`
- `specific_data.dns`
- `specific_data.hostName`
- `adapters[0].data.hostname`
- `specific_data.ad_name`

**SharePoint**: DNS field

---

### 4. Network IP Address

**Processing Flow**:
1. Extract `network_interfaces` array from device
2. For each interface, extract `ips` array
3. Append all IPs to variable array
4. Use `first()` to get primary IP

**Axonius Path**: `specific_data.network_interfaces[].ips`

**Data Structure**:
```json
{
  "network_interfaces": [
    {
      "ips": ["172.17.26.11"],
      "ips_raw": [2886866441]
    },
    {
      "ips": ["10.0.0.50"],
      "ips_raw": [167772210]
    }
  ]
}
```

**SharePoint**: Network field  
**Note**: Only first IP shown; others available in Axonius

---

### 5. Location (With Fallback)

**Processing Flow**:
```
Try: ad_site_location
  ↓ (if empty)
Try: location
  ↓ (if empty)
Use: "Unknown Location"
```

**Axonius Fields**:
- `specific_data.ad_site_location`
- `specific_data.location`

**SharePoint**: Location field

**Filter Logic**: Records with "Unknown Location" are NOT synced to SharePoint

---

### 6. Server Type Classification

**Determines**: Physical vs. Virtual

**Logic**:
```
If adapters contain: esx_adapter OR VirtualMachine
  → Server Type = "Virtual"
Else
  → Server Type = "Physical"
```

**Axonius Fields**:
- `adapters[].plugin_unique_name` = "esx_adapter_*"
- `adapters[].data.device_type` = "VirtualMachine"

**SharePoint**: ServerType field (Choice: Physical | Virtual)

---

### 7. Platform Detection

**Determines**: AWS, Azure, VMWARE, HPE, Unknown

**Logic**:
```
If adapters contain: esx_adapter
  → Platform = "VMWARE"
Else if adapters contain: hpe_oneview_adapter
  → Platform = "HPE"
Else if adapters contain: azure_ad_adapter
  → Platform = "AZURE"
Else if adapters contain: aws_adapter
  → Platform = "AWS"
Else
  → Platform = "Unknown Platform"
```

**Axonius Fields**:
- `adapters[].plugin_unique_name` - identifies platform adapters
- `cloud_provider` - supplementary info
- `cloud_provider_enum` - enumerated type

**SharePoint**: Platform field (Choice: AWS, Azure, VMWARE, HPE, Unknown)

---

### 8. Warranty Type

**Determines**: Type of warranty to display

**Logic**:
```
If Server Type = Virtual
  → Warranty Type = "N/A"
Else if Platform contains: "hpe"
  → Warranty Type = "HPE/Dell"
Else if Platform = "AZURE"
  → Warranty Type = "Azure"
Else if Platform = "VMWARE"
  → Warranty Type = "OS"
Else if Platform = "AWS"
  → Warranty Type = "OS"
Else
  → Warranty Type = "OS"
```

**Axonius Fields**:
- Derived from Platform + ServerType classification

**SharePoint**: WarrantyType field (Choice)

---

### 9. Warranty Status

**Determines**: ACTIVE, EXPIRED, or N/A

**Logic**:
```
If Server Type = Virtual
  → Status = "N/A"
Else if os.is_end_of_support = true
  → Status = "EXPIRED"
Else
  → Status = "ACTIVE"
```

**Axonius Fields**:
- `specific_data.os.is_end_of_support` (boolean)

**SharePoint**: WarrantyStatus field (Choice)

---

### 10. Warranty Days Remaining

**Calculates**: Days between now and expiration

**Formula**:
```
Days = (WarrantyExpiration - Now) / 864,000,000,000,000 ticks

Where:
  - 864,000,000,000,000 ticks = 1 day
  - Negative values = days overdue
```

**Logic**:
```
If Server Type = Virtual
  → Days Remaining = 0
Else if WarrantyExpiration is empty
  → Days Remaining = null
Else
  → Days Remaining = calculated value
```

**Axonius Fields**:
- `specific_data.os.end_of_support`
- Current time (system)

**SharePoint**: WarrantyDaysRemaining field (Number)

---

### 11. Warranty Expiration Date

**Source**: OS end-of-support date

**Logic**:
```
If Server Type = Physical
  → Expiration = os.end_of_support
Else
  → Expiration = null
```

**Axonius Fields**:
- `specific_data.os.end_of_support` (DateTime)

**SharePoint**: WarrantyExpiration field (DateTime)

---

### 12. Warranty Start Date

**Source**: OS release date

**Logic**:
```
If Server Type = Physical
  → Start Date = os.release_date
Else
  → Start Date = null
```

**Axonius Fields**:
- `specific_data.os.release_date` (DateTime)

**SharePoint**: WarrantyStartDate field (DateTime)

---

## Adapter-Specific Data

### Active Directory Adapter
- **Purpose**: User/computer metadata
- **Fields Used**:
  - `ad_name` - AD computer name
  - `ad_site_location` - AD site
  - `ad_object_type` - Object classification
  - `ad_dns_server` - DNS servers

### ESX Adapter (VMware)
- **Purpose**: Virtual machine detection
- **Fields Used**:
  - Presence indicates virtual machine
  - Plugin name: `esx_adapter_*`

### HPE OneView Adapter
- **Purpose**: Hardware discovery
- **Fields Used**:
  - Presence indicates HPE platform
  - Plugin name: `hpe_oneview_adapter_*`

### Azure AD Adapter
- **Purpose**: Azure cloud detection
- **Fields Used**:
  - Presence indicates Azure platform
  - Plugin name: `azure_ad_adapter_*`

### AWS Adapter
- **Purpose**: AWS cloud detection
- **Fields Used**:
  - Presence indicates AWS platform
  - Plugin name: `aws_adapter_*`

### NetBox Adapter
- **Purpose**: Network/infrastructure data
- **Fields Used**:
  - Network interface info
  - Device classification
  - **NOTE**: Does NOT contain warranty data currently

### Tenable Security Center Adapter
- **Purpose**: Vulnerability/threat data
- **Fields Used**:
  - Asset risk scoring
  - Vulnerability CVEs
  - **NOTE**: Not used for warranty calculations

---

## Data Type Conversions

| Axonius Type | Operation | SharePoint Type | Example |
|---|---|---|---|
| DateTime String | Pass-through | DateTime | "2026-10-13T00:00:00Z" |
| Boolean | Convert to text/choice | Choice | false → "ACTIVE" |
| String | Coalesce/fallback | Text | "Unknown" if all empty |
| Integer (ticks) | Calculate difference | Number | 86,400,000,000,000 = 1 day |
| Array | First/collect | Text | ["ip1", "ip2"] → "ip1" |
| Object | Extract property | Text/Choice | `{"os_str": "..."}.os_str` |

---

## SharePoint Record Update Logic

### Match Criteria
Records are matched on: **InternalAxonID** field

### Update Behavior
```
For each device from Axonius:
  1. Search SharePoint list for: InternalAxonID eq '{axon_id}'
  2. If found:
       → Update existing item with new values
  3. If not found:
       → Create new item
  4. If Location = "Unknown Location":
       → Skip (do not create/update)
```

### Fields Updated (Per Device)
- Title
- OS
- Network
- DNS
- Location
- Platform
- ServerType
- WarrantyExpiration
- WarrantyStartDate
- WarrantyDaysRemaining
- WarrantyStatus
- WarrantyType
- InternalAxonID

---

## Known Data Quality Issues

### 1. Missing OS Data
- **Devices Affected**: Storage arrays, appliances, older devices
- **Result**: "Unknown OS" displayed
- **Impact**: No warranty calculations possible

### 2. Virtual Machines
- **Detection**: Based on adapter presence
- **Result**: All warranty fields set to N/A
- **Reason**: VM warranty tied to host, not guest

### 3. Unknown Locations
- **Filtered Out**: Not synced to SharePoint
- **Reason**: Location is required field in logic
- **Solution**: Ensure AD site location or location field is populated in Axonius

### 4. Multiple Network Interfaces
- **Limitation**: Only first IP displayed
- **Workaround**: Check Axonius directly for all IPs

### 5. Single-IP Display
- **Limitation**: Only `first(network_interfaces[].ips)` used
- **Data Available**: All IPs in Axonius array

---

## Axonius Query Parameters

### Full Field Request
```
fields=hostName,ad_name,fqdn,os_family,os,network_interfaces,ad_dns_server,dns,ad_site_location,location,cloud_provider,cloud_provider_enum,ad_object_type,asset_entity_info,device_type,internal_axon_id,os.end_of_support,os.end_of_life,os.is_end_of_support,os.is_end_of_life,os.end_of_extended_support
```

### Alternative Approach
Request with `fields=*` and use coalesce logic to find data in adapter arrays.

---

## Future Enhancement: Storage Devices

### Current State
- Storage arrays (SAN, NAS) show "Unknown OS"
- No warranty data available
- Examples: BHC-IT-SAN-P03, LHC-IT-SAN-P03

### Required Changes
1. **Configure vendor connectors** in Axonius:
   - Nimble Storage
   - Dell EMC
   - Pure Storage
   - NetApp

2. **Update flow logic** to:
   - Detect storage devices by `device_type`
   - Query vendor adapters for warranty fields
   - Map vendor warranty dates to SharePoint

3. **New Axonius Fields** to query:
   - `warranty_expiration` (from vendor adapters)
   - `support_contract_end` (from vendor adapters)
   - `maintenance_agreement_end` (from vendor adapters)

---

## References

- [README.md](./README.md) - Main flow documentation
- [WARRANTY_ANALYSIS.md](./WARRANTY_ANALYSIS.md) - Warranty discovery report
- Axonius API Documentation: `/api/v2/assets/devices`
- SharePoint List: https://mimecastproduction.sharepoint.com/sites/ProjectPage (List ID: 17656246-c6db-48b8-b228-5da70df079bf)
