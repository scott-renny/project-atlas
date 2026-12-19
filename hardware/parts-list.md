# Hardware Bill of Materials

## Retained Hardware

| Component | Specification | Final decision |
|---|---|---|
| Laptop | Dell Latitude E7250 | Retained |
| Processor | Intel Core i7-5600U | Retained |
| Memory | 16 GB DDR3L-1600 CL11 | Installed; recognized by audit |
| Storage | Samsung 256 GB M.2 2242 SATA | Retained; health evidence pending |
| Internal display | Deteriorating LCD at baseline | Retained with external maintenance display path |
| Integrated Ethernet | Non-functional at baseline | Accepted limitation of integrated port; USB Ethernet now primary |

## Installed Upgrade Components

The owner confirms that every planned physical upgrade is complete.

| Component | Recorded model | Purpose | Installation status | Validation status |
|---|---|---|---|---|
| Memory | Timetec 16 GB (2 × 8 GB) DDR3L-1600 CL11 | Increase memory | Installed | Recognized by audit |
| Cooling stand | iCAN K5 Blue, five fans | Improve airflow | Installed | Temperature test pending |
| Keyboard | HP 230, 3L1E7AA#ABA | Local maintenance | Installed | Operationally validated at Ubuntu console |
| External monitor/display | Model not yet recorded | Local maintenance console | Installed | Operation evidence pending |
| Replacement battery | Model not yet recorded | Restore battery function | Installed | September resilience evidence recorded; current condition unverified |
| Replacement bottom cover | Model not yet recorded | Restore protection and appearance | Installed | Owner-confirmed complete |
| USB Ethernet adapter | TP-Link UE306; ASIX AX88179B chipset | Wired network with Wi-Fi fallback | Installed 2026-12-19 | USB 3.0, link, DHCP, routing and failover verified; actual duplex/throughput unverified |

## Returned or Rejected Components

| Component | Model | Reason | Outcome |
|---|---|---|---|
| SSD | WD Blue SA510 1 TB M.2 SATA, WDS100T3B0B | 2280 length does not match the 2242 mount | Never installed; replacement rejected |

## Build Outcome

| Area | Original baseline | Atlas v1 outcome |
|---|---|---|
| Memory | 8 GB | 16 GB installed |
| Storage | Samsung 256 GB M.2 2242 SATA | Retained |
| Cooling | Factory cooling | iCAN K5 stand added |
| Console | Deteriorating internal LCD | Wireless keyboard and external display path added |
| Networking | Failed integrated RJ-45 | USB Gigabit Ethernet primary; Wi-Fi retained as fallback (December 19) |
| Battery | Original battery | Replacement installed |
| Bottom cover | Original worn cover | Replacement installed |

## Remaining Records

Physical work is complete. The following documentation and validation remain:

1. Record missing models and installation dates.
2. Add sanitized photographs of the completed build.
3. Validate SSD health and capacity.
4. Validate cooling, display, battery, and continued network reliability.
5. Record temperature, power-management, and extended-reliability results.

The existing WD product screenshot may remain as historical evidence, but it must be identified as an incompatible evaluated component.
