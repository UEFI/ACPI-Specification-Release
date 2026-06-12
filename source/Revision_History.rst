.. _revision-history:

Revision History
=================

+----------------------+----------------------+----------------------+
| **ACPI Revision #**  | **Mantis Number /    | **Affected           |
|                      | Description**        | Sections**           |
+----------------------+----------------------+----------------------+
| 6.3                  | 1851 Extend GTDT to  | Section 5.2.24       |
|                      | describe ARMv8.1     |                      |
|                      | architected CNTHV    |                      |
|                      | timer                |                      |
+----------------------+----------------------+----------------------+
| 6.3                  | 1855 ARS Error       | Table 9-299          |
|                      | Inject               |                      |
|                      |                      | Section 9.20.7.7     |
|                      |                      |                      |
|                      |                      | Section 9.20.7.9.1   |
|                      |                      |                      |
|                      |                      | Section 9.20.7.12    |
+----------------------+----------------------+----------------------+
| 6.3                  | 1867 Add Trigger     | Section 5.2.28       |
|                      | order to PCC         |                      |
|                      | Identifier structure |                      |
|                      | within PDTT          |                      |
+----------------------+----------------------+----------------------+
| 6.3                  | 1873                 | Table 5-132          |
|                      | Peripheral-attached  |                      |
|                      | Memory               |                      |
+----------------------+----------------------+----------------------+
| 6.3                  | 1883 Reserve the     | http://uefi.org/acpi |
|                      | table names "CRAT"   |                      |
|                      | and "CDIT"           |                      |
+----------------------+----------------------+----------------------+
| 6.3                  | 1893 New NVDIMM      | Section 9.20.8.1     |
|                      | Device methods \_NCH |                      |
|                      | and \_NBS            | Section 9.20.8.2     |
+----------------------+----------------------+----------------------+
| 6.3                  | 1898 PCC Operation   | Section 5.5.2.4      |
|                      | Region               |                      |
|                      |                      | Section 6.5.4        |
|                      |                      |                      |
|                      |                      | Section 19.2.7       |
|                      |                      |                      |
|                      |                      | Section 19.6         |
|                      |                      |                      |
|                      |                      | Section 20.2.5.2     |
+----------------------+----------------------+----------------------+
| 6.3                  | 1900 I3C host        | Table 6-190          |
|                      | controller support   |                      |
|                      |                      | Table 6-241          |
+----------------------+----------------------+----------------------+
| 6.3                  | 1904 Generic         | Section 5.2.16       |
|                      | Initiator Affinity   |                      |
|                      | Structure            |                      |
+----------------------+----------------------+----------------------+
| 6.3                  | 1910 NVDIMM Address  | Section 5.6.6        |
|                      | Range Scrubbing      |                      |
|                      | (ARS) interface      | Section 9.20.7       |
|                      | update               |                      |
+----------------------+----------------------+----------------------+
| 6.3                  | 1911 \_PRD object in | Appendix C           |
|                      | Table 6-186 has no   |                      |
|                      | definition           |                      |
+----------------------+----------------------+----------------------+
| 6.3                  | 1913 New NVDIMM      | Section 5.6.6        |
|                      | Device methods for   |                      |
|                      | Health Error         | Section 9.20.8       |
|                      | Injection            |                      |
+----------------------+----------------------+----------------------+
| 6.3                  | 1914 HMAT            | Section 5.2.27       |
|                      | Enhancements         |                      |
+----------------------+----------------------+----------------------+
| 6.3                  | 1922 \_HPX           | Section 6.2.9        |
|                      | Enhancements         |                      |
+----------------------+----------------------+----------------------+
| 6.3                  | 1930 ASL: Make some  | Section 19.6.7       |
|                      | arguments to ASL     |                      |
|                      | operators optional   | Section 19.6.46      |
|                      |                      |                      |
|                      |                      | Section 19.6.63      |
|                      |                      |                      |
|                      |                      | Section 19.6.88      |
+----------------------+----------------------+----------------------+
| 6.3                  | 1931 ASL: extend     | Section 19.6.76      |
|                      | Load() operator to   |                      |
|                      | allow table load     |                      |
|                      | from an ASL buffer   |                      |
+----------------------+----------------------+----------------------+
| 6.3                  | 1932 ASL: deprecate  | Section 19.6.146     |
|                      | Unload operator      | and related          |
|                      |                      | references           |
+----------------------+----------------------+----------------------+
| 6.3                  | 1934 SPE support for | Section 5.2.12.14    |
|                      | ARM                  |                      |
|                      |                      | Table 5-155          |
+----------------------+----------------------+----------------------+
| 6.3                  | 1939 Error           | Table 5-165          |
|                      | Disconnect Recover   |                      |
|                      | Notification         | Section 6.3.5        |
+----------------------+----------------------+----------------------+
| 6.3                  | 1944 Outdated copied | Section 6.2.11.3     |
|                      | text from PCI        |                      |
|                      | Firmware Spec        | Section 6.2.11.4     |
+----------------------+----------------------+----------------------+
| 6.3                  | 1946 Generic         | Section 5.2.16.6     |
|                      | Initiator \_OSC Bit  |                      |
|                      |                      | Table 6-200          |
+----------------------+----------------------+----------------------+
| 6.3                  | 1948 Adds a          | Table 5-44           |
|                      | "Hot-plug Capable"   |                      |
|                      | flag to the Local    | Table 5-47           |
|                      | APIC and x2APIC      |                      |
|                      | structures in MADT   | Table 5-58           |
+----------------------+----------------------+----------------------+
| 6.3                  | 1958 PCC Operation   | Section 5.5.2.4      |
|                      | Region Updates       |                      |
|                      |                      | Section 19.2.7       |
|                      |                      |                      |
|                      |                      | Table 19-420         |
|                      |                      |                      |
|                      |                      | Section 20.2.5.2     |
+----------------------+----------------------+----------------------+
| 6.3                  | 1959 Update to ECR   | Table 5-146          |
|                      | 1914                 |                      |
+----------------------+----------------------+----------------------+
| 6.3                  | 1978 GT Block Timers | Table 5-126          |
|                      | table - update the   |                      |
|                      | Timer Interrupt Mode |                      |
|                      | description          |                      |
+----------------------+----------------------+----------------------+
| 6.3                  | 1979 ACPI version    | Table 5-33           |
|                      | change from 6.2 to   |                      |
|                      | 6.3                  |                      |
+----------------------+----------------------+----------------------+
| 6.3                  | 1980 Fix link to     | Table 5-46           |
|                      | local APIC flags in  |                      |
|                      | the Processor Local  |                      |
|                      | APIC Structure table |                      |
+----------------------+----------------------+----------------------+
|                      |                      |                      |
+----------------------+----------------------+----------------------+
| 6.2 B                | 1819 Errata: remove  | Table 5-43           |
|                      | support for multiple |                      |
|                      | GICD structures      |                      |
+----------------------+----------------------+----------------------+
| 6.2 B                | `1852 Fix            | Section 19.6.33      |
|                      | Inconsistent         |                      |
|                      | TranslateType        | Section 19.6.34      |
|                      | L                    |                      |
|                      | anguage <https://man | Section 19.6.41      |
|                      | tis.uefi.org/mantis/ |                      |
|                      | view.php?id=1852>`__ | Section 19.6.42      |
|                      |                      |                      |
|                      |                      | Section 19.6.109     |
|                      |                      |                      |
|                      |                      | Section 19.6.110     |
|                      |                      |                      |
|                      |                      | Section 19.6.151     |
+----------------------+----------------------+----------------------+
| 6.2 B                | 1870 PPTT            | Section 5.2.29.1     |
|                      | Clarifications       |                      |
+----------------------+----------------------+----------------------+
| 6.2 B                | `1881 Incorrect      | Section 5.2.21.10    |
|                      | reference "Memory    |                      |
|                      | Devices" in          |                      |
|                      | "5.                  |                      |
|                      | 2.21.10 <https://man |                      |
|                      | tis.uefi.org/mantis/ |                      |
|                      | view.php?id=1881>`__ |                      |
|                      | Interaction with     |                      |
|                      | Memory Hot Plug"     |                      |
+----------------------+----------------------+----------------------+
| 6.2 B                | `1882 Incorrect EINJ | Table 18-404         |
|                      | table                |                      |
|                      | referenc             |                      |
|                      | es/link <https://man |                      |
|                      | tis.uefi.org/mantis/ |                      |
|                      | view.php?id=1882>`__ |                      |
+----------------------+----------------------+----------------------+
| 6.2 B                | 1894 SRAT GICC Flags | Table 5-76           |
|                      | Field Definition     |                      |
|                      | Errata               |                      |
+----------------------+----------------------+----------------------+
| 6.2 B                | 1905 Missing         | Section 6.1.9        |
|                      | description in 6.1.9 |                      |
|                      | title in ACPI 6.2a   |                      |
+----------------------+----------------------+----------------------+
| 6.2 B                | 1909 Update NFIT SPA | Table 5-132          |
|                      | Range Structure      |                      |
+----------------------+----------------------+----------------------+
| 6.2 B                | 1929 Miscellaneous   | Section 19.6.38      |
|                      | Errata               |                      |
|                      |                      | Section 19.6.53      |
|                      |                      |                      |
|                      |                      | Section 19.6.54      |
|                      |                      |                      |
|                      |                      | Removed redundant    |
|                      |                      | Interrupt section    |
|                      |                      | (now                 |
|                      |                      | Section 19.6.63).    |
+----------------------+----------------------+----------------------+
| 6.2 B                | 1945 NFIT_SPA_ECR    | Section 5.2.25.2     |
+----------------------+----------------------+----------------------+
| 6.2 B                | 1951 \_PXM           | Section 5.2.16       |
|                      | Clarifications       |                      |
|                      |                      | Section 5.2.16.6     |
|                      |                      |                      |
|                      |                      | Section 6.2.14       |
|                      |                      |                      |
|                      |                      | Section 6.2.15       |
|                      |                      |                      |
|                      |                      | Section 17.2         |
|                      |                      |                      |
|                      |                      | Section 17.2.1       |
|                      |                      |                      |
|                      |                      | Section 17.3         |
|                      |                      |                      |
|                      |                      | Section 17.3.1       |
|                      |                      |                      |
|                      |                      | Section 17.4         |
|                      |                      |                      |
|                      |                      | Section 17.4.1       |
+----------------------+----------------------+----------------------+
| 6.2 B                | 1960 PWR_BUTTON      | Table 5-34           |
|                      | desription should    |                      |
|                      | say "power button",  |                      |
|                      | not "sleep button"   |                      |
+----------------------+----------------------+----------------------+
| 6.2 B                | 1962 Clarifications  | Section 6.5.4        |
|                      | for the use of \_REG |                      |
|                      | methods              |                      |
+----------------------+----------------------+----------------------+
| 6.2 B                | 1965 Clean up        | Table 5-25           |
|                      | Address Space ID     |                      |
|                      |                      | Table 6-238          |
|                      |                      |                      |
|                      |                      | Section 19.6.114     |
|                      |                      |                      |
|                      |                      | Section 19.2.7       |
+----------------------+----------------------+----------------------+
| 6.2B                 | 1968 Clarifications  | Section 5.2          |
|                      | for ACPI Namepaths   |                      |
+----------------------+----------------------+----------------------+
|                      |                      |                      |
+----------------------+----------------------+----------------------+
| 6.2 A                | 1839 Missing space   | Section 5.2          |
|                      | in title of ACPI RAS |                      |
|                      | Feature Table (RASF) | Section 5.2.20       |
|                      |                      |                      |
|                      |                      | Table 5-29           |
+----------------------+----------------------+----------------------+
| 6.2 A                | 1837 Typos in        | Section 14.1.6       |
|                      | Extended PCC         |                      |
|                      | subspaces (types 3   |                      |
|                      | and 4)               |                      |
+----------------------+----------------------+----------------------+
| 6.2 A                | 1831 Add a new NFIT  | Section 5.2.25.1     |
|                      | Platform             |                      |
|                      | Capabilities         | Figure 5-22          |
|                      | Structure            |                      |
|                      |                      | Table 5-131          |
|                      |                      |                      |
|                      |                      | Section 5.2.25.9     |
+----------------------+----------------------+----------------------+
| 6.2 A                | 1827 PPTT ID Type    | Section 5.2.29.3     |
|                      | Structure offsets    |                      |
+----------------------+----------------------+----------------------+
| 6.2 A                | 1825 Remove bits 2-4 | Section 5.2.20.4     |
|                      | in the Platform RAS  |                      |
|                      | Capabilities Bitmap  |                      |
|                      | table                |                      |
+----------------------+----------------------+----------------------+
| 6.2 A                | 1820 Region Format   | Section 5.2.25.6     |
|                      | Interface Code       |                      |
|                      | description          |                      |
+----------------------+----------------------+----------------------+
| 6.2 A                | 1819 Remove support  | Section 5.2.12       |
|                      | for multiple GICD    |                      |
|                      | structures           | Section 5.2.12.1     |
+----------------------+----------------------+----------------------+
| 6.2 A                | 1814 PDTT typos and  | Revision History     |
|                      | PPTT reference       |                      |
|                      |                      | Section 5.2          |
|                      |                      |                      |
|                      |                      | Section 5.2.28       |
+----------------------+----------------------+----------------------+
| 6.2 A                | 1812 Minor           | Section 18.6.4       |
|                      | correction to        |                      |
|                      | Trigger Action Table |                      |
+----------------------+----------------------+----------------------+
| 6.2 A                | 1811 General Purpose | Section 5.6.4        |
|                      | Event Handling flow  |                      |
+----------------------+----------------------+----------------------+
|                      |                      |                      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1795 ACPI Table      | Table 5-30           |
|                      | Signature            |                      |
|                      | Reservation          |                      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1781 Clarify         | Table 6-193          |
|                      | ResourceUsage        |                      |
|                      | Descriptor Argument  |                      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1780 Add             | Section 19.6.102 and |
|                      | DescriptorName to    | Section 19.6.103     |
|                      | PinFunction and      |                      |
|                      | PinConfig Macros     |                      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1770 Update Revision | Revision History     |
|                      | History              |                      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1769 FADT Format:    | Table 5-33           |
|                      | ACPI Version update  |                      |
|                      | to reflect 6.2       |                      |
|                      | versus 6.1           |                      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1755 Deprecate PCC   | Section 14.4, and    |
|                      | Platform Async       | Section 14.5.1       |
|                      | Notifications        |                      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1743                 | Section 6.4.3.11,    |
|                      | Pi                   | Section 6.4.3.12,    |
|                      | nGroupFunctionConfig | Section 6.4.3.13,    |
|                      | resource descriptors |                      |
|                      | update               |                      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1738 PCIEXP_WAKE     | Table 4-15,          |
|                      | Bits description     | Table 4-16, and      |
|                      | updates              | Table 5-34           |
+----------------------+----------------------+----------------------+
| 6.2                  | 1731 Software        | Section 18-394       |
|                      | Delegated Exception  |                      |
|                      | HW error             |                      |
|                      | notitication         |                      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1725 NVST Updates -  | Section 9.20.7.9,    |
|                      | NFIT ARS Error       | S                    |
|                      | Injection            | ection 9.20.7.10,and |
|                      |                      | Section 9.20.7.11    |
+----------------------+----------------------+----------------------+
| 6.2                  | 1724 NVST Updates -  | Section 5.2.20.4     |
|                      | Platform RAS         |                      |
|                      | Capabilities Updates |                      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1723 NVST Updates -  | Section 2.1,         |
|                      | Translate SPA DSM    | Section 9.20.7.8     |
|                      | Interface            |                      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1722 NVST Updates -  | Section 2.1,         |
|                      | ARS Updates          | Section 9.20.7.2,    |
|                      |                      | Section 9.20.7.4,    |
|                      |                      | Section 9.20.7.5,and |
|                      |                      | Section 9.20.7.6     |
+----------------------+----------------------+----------------------+
| 6.2                  | 1721 NVST Updates -  | Section 2.1,         |
|                      | Labels               | Section 5-184,and    |
|                      |                      | Section 6.5.10       |
+----------------------+----------------------+----------------------+
| 6.2                  | 1717 ASL Grammar     | Section 19.2         |
|                      | Update for Reference |                      |
|                      | Operators            |                      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1714 Reserve the     | Table 5-30           |
|                      | table name "SDEI"    |                      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1705 Add             | Section 5.2,         |
|                      | Heterogeneous Memory | Section 5.6.6,       |
|                      | Attributes Tables    | Section 5.6.8,       |
|                      | (HMAT)               | Section 6.2,         |
|                      |                      | Section 6.2.18, and  |
|                      |                      | Section 17.4         |
+----------------------+----------------------+----------------------+
| 6.2                  | 1703 Time & Alarm    | Section 9.18.2       |
|                      | Device \_GCP new     |                      |
|                      | bits                 |                      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1680 Pin Group, Pin  | Table 6-224 and      |
|                      | Group Function and   | Section 6.4.3.10     |
|                      | Pin Group            |                      |
|                      | Configuration        |                      |
|                      | Descriptors and      |                      |
|                      | Macros               |                      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1679 Pin             | Table 6-224 and      |
|                      | Configuration        | Section 6.4.3.10     |
|                      | Descriptor and Macro |                      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1677 CPPC Registers  | Section 6.2.11.2 and |
|                      | in System Memory     | Section 8.4.7.1      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1674 GHES_ASSIST     | Section 18.3.2       |
|                      | Proposal             |                      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1669 FADT HEADLESS   | Section 5.2.9        |
|                      | flag should be valid |                      |
|                      | for HW_REDUCED_ACPI  |                      |
|                      | platforms            |                      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1667 Processor       | Section 5.2.29       |
|                      | Properties Topology  |                      |
|                      | Table (PPTT)         |                      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1659 Master Slave    | Chapter 14, Platform |
|                      | PCC channels         | Communications       |
|                      |                      | Channel (PCC)        |
+----------------------+----------------------+----------------------+
| 6.2                  | 1656 SRAT Support    | Section 5.2.16       |
|                      | for ITS              |                      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1650 CPPC Support    | Table 6-200 and      |
|                      | for Multiple PCC     | Section 8.4.7.1.9    |
|                      | Channels             |                      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1649 ECR: Minor      | Section 18.3.2.10    |
|                      | updates to IA-32     |                      |
|                      | Architecture         |                      |
|                      | Deferred Machine     |                      |
|                      | Check                |                      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1645 Add \_STR       | Section 6.1,         |
|                      | Support for Thermal  | Section 6.1.10,      |
|                      | Zones                | Section 11.4,        |
|                      |                      | Section 11.4.14, and |
|                      |                      | Section 11.7.1       |
+----------------------+----------------------+----------------------+
| 6.2                  | 1632 Secure Devices  | Table 5-30           |
|                      | Table (SDEV)         |                      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1611 Add a \_PPL     | Section 8.4.7        |
|                      | object to processor  |                      |
|                      | devices              |                      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1597 ASL For()       | Section 19.6.51,     |
|                      | Conditional Loop     | Section 19.2.5,      |
|                      | Macro                | Section 19.2.6, and  |
|                      |                      | Section 19.3.4       |
+----------------------+----------------------+----------------------+
| 6.2                  | 1588 Clarification   | Section 6.2.11.2,    |
|                      | on Interrupt         | Section 6.4.3.6,     |
|                      | Descriptor Usage for | Section 19.6.62      |
|                      | "Interrupt           |                      |
|                      | Combining"           |                      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1585 Reserve table   | Table 5-30           |
|                      | signature "WSMT,"    |                      |
|                      | with reference to    |                      |
|                      | ACPI links page for  |                      |
|                      | more details         |                      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1583 Diverse Highest | Table 5-158 and      |
|                      | Processor            | Table 6-200          |
|                      | Performance          |                      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1578 Function Config | Table 6-213 and      |
|                      | Descriptor and Macro | Section 6.4.3.9      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1576 Platform Debug  | Section 5.2.28       |
|                      | Trigger Table (PDTT) |                      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1573 Extensions to   | Section 19.2.6 and   |
|                      | the ASL Concatenate  | Section 19.6.12      |
|                      | operator             |                      |
+----------------------+----------------------+----------------------+
| 6.2                  | 1569 Add new         | Background chapter   |
|                      | introduction         |                      |
|                      | (background) section |                      |
+----------------------+----------------------+----------------------+
|                      |                      |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1796 Clarify that    | Section 14.1.4       |
|                      | Type 1 can never     |                      |
|                      | support Level        |                      |
|                      | triggered platform   |                      |
|                      | interrupt            |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1785 Lack of clarity | Section 5.2.12.15    |
|                      | on use of System     |                      |
|                      | Vector Base on GICD  |                      |
|                      | structures           |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1783 Clarification   | Table 6-237          |
|                      | on Interrupt         |                      |
|                      | Descriptor Usage for |                      |
|                      | Bit [0]              |                      |
|                      | Consumer/Producer    |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1760 Typo -          | Table 4-16           |
|                      | incorrect bit        |                      |
|                      | offsets in the PM1   |                      |
|                      | Enable Registers     |                      |
|                      | Fixed Hardware       |                      |
|                      | Feature Enable Bits  |                      |
|                      | table.               |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1758 Minor Errata in | Table 18-399 and     |
|                      | ERST tables,         | Table 18-405         |
|                      | Serialization        |                      |
|                      | Instruction Entry    |                      |
|                      | and Injection        |                      |
|                      | Instruction Entry.   |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1756 Errata: Ensure  | Table 5-126          |
|                      | non-secure timers    |                      |
|                      | are accesible to     |                      |
|                      | non-secure in the    |                      |
|                      | Flag Definitions:    |                      |
|                      | Common Flags table.  |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1740 Errata in       | Section 9.13         |
|                      | section 9.13: wrong  |                      |
|                      | reference            |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1715 0 is a valid    | Table 5-120          |
|                      | GSIV for the secure  |                      |
|                      | EL1 physical timer   |                      |
|                      | in GTDT              |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1687 Typo in the     | Table 5-66           |
|                      | Reserved field of    |                      |
|                      | the GIC ITS          |                      |
|                      | Structure table.     |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1686 Clarification   | Table 5-33           |
|                      | of the FADT          |                      |
|                      | HW_REDUCED_ACPI flag |                      |
|                      | description in the   |                      |
|                      | FADT Format table.   |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1676 Clarifications  | Section 19.6.10      |
|                      | for the ASL Buffer   |                      |
|                      | (Declare Buffer      |                      |
|                      | Object)              |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1671 Typo in Memory  | Section 5-72         |
|                      | Affinity Structure   |                      |
|                      | table                |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1670 Update for      | Section 5.7.2        |
|                      | \_OSI return value   |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1664 Clarification   | Table 5-66           |
|                      | of the RSDP          |                      |
|                      | Structure table,     |                      |
|                      | Revision             |                      |
|                      | description.         |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1662 Clarification   | Table 14-370         |
|                      | of the Generic       |                      |
|                      | Communications       |                      |
|                      | Channel Command      |                      |
|                      | Field table.         |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1661 typos in the    | Table 14-371 and     |
|                      | Generic              | Section 14.5         |
|                      | Communications       |                      |
|                      | Channel Status Field |                      |
|                      | table and the        |                      |
|                      | Platform             |                      |
|                      | Notification         |                      |
|                      | section.             |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1660 type in the     | Table 14-369         |
|                      | Generic              |                      |
|                      | Communications       |                      |
|                      | Channel Shared       |                      |
|                      | Memory Region table  |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1651 LPI             | Section 8.4.4.3      |
|                      | Clarifications       |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1644 Mismatch of     | Revision History     |
|                      | mantis number 1449   |                      |
|                      | vs. change           |                      |
|                      | description          |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1643 Incorrect row   | Table 18-397         |
|                      | order in             |                      |
|                      | GET_EXECU            |                      |
|                      | TE_OPERATION_TIMINGS |                      |
|                      | table                |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1642 Clarifications  | Table 5-184          |
|                      | and fixes to \_PSD   |                      |
|                      | and \_TSD            |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1639 \_WPC and \_WPP | Table 5-164          |
|                      | are missing in the   |                      |
|                      | Predefined ACPI      |                      |
|                      | Names table.         |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1616 Clarify which   | Table 18-403         |
|                      | processor ID to use  |                      |
|                      | in the EINJ for ARM  |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1606 Errata: typos   | Section 19.6.62      |
|                      | in the Interrupt     |                      |
|                      | Resource Descriptor  |                      |
|                      | Macro definition     |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1602 Updates to the  | Table 10-338         |
|                      | PMC Method Result    |                      |
|                      | Codes table          |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1601 Typos in the    | Section 8.4.7.1.11   |
|                      | \_CPC Implementation |                      |
|                      | Example              |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1600 Typos in PCC    | Table 14-366 and     |
|                      | Subspace Structure   | Table 14-367         |
|                      | Type 1 and Type 2.   |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1599 Add             | Table 6-202          |
|                      | clarification to     |                      |
|                      | existing text (_OSC  |                      |
|                      | Control Field via    |                      |
|                      | arg3)                |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1591 ASL grammar     | Section 5.4          |
|                      | clarification for    |                      |
|                      | "executable" AML     |                      |
|                      | opcodes              |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1589 Wireless Power  | Section 10.5 (Table  |
|                      | Calibration Device   | 10-292 removed) and  |
|                      | ACPI ID not defined  | Table 5-163          |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1582 Clarification   | Section 9.18.1       |
|                      | for Time and Alarm   |                      |
|                      | wake description     |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1581 Processing      | Table 5-166 and      |
|                      | Sequence for         | Section 6.3.5.1      |
|                      | Graceful Shutdown    |                      |
|                      | Request - need to    |                      |
|                      | update section       |                      |
|                      | 6.3.5.1 to reflect   |                      |
|                      | change               |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1579 typos           | Table 5-130 and      |
|                      |                      | Table 5-131          |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1577 BGRT Image      | Table 5-107          |
|                      | Orientation Offset   |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1572 Update ASL      | Section 19.2.3       |
|                      | grammar to support   |                      |
|                      | multiple Definition  |                      |
|                      | Blocks               |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1571 Update AML      | Section 19.6.28      |
|                      | Filename description |                      |
|                      | for ASL              |                      |
|                      | DefinitionBlock      |                      |
|                      | operator             |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1552 GIC             | Table 5-60           |
|                      | Redistributor base   |                      |
|                      | address language in  |                      |
|                      | GICC leaves room for |                      |
|                      | ambiguity            |                      |
+----------------------+----------------------+----------------------+
| 6.1 Errata A         | 1549 Errata: wrong   | Table 14-369         |
|                      | offset in Generic    |                      |
|                      | Communications       |                      |
|                      | Channel Shared       |                      |
|                      | Memory Region table. |                      |
+----------------------+----------------------+----------------------+
| 6.1                  | 1527 Qualcomm        | Throughout           |
|                      | feedback on ACPI 6.1 |                      |
|                      | draft 2              |                      |
+----------------------+----------------------+----------------------+
| 6.1                  | 1524 Strange hotlink | Section 5.7.5        |
+----------------------+----------------------+----------------------+
| 6.1                  | 1514 Comments        | Throughout--draft    |
|                      | against 6.1 Draft    | corrections and      |
|                      | from HPE             | typos, but           |
|                      |                      | especially           |
|                      |                      | Section 9.20.7.2     |
+----------------------+----------------------+----------------------+
| 6.1                  | 1512 Microsoft       | Section 5.2.25,      |
|                      | feedbacks on ACPI    | Section 9.20.7,      |
|                      | 6.1 draft 2          | Section 18.3.2       |
+----------------------+----------------------+----------------------+
| 6.1                  | 1503 Editorial       | Throughout--draft    |
|                      | comments against 6.1 | corrections & typos  |
|                      | Draft 1              |                      |
+----------------------+----------------------+----------------------+
| 6.1                  | 1500 ACPI 6.1 -      | Table 5-166          |
|                      | Graceful Shutdown    |                      |
|                      | (Device Object       |                      |
|                      | Notification)        |                      |
+----------------------+----------------------+----------------------+
| 6.1                  | 1499 \_FIT and \_MAT | Section 6.2.10,      |
|                      | ASL nits in 6.0 and  | Section 6.5.9        |
|                      | 6.1 Draft            |                      |
+----------------------+----------------------+----------------------+
| 6.1                  | 1490 ACPI Version    | Table 5-33           |
|                      | update to reflect    |                      |
|                      | 6.1 versus 6.0       |                      |
+----------------------+----------------------+----------------------+
| 6.1                  | 1483 NFIT SPD        | Section 5.2.25x,     |
|                      | extensions and       | Section 6.5.9,       |
|                      | clarifications       | Section 9.20x        |
+----------------------+----------------------+----------------------+
| 6.1                  | 1478 Wireless Power  | Section 10.5 &       |
|                      | Calibration ACPI     | Section 10.6         |
|                      | Device               |                      |
+----------------------+----------------------+----------------------+
| 6.1                  | 1427 Addition to     | Table 5-133          |
|                      | Memory Device State  |                      |
|                      | Flags in NFIT        |                      |
+----------------------+----------------------+----------------------+
| 6.1                  | 1395 \_DSM           | Section 9.20.2x      |
|                      | interfaces           | through              |
|                      | associated with      | Section 9.20.7       |
|                      | NVDIMM-N objects     |                      |
+----------------------+----------------------+----------------------+
| 6.1                  | 1384 ERST/EINJ max   | Table 18-397,        |
|                      | wait time            | Table 18-404         |
+----------------------+----------------------+----------------------+
| 6.1                  | 1367                 | Section 4.1.1.1      |
|                      | Interrupt-signaled   | Section 5.6, ,       |
|                      | Events               | Section 5.6.10,      |
|                      |                      | Section 5.6.4,       |
|                      |                      | Section 5.6.5        |
|                      |                      | Section 5.6.5.2,     |
|                      |                      | Section 6.2.11.2,    |
|                      |                      | Section 7.3.13,      |
|                      |                      | Section 18.3.2.7.2,  |
|                      |                      | Section 18.4 Added   |
|                      |                      | Section 5.6.9,       |
|                      |                      | through              |
|                      |                      | Section 5.6.9.4      |
+----------------------+----------------------+----------------------+
| 6.1                  | 1356 ARM APEI        | Section 18.3.2.7,    |
|                      | extensions           | Section 18.3.2.8,    |
|                      |                      | Section 18.3.2.9     |
+----------------------+----------------------+----------------------+
| 6.1                  | 1344 Sharing of      | Section 5.5.2.4.6    |
|                      | Connection Resources | through              |
|                      | NOTE: The changes    | S                    |
|                      | were included in     | ection 5.5.2.4.6.3.9 |
|                      | ACPI 6.0, but was    | Section 19.6.15      |
|                      | missed in the ACPI   |                      |
|                      | 6.0 Revision History |                      |
+----------------------+----------------------+----------------------+
| 6.1                  | 1326                 | Section 2.2,         |
|                      |                      | Table 5-37,          |
|                      |                      | Section 7.4.2.5,     |
|                      |                      | Section 15,          |
|                      |                      | Table 15-374,        |
|                      |                      | Section 16.1.4       |
+----------------------+----------------------+----------------------+
| 6.0 Errata           | 1488 Typo on         | Section 5.4          |
|                      | description of       |                      |
|                      | PkgLength encoding   |                      |
|                      | (ACPI v6.0, section  |                      |
|                      | 5.4)                 |                      |
+----------------------+----------------------+----------------------+
| 6.0 Errata           | 1487 The Length of   | Table 5-66           |
|                      | GIC ITS Structure is |                      |
|                      | wrong                |                      |
+----------------------+----------------------+----------------------+
| 6.0 Errata           | 1470 Region Format   | Table 5-137          |
|                      | Interface Code       |                      |
|                      | clarification        |                      |
+----------------------+----------------------+----------------------+
| 6.0 Errata           | 1462 5.2.21 Errata   | Section 5.2.21       |
+----------------------+----------------------+----------------------+
| 6.0 Errata           | 1461 5.2.21.10       | Section 5.2.21.10    |
|                      | Clarification        |                      |
+----------------------+----------------------+----------------------+
| 6.0 Errata           | 1449 Graceful        | Section 2.1,         |
|                      | Shutdown Request     | Table 5-44,          |
|                      | (Device Object       | Section              |
|                      | Notification Values) | 5.2.12.6,Table 5-51, |
|                      |                      | Section 5.2.12.9,    |
|                      |                      | Section 5.2.12.14    |
|                      |                      | through              |
|                      |                      | Section 5.2.12.18,   |
|                      |                      | Section 5.2.25,      |
|                      |                      | Section 5.6,         |
|                      |                      | Table 6-193,         |
|                      |                      | Table 6.2.10,        |
|                      |                      | Table 6-249,         |
|                      |                      | Table 6.5.9          |
+----------------------+----------------------+----------------------+
| 6.0 Errata           | 1445 Section 19.6.99 | Section 19.6.100     |
|                      | "Package" of the     |                      |
|                      | specification needs  |                      |
|                      | updating             |                      |
+----------------------+----------------------+----------------------+
| 6.0 Errata           | 1444 GTDT            | Section 5.2.24       |
|                      | CntReadBase Physical |                      |
|                      | address should be    |                      |
|                      | optional             |                      |
+----------------------+----------------------+----------------------+
| 6.0 Errata           | 1433 Time and Alarm  | Section 9.18.2       |
|                      | \_GCP changes in     |                      |
|                      | support of wakes     |                      |
|                      | from S4/S5           |                      |
+----------------------+----------------------+----------------------+
| 6.0 Errata           | 1432 Errata -        | Section 19.3.4,      |
|                      | Explicit Data Type   | Section 19.3.5.2,    |
|                      | Conversions          | Section 19.3.5.3     |
+----------------------+----------------------+----------------------+
| 6.0 Errata           | 1406 NFIT RAMDisk    | Section 5.2.25.2     |
|                      | Update               |                      |
+----------------------+----------------------+----------------------+
| 6.0 Errata           | 1403 Two distinct    | Table 5-43           |
|                      | definitions of the   |                      |
|                      | MADT have the same   |                      |
|                      | revision number      |                      |
+----------------------+----------------------+----------------------+
| 6.0 Errata           | 1393 In FADT: if     | Table 5-33           |
|                      | X_DSDT field is      |                      |
|                      | non-zero, DSDT field |                      |
|                      | should be ignored or |                      |
|                      | deprecated           |                      |
+----------------------+----------------------+----------------------+
| 6.0 Errata           | 1392 Incorrect       | Table 5-66           |
|                      | length in the GIC    |                      |
|                      | ITS Structure        |                      |
+----------------------+----------------------+----------------------+
| 6.0 Errata           | 1386 Clarify APEI vs | Table 18-397         |
|                      | UEFI runtime         |                      |
|                      | variable support     |                      |
+----------------------+----------------------+----------------------+
| 6.0 Errata           | 1385 ACPI 6.0 typo   | Section 18.5.2.1,    |
|                      | and table            |                      |
|                      | misnumbering         |                      |
+----------------------+----------------------+----------------------+
| 6.0 Errata           | 1380 Unnecessary     | Section 5.2.12.14    |
|                      | restrictions to FW   |                      |
|                      | vendors in ordering  |                      |
|                      | of GIC structures in |                      |
|                      | MADT                 |                      |
+----------------------+----------------------+----------------------+
| 6.0 Errata           | 1378 Duplication of  | duplicates of        |
|                      | table 5-155/156,     | Table 5-175 &        |
|                      | section mismatch in  | Table 5-180 removed; |
|                      | GIC redistributor    | Section 5.2.12.17    |
+----------------------+----------------------+----------------------+
| 6.0 Errata           | 1374 section         | Tab                  |
|                      | mismatch: \_CCA      | le 6-189/Table 6-193 |
|                      | method belongs to    |                      |
|                      | section 6.2 Device   |                      |
|                      | Configuration        |                      |
|                      | Objects?             |                      |
+----------------------+----------------------+----------------------+
| 6.0 Errata           | 1372 Fix             | Section 17.2.1,      |
|                      | inconsistency for    | Section 17.3.2       |
|                      | \_PXM method in      |                      |
|                      | section 17           |                      |
+----------------------+----------------------+----------------------+
| 6.0 Errata           | 1368 Various errata  | Section 18.3.1,      |
|                      | fixes and            | .Section 18.3.2.7.1, |
|                      | clarifications in    | Section 18.5.1,      |
|                      | chapter 18 APEI      | Section 18.6.1,      |
|                      |                      | Section 18.6.2 ,     |
|                      |                      | Section 18.6.4       |
+----------------------+----------------------+----------------------+
| 6.0 Errata           | 1361 Clarify \_PIC   | Section 5.8.1        |
|                      | Method on ARM        |                      |
+----------------------+----------------------+----------------------+
| 6.0 Errata           | 1289 replace use of  | Throughout           |
|                      | the term "BIOS" with |                      |
|                      | more accurate        |                      |
|                      | descriptions         |                      |
+----------------------+----------------------+----------------------+
| 6.0 Errata           | 1154 Ensure that     | Section 15.4         |
|                      | ACPI and UEFI specs  |                      |
|                      | agree on the         |                      |
|                      | treatment of "holes" |                      |
|                      | in the memory map    |                      |
+----------------------+----------------------+----------------------+
| 6.0                  | 1370 Changes needed  | Section 16.3.4       |
|                      | for ACPI 6.0:        |                      |
|                      | persistent memory S4 |                      |
|                      | behavior             |                      |
+----------------------+----------------------+----------------------+
| 6.0                  | 1359 Vendor Range    | Table 15-374         |
|                      | for E820 Address     |                      |
|                      | Types and UEFI       |                      |
|                      | memory Types         |                      |
+----------------------+----------------------+----------------------+
| 6.0                  | 1354 Disambiguation  | Section 5.7.4        |
|                      | of \_REV             |                      |
+----------------------+----------------------+----------------------+
| 6.0                  | 1343 Comments        | Section 18.6.2;      |
|                      | against v6.0 Final   | Section 18.6.4       |
|                      | Draft                |                      |
+----------------------+----------------------+----------------------+
| 6.0                  | 1340 comment against | Section 8.4.4.3.4    |
|                      | the Final Draft:     |                      |
|                      | Minor errata in      |                      |
|                      | register fields of   |                      |
|                      | LPI example          |                      |
+----------------------+----------------------+----------------------+
| 6.0                  | 1332 Fixes for ACPI  | Table 5-37;          |
|                      | 6.0 Draft March 2    | Section              |
|                      |                      |  5.2.25.2Table 5-132 |
+----------------------+----------------------+----------------------+
| 6.0                  | 1328 ACPI 6.0 Draft  | Table 5-62           |
|                      | feedback - Mantis    |                      |
|                      | 1228                 |                      |
+----------------------+----------------------+----------------------+
| 6.0                  | 1337 Missing         | Section 6.4.3.5.4    |
|                      | reference in         |                      |
|                      | Extended Address     |                      |
|                      | Space Descriptor     |                      |
|                      | Definition, Section  |                      |
|                      | 6.4.3.5.4            |                      |
+----------------------+----------------------+----------------------+
| 6.0                  | 1333 ACPI 6.0 March2 | NFIT throughout      |
|                      | Draft Feedback -     |                      |
|                      | Bits and NFIT        |                      |
|                      | related              |                      |
+----------------------+----------------------+----------------------+
| 6.0                  | 1329 ACPI 6.0 Feb 18 | throughout           |
|                      | Draft - Follow       |                      |
|                      | consistent notation  |                      |
|                      | for Bits and Bytes   |                      |
|                      | ranges               |                      |
+----------------------+----------------------+----------------------+
| 6.0                  | 1327 ACPI 6.0 Feb 18 | NFIT throughout      |
|                      | draft feedback -     |                      |
|                      | NFIT related         |                      |
+----------------------+----------------------+----------------------+
| 6.0                  | 1324 ACPI 6.0 Feb 5  | Section 5.2;         |
|                      | Draft1 Feeback2 -    | Se                   |
|                      | Mantis 1250          | ction 5.2.25;;Sectio |
|                      |                      | n 6.1.1Section 5.6.6 |
+----------------------+----------------------+----------------------+
| 6.0                  | 1320 ACPI 6.0 Feb 5  | Section 5.2;         |
|                      | Draft1 Feedback -    | Se                   |
|                      | Mantis 1250          | ction 5.2.25;;Sectio |
|                      |                      | n 6.1.1Section 5.6.6 |
+----------------------+----------------------+----------------------+
| 6.0                  | 1319 Comment against | Se                   |
|                      | ACPI 6.0 Draft 1     | ction 19.1;Section 1 |
|                      | concerning Mantis    | 9.6.3;Section 19.6.5 |
|                      | 1279                 | ;Section 19.6.26;;Se |
|                      |                      | ction 19.6.31;Sectio |
|                      |                      | n 19.6.60;Section 19 |
|                      |                      | .6.61Section 19.6.68 |
|                      |                      | - Section 19.6.74;   |
|                      |                      | Section 19.6.78Secti |
|                      |                      | on 19.6.85Section 19 |
|                      |                      | .6.86Section 19.6.92 |
+----------------------+----------------------+----------------------+
| 6.0                  | 1312 Add USB-C       | Tabl                 |
|                      | Connection support   | e 9-293;Section 9.14 |
|                      | to \_UPC             |                      |
+----------------------+----------------------+----------------------+
| 6.0                  | 1306 New ACPI        | Table 5-33           |
|                      | Version Placeholder  |                      |
+----------------------+----------------------+----------------------+
| 6.0                  | 1302 Errata on       | Section 6.2.11.2     |
|                      | reference in section |                      |
|                      | 6.2.11.2             |                      |
|                      | Platform-Wide OSPM   |                      |
|                      | Capabilities         |                      |
+----------------------+----------------------+----------------------+
| 6.0                  | 1294 Typo in section | Section 5.7.2        |
|                      | 5.7.2: "Section"     |                      |
|                      | used when "Table"    |                      |
|                      | was meant            |                      |
+----------------------+----------------------+----------------------+
| 6.0                  | 1293 Reserve "STAO"  | Table 5-30           |
|                      | and "XENV" table     |                      |
|                      | signatures           |                      |
+----------------------+----------------------+----------------------+
| 6.0                  | 1292 A Missing space | Section 2.4          |
|                      | in first paragraph   |                      |
|                      | of Section 2.4       |                      |
+----------------------+----------------------+----------------------+
| 6.0                  | 1284 Battery ACPI    | Section 5-184        |
|                      | ECR                  |                      |
|                      |                      | Section 1            |
|                      |                      | 0.2.2.7;Table 10-329 |
|                      |                      | ;Section             |
|                      |                      |  10.2.2;Table 10-331 |
+----------------------+----------------------+----------------------+
| 6.0                  | 1282 AML: Improve    | Section              |
|                      | Disassembly of       |  19.6.44;Section 20. |
|                      | Control Method       | 2.5.2;Section 20-440 |
|                      | Invocations          |                      |
+----------------------+----------------------+----------------------+
| 6.0                  | 1281 ASL Printf and  | S                    |
|                      | Fprintf Debug        | ection 19.2.5;Sectio |
|                      | MacrosTabl           | n 19.2.6;Section 19. |
|                      | e 10-331Table 10-331 | 3.4;Section 19.3.5.2 |
|                      |                      | ;Section 19.3;Sectio |
|                      |                      | n 19.4;Section 19.6. |
|                      |                      | 52;Section 19.6.107; |
+----------------------+----------------------+----------------------+
| 6.0                  | 1280 ASL Helper      | Section 1            |
|                      | Macro for \_PLD      | 9.2.6;Section 19.3.4 |
|                      | (Physical Location   | ;Section 19.3.5.2;Se |
|                      | of Device) - ToPLD() | ction 19.4;Section 1 |
|                      |                      | 9.5;Section 19.6.140 |
+----------------------+----------------------+----------------------+
| 6.0                  | 1279 ASL Extensions  | Se                   |
|                      | for Symbolic         | ction 19.1;Section 1 |
|                      | Operators and        | 9.6.3;Section 19.6.5 |
|                      | Expressions (ASL     | ;Section 19.6.26;;Se |
|                      | 2.0)                 | ction 19.6.31;Sectio |
|                      |                      | n 19.6.60;Section 19 |
|                      |                      | .6.61Section 19.6.68 |
|                      |                      | - Section 19.6.74;   |
|                      |                      | Section 19.6.78Secti |
|                      |                      | on 19.6.85Section 19 |
|                      |                      | .6.86Section 19.6.92 |
+----------------------+----------------------+----------------------+
| 6.0                  | 1265 Missing word in | Figure 1-1           |
|                      | figure 1-1           |                      |
+----------------------+----------------------+----------------------+
| 6.0                  | 1264 Device Power    | Section 2.3;Section  |
|                      | Management           | 2.3.1;Section 3.3.1; |
|                      | Clarifications       | Section 3.3;Sectio   |
|                      |                      | n 3.4Section 3.4.2Se |
|                      |                      | ction 3.4.3Section 3 |
|                      |                      | .4.3Section 3.4.4x); |
|                      |                      | Section 7;           |
|                      |                      | Sect                 |
|                      |                      | ion 7.1Section 7.2x; |
|                      |                      | Section 7.3          |
+----------------------+----------------------+----------------------+
| 6.0                  | 1262 New Thermal     | Table 5-184;Section  |
|                      | Zone Objects         |  11.1.5.1;Section 11 |
|                      |                      | .4.8;Section 11.4.21 |
+----------------------+----------------------+----------------------+
| 6.0                  | 1261 \_OSC, add      | Table 6-200          |
|                      | OS-->Platform        |                      |
|                      | information to       |                      |
|                      | communicate >16      |                      |
|                      | p-states are         |                      |
|                      | supported            |                      |
+----------------------+----------------------+----------------------+
| 6.0                  | 1258 Standby Thermal | Section 11.4.5       |
|                      | Trip                 |                      |
+----------------------+----------------------+----------------------+
| 6.0                  | 1253 Clarification   | Secti                |
|                      | of S5 (Soft-Off) and | on 2.4;Section 3.9.4 |
|                      | S1~S4 Sleeping       | ;Section 4.7;Section |
|                      | States               |  4.8.2.3;Section 4.8 |
|                      |                      | .3.2.1;Section 7.3.1 |
+----------------------+----------------------+----------------------+
| 6.0                  | 1252 Incorrect       | Section 3            |
|                      | Indentation in first |                      |
|                      | page of Section 3    |                      |
+----------------------+----------------------+----------------------+
| 6.0                  | 1250 Support for     | Section 5.2;         |
|                      | Non-Volatile Memory  | Se                   |
|                      | Firmware Interfaces  | ction 5.2.25;;Sectio |
|                      |                      | n 6.1.1Section 5.6.6 |
+----------------------+----------------------+----------------------+
| 6.0                  | 1241 PCC and level   | Section 1            |
|                      | interrupts for HW    | 4.1.2;Section 14.1.5 |
|                      | reduced platforms    |                      |
+----------------------+----------------------+----------------------+
| 6.0                  | 1232 Deprecate       | Table 5-46           |
|                      | Processor Keyword    | ;Table 5-52;Section  |
|                      |                      | 5.2.12.10;Section 5. |
|                      |                      | 2.12.12;Section 8.4; |
|                      |                      | ;Section 11          |
|                      |                      | .7.1;Section 11.7.2; |
|                      |                      | ;Section 19.6        |
|                      |                      | .30;Section 19.6.108 |
+----------------------+----------------------+----------------------+
| 6.0                  | 1231 Adjust max      | Section 2.6          |
|                      | p-states             |                      |
+----------------------+----------------------+----------------------+
| 6.0                  | 1230 Adding Support  | Table 6-200;         |
|                      | for Faster Thermal   | Table 5-184          |
|                      | Sampling             | ;Section 11.4.17     |
|                      |                      | Section              |
|                      |                      | 11.4.22;Section 11.6 |
+----------------------+----------------------+----------------------+
| 6.0                  | 1229 Reserve IORT    | Table 5-29;          |
|                      | and support for ARM  | Table 5-45;          |
|                      | GICv3/4 ITS in MADT  | Section 5.2.12.18    |
+----------------------+----------------------+----------------------+
| 6.0                  | 1206 Clarify         | Section 6.1;Sectio   |
|                      | \_HID/_CID/_CLS      | n 6.1.5;Section 6.2x |
|                      | usage model          |                      |
+----------------------+----------------------+----------------------+
| 6.0                  | 1203 CPPC            | Section 8.4.7        |
|                      | heterogeneous        | ;Section 8.4.7.1.10; |
|                      | performance          |                      |
|                      | capabilities         |                      |
+----------------------+----------------------+----------------------+
| 6.0                  | 1197: MADT           | Table 5-60           |
|                      | Efficiency Classes   |                      |
|                      | and wording change   |                      |
|                      | for MP Parking       |                      |
|                      | update               |                      |
+----------------------+----------------------+----------------------+
| 6.0                  | 1176 FADT Hypervisor | Table 5-33           |
|                      | Vendor               |                      |
|                      | Identification       |                      |
|                      | Support              |                      |
+----------------------+----------------------+----------------------+
| 6.0                  | 1171 Extend Address  | Ta                   |
|                      | Ranger Types and     | ble 5-37;Section 6.4 |
|                      | UEFI Memory Type to  | .3.5.4.1;Section 15; |
|                      | comprehend           | Table                |
|                      | persistent memory.   |  15-379,Section 15.4 |
|                      |                      |                      |
|                      |                      | Table 15-380         |
+----------------------+----------------------+----------------------+
| 6.0                  | 1152 Support for     | Section 7.3.25 and   |
|                      | Platform-specific    | Section 7.3.26 t;    |
|                      | device reset         | **Table 7-255**      |
|                      |                      | Table 7-256          |
+----------------------+----------------------+----------------------+
| 6.0                  | 1132 Generic         | Table 5-183; Add new |
|                      | Button(s)            | Section 9.19 and     |
|                      | Abstraction          | following.           |
+----------------------+----------------------+----------------------+
| 6.0                  | 1125 ACPI Low Power  | Section              |
|                      | Idle Table (LPIT)    | 5.6.7;Section 5.6.8; |
|                      | and \_LPD proposal   | Table 6-200;         |
|                      |                      | Sectio               |
|                      |                      | n 7.1;Section 7.2.5; |
|                      |                      | Se                   |
|                      |                      | ction 7.4.2.1;Sectio |
|                      |                      | n 8.4;Section 8.4.1; |
|                      |                      | Section 8.           |
|                      |                      | 4.2;Section 8.4.2.1; |
|                      |                      | Section 8.4.3.1      |
+----------------------+----------------------+----------------------+
| 5.1 Errata           | 1265 Missing word in | Figure 1-1           |
|                      | figure 1-1           |                      |
+----------------------+----------------------+----------------------+
| 5.1 Errata           | 1252 Incorrect       | Section 3            |
|                      | Indentation in first |                      |
|                      | page of Section 3    |                      |
+----------------------+----------------------+----------------------+
| 5.1 Errata           | 1243 Clarify whether | Section 5.2.9;       |
|                      | or not the FACS is   | Table 5-33           |
|                      | optional or not      |                      |
+----------------------+----------------------+----------------------+
| 5.1 Errata           | 1233 Fix broken Link | Section 6.1.3        |
|                      | and Example for      |                      |
|                      | \_CLS                |                      |
+----------------------+----------------------+----------------------+
| 5.1 Errata           | 1228 Present GIC     | Table 5-62           |
|                      | version in MADT      |                      |
|                      | table                |                      |
+----------------------+----------------------+----------------------+
| 5.1 Errata           | 1196 Table reference | Section 9.9.3.2      |
|                      | in Section 9.8.3.2   |                      |
|                      | is Incorrect         |                      |
+----------------------+----------------------+----------------------+
| 5.1 Errata           | 1193 Parking         | Section 5.2.12.14;   |
|                      | protocol field link  |                      |
|                      | is incorrect         | Table 5-60           |
+----------------------+----------------------+----------------------+
| 5.1 Errata           | 1190 Table           | Table 18-383;        |
|                      | references in        | Table 18-385         |
|                      | Section 18 - ACPI    |                      |
|                      | Platform Error       |                      |
|                      | Interfaces (APEI)    |                      |
|                      | are incorrect        |                      |
+----------------------+----------------------+----------------------+
| 5.1 Errata           | 1189 \_CCA attribute | Section 6.2.17       |
|                      | default value        |                      |
|                      | description does not |                      |
|                      | work for ARM systems |                      |
+----------------------+----------------------+----------------------+
| 5.1                  | 1181 MADT GICC table | Table 5-61;          |
|                      | definition is wrong  | 5.2.12.14            |
+----------------------+----------------------+----------------------+
| 5.1                  | 1180 FADT minor      | 5-34                 |
|                      | version byte length  |                      |
|                      | is wrong             |                      |
+----------------------+----------------------+----------------------+
| 5.1                  | 1179 Errors in GTDT  | 5.2.24,              |
|                      | Section of 5.1 draft | 5.2.24.1;Tables      |
|                      |                      | 5-115, 5-118, 5-121, |
|                      |                      | 5-122                |
+----------------------+----------------------+----------------------+
| 5.1                  | 1175 Bad section     | 19.2.3               |
|                      | reference in ACPI    |                      |
|                      | 5.1                  |                      |
+----------------------+----------------------+----------------------+
| 5.1                  | 1164 Modifications   | 6.1.5                |
|                      | to UEFI Forum        |                      |
|                      | ownership of PNP ID  |                      |
|                      | and ACPI ID Registry |                      |
+----------------------+----------------------+----------------------+
| 5.1                  | 1161 Misc typos in   | 5.2.1.6;             |
|                      | draft documents      | 5.2.16               |
|                      |                      | .4;5.2.24;5.2.12.14; |
|                      |                      | 5.2.24.1.1; Table    |
|                      |                      | 5-74;Table           |
|                      |                      | 5-115-116;Table      |
|                      |                      | 5-118-119; Table     |
|                      |                      | 5-121; Table 5-61;   |
|                      |                      | 5-61 8.4.5.1,        |
|                      |                      | 8.4.5.1.2.3 Table    |
|                      |                      | 6-162, Table 8-229;  |
|                      |                      | RM duplicates from   |
|                      |                      | 11                   |
|                      |                      | 23/1130:8.4.5.1.31.1 |
+----------------------+----------------------+----------------------+
| 5.1                  | 1160 ACPI 5.1 draft  | 6.2.5;Was Table      |
|                      | corrections related  | 5-133 & 6-142        |
|                      | to \_DSD (SEE 1126   | now-->5-148 & 6-157  |
|                      | BELOW)               |                      |
+----------------------+----------------------+----------------------+
| 5.1                  | 1157 Reserve ACPI    | Table 5-31           |
|                      | Low Power Idle Table |                      |
|                      | Signature "LPIT"     |                      |
+----------------------+----------------------+----------------------+
| 5.1                  | 1155 Updates to      | Table 5-63, 5-64     |
|                      | M1133 MADT           |                      |
+----------------------+----------------------+----------------------+
| 5.1                  | 1151 Bug in ASL      | PRT3 code example    |
|                      | example code         | following Figure     |
|                      |                      | 9-49                 |
+----------------------+----------------------+----------------------+
| 5.1                  | 1149 GTDT changes    | 5.2.24, 5.24.1x      |
|                      | for new GT           |                      |
|                      | Configurations       |                      |
+----------------------+----------------------+----------------------+
| 5.1                  | 1136 Add a           | Table 5-119 Device   |
|                      | Notification Type    | Object               |
|                      | for System Resource  | Notifications,       |
|                      | Affinity Change      |                      |
|                      | Event                | new 17.2.2           |
+----------------------+----------------------+----------------------+
| 5.1                  | 1134 FADT changes    | Table 5-34, 5-36,    |
|                      | for PSCI Support on  | New table 5-37       |
|                      | ARM platforms        |                      |
+----------------------+----------------------+----------------------+
| 5.1                  | 1135 PCC Doorbell    | 14.1.1, 14.1.2-4,    |
|                      | Protocol for         | 14.2.1-2, 14.3-4     |
|                      | HW-Reduced Platforms |                      |
+----------------------+----------------------+----------------------+
| 5.1                  | 1133 MADT Updates    | 5.2.12.15-17, Table  |
|                      | for new GICs         | 5-43, 5.2.12 table   |
|                      |                      | 5-45, 5-60, 5-61,    |
|                      |                      | 5-63, 5-66           |
+----------------------+----------------------+----------------------+
| 5.1                  | 1131 Per-device      | 6.2, 6.2.16; Was     |
|                      | Cache-coherency      | Table 6-142-->Table  |
|                      | Attribute            | 6-153                |
+----------------------+----------------------+----------------------+
| 5.1                  | 1126 Add \_DSD       | Was Table 5-133 &    |
|                      | Predefined Object--  | 6-142 now-->5-148 &  |
|                      | "DeviceSpecific      | 6-157                |
|                      | Data" properties     |                      |
+----------------------+----------------------+----------------------+
| 5.1                  | 1123 CPPC            | Tables 5-126, 8.4.5, |
|                      | Performance Feedback | 8.4.5.1x             |
|                      | Counter Change       |                      |
|                      |                      | 8.4.5.1,             |
|                      | 1130 CPPC2           | 8.4.5.1.3.1-4; Was   |
|                      |                      | Table 8-218-->8-229  |
|                      | [o                   |                      |
|                      | verlapping/duplicate |                      |
|                      | tickets]             |                      |
+----------------------+----------------------+----------------------+
| 5.1                  | 1116 Add x2APIC and  | 6.2.10               |
|                      | GIC structure for    |                      |
|                      | \_MAT method         |                      |
+----------------------+----------------------+----------------------+
| 5.0 B                | 1145 Support GICs in | 5.2.16 5.2. new      |
|                      | proximity domain     | section 16.4 new     |
|                      |                      | tables, 6.2.13 Table |
|                      |                      | 5-65                 |
+----------------------+----------------------+----------------------+
| 5.0 B                | 1144 Fix the gap for | 5.6.6, new tables:   |
|                      | Notify value         | Table 5-132, 5-133   |
|                      | description          |                      |
+----------------------+----------------------+----------------------+
| 5.0 B                | 1142 Error Source    | 18.3.2.6.2, 18.4,    |
|                      | Notifications        | Table 18-290         |
+----------------------+----------------------+----------------------+
| 5.0 B                | 1117 Move            | 1.10, 5.2.4,         |
|                      | http:/               | 5.2.22.3, 5.2.24,    |
|                      | /acpi.info/links.htm | 5.6.7,9.8.3.2, 13,   |
|                      | content to UEFI      | 13.2.2 A.2.4, A.2.5; |
|                      | Forum Website        | Tables 5-31, 5-60,   |
|                      |                      | 5-133                |
+----------------------+----------------------+----------------------+
| 5.0 B                | 1113 Typos in ACPI   | Table 6-184          |
|                      | 5.0a                 |                      |
+----------------------+----------------------+----------------------+
| 5.0 B                | 1148 Inconsistent    | Was Table            |
|                      | BIX object           | 10-234-->10-250      |
|                      | description/example  |                      |
+----------------------+----------------------+----------------------+
| 5.0 B                | 1143 Typos in ACPI   | 6.1.8, 8.4.1         |
|                      | 5.0a                 |                      |
+----------------------+----------------------+----------------------+
| 5.0 B                | 1102 Clarify Use of  | 3.11.1, 4.1, 9.10    |
|                      | GPE Block Devices in |                      |
|                      | Hardware-Reduced     |                      |
|                      | ACPI                 |                      |
+----------------------+----------------------+----------------------+
| 5.0 B                | Mantis 1114 Lack of  | 6.3.7                |
|                      | description on Bit 4 |                      |
|                      | of \_STA             |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 51 incorrect    | Table 19-322         |
|                      | type information     |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 50 Misspelling  | 3.10                 |
|                      | of "management"      |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 49 Updated      | 19.5.29              |
|                      | description of       |                      |
|                      | DerefOf to specify   |                      |
|                      | behavior when        |                      |
|                      | attempt is made to   |                      |
|                      | de-reference a       |                      |
|                      | reference (via       |                      |
|                      | Index) to a NULL     |                      |
|                      | (empty) package      |                      |
|                      | element.             |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 48 Text changes | 4.8.1.4, 4.8.2.1,    |
|                      | to change PM Timer   | 4.8.3.3, 5.2.9       |
|                      | from required to     |                      |
|                      | optional             |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 46 Figure 5-29  | Fig 5-29             |
|                      | is a printer killer  |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 45 Typos in     | Fig 5-30             |
|                      | Figure 5-30          |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 44 Link issues  | Table 5-133          |
|                      | in table 5-133       |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 43 Invalid      | 6.5.4                |
|                      | AddressSpaced        |                      |
|                      | keywords in example  |                      |
|                      | ASL code, orphan     |                      |
|                      | \_REG                |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 42 Serious bug  | 6.2.10.4             |
|                      | in ASL example code  |                      |
|                      | for \_OSC            |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 41 Fix problems | 14.5                 |
|                      | with PCC address     |                      |
|                      | space description    |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 40 Issues with  | 9.18.3, 9.18.4       |
|                      | \_GRT and \_SRT      |                      |
|                      | Buffer description   |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 39              | Table 8-206          |
|                      | Clarification needed |                      |
|                      | for \_CST            |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 38 Incorrect    | 6.4.3.7              |
|                      | field name in        |                      |
|                      | "Generic Register    |                      |
|                      | Descriptor".         |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 37              | 8.4.5.1.2.1-2        |
|                      | Clarifications for   |                      |
|                      | \_CPC method         |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 36 Restore      | 19.1.3               |
|                      | legality of          |                      |
|                      | module-level         |                      |
|                      | executable AML code. |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 35 ASL grammar: | 19.1                 |
|                      | "UserTerm" is        |                      |
|                      | confusing            |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 34 Description  | 9.8.2.1.1            |
|                      | of \_GTM has a bad   |                      |
|                      | line with very large |                      |
|                      | font                 |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 33 Missing      | 8.4.5.1              |
|                      | information in \_CPC |                      |
|                      | description          |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira3 2 Error in     | 6.5.4                |
|                      | description of \_REG |                      |
|                      | method               |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 31 Clarify      | 6.4.3.8.2            |
|                      | length field for     |                      |
|                      | Serial resource      | Table 6-190          |
|                      | descriptor           |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 30 Argument     | 19.5.41,19.5.101     |
|                      | descriptions in      |                      |
|                      | incorrect order for  |                      |
|                      | resource descriptors |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 29 Issues with  | 19.1, 19.5           |
|                      | memory descriptors   |                      |
|                      | (grammar and macros) |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 28 Problems     | 19.1.8               |
|                      | with ASL grammar     |                      |
|                      | entry for            |                      |
|                      | DWordMemory          |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 27 Problems     | 6.1.7                |
|                      | with Unicode         |                      |
|                      | description for      |                      |
|                      | \_MLS method         |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 26 Incorrect    | throughout           |
|                      | grammar for          |                      |
|                      | "32-bits" and        |                      |
|                      | "64-bits"            |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 25 Incorrect    | 19.2.5.4             |
|                      | table reference in   |                      |
|                      | 19.2.5.4             |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 24 Resource     | 6.4                  |
|                      | Descriptor tables -- |                      |
|                      | formatting issues    |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 23 Interrupt    | 6.4                  |
|                      | Descriptors: Wake    |                      |
|                      | bit should be split  |                      |
|                      | from Share bit       |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 22 ASL grammar  | 19.1.6               |
|                      | for ObjectType       |                      |
|                      | operator is          |                      |
|                      | incorrect            |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 21 ASL grammar  | 19.1.5               |
|                      | is missing           |                      |
|                      | description of type  |                      |
|                      | 6 opcodes            |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 20 Problems     | Table 5-31           |
|                      | with table 5-31      |                      |
|                      | (reserved ACPI table |                      |
|                      | signatures)          |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 19 Clarify      | B.5.4                |
|                      | description of \_BQC |                      |
|                      | method               |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 18 Fix for EC   | 5.2.15               |
|                      | OpRegion             |                      |
|                      | availability example |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 17 Clarify      | Table 5-97           |
|                      | meaning of BGRT      |                      |
|                      | status field         |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 16 Correction   | 9.14.1               |
|                      | to \_DSM example     |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 15 Clarify      | 9.15.1               |
|                      | \_DSM backward       |                      |
|                      | compatibility        |                      |
|                      | requirement and      |                      |
|                      | example              |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 14 Description  | 8.4.5.1              |
|                      | of \_CPC is missing  |                      |
|                      | definition of        |                      |
|                      | unsupported optional |                      |
|                      | registers            |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 13 Incorrect    | Table 5-133, 6.1.8   |
|                      | \_PLD name expansion |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 12 PLD          | 6.1.8                |
|                      | description needs    |                      |
|                      | clarification        |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 11 Errata       | 5.2.24,5.6.5.3       |
|                      | forwarded from HP    |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 10 More issues  | Table 5-133          |
|                      | with ACPI table      |                      |
|                      | 5-133                |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 7 Error in      | 19.5.41,19.5.101     |
|                      | QWordIO, ExtendedIO  |                      |
|                      | descriptions         |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 6 Appendix A is | Appendix A           |
|                      | now misnamed in ACPI |                      |
|                      | 5.0                  |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 5 PARTIAL--Need | 7.3, 7.3.3, 16.1,    |
|                      | group                | 16.1.6-7, fig. 7-204 |
|                      | agreement--Method    |                      |
|                      | \_GTS and \_BFS are  |                      |
|                      | unused, should be    |                      |
|                      | removed from ACPI    |                      |
|                      | spec.                |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 4 Table 5-133 - | Table 5-133          |
|                      | issues with \_Sx     |                      |
|                      | methods              |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 3 Issues with   | Table 5-133          |
|                      | predefined names     |                      |
|                      | table (table 5-133)  |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 2 Description   | Table 4-24           |
|                      | of new sleep control |                      |
|                      | register incorrect   |                      |
+----------------------+----------------------+----------------------+
| 5.0 A                | Jira 1 SystemCMOS    | Table 5-114,         |
|                      | keyword              | 5.5.2.4.1, 6.5.4     |
|                      | inconsistencies      | 19.,5.96, 9.15.1 -   |
|                      |                      | 2, 19.5.96, 20.2.5.2 |
+----------------------+----------------------+----------------------+
| 5.0                  | Ptec-002             | 5.2.6                |
|                      |                      |                      |
| Dec. 2, 2011         |                      |                      |
+----------------------+----------------------+----------------------+
| 5.0                  | MSFT-020 Enumeration | 7.2.7, 7.2.12,       |
|                      | Power Controls       |                      |
+----------------------+----------------------+----------------------+
| 5.0                  | MSFT-019 GTDT table  | 5.2.24               |
+----------------------+----------------------+----------------------+
| 5.0                  | MSFT_0018 Locking    | 5.7.5                |
|                      | Targets from AML     |                      |
+----------------------+----------------------+----------------------+
| 5.0                  | MSFT-0017 PLD        | 5.1.8                |
|                      | clarification for    |                      |
|                      | handhelf form        |                      |
|                      | factors              |                      |
+----------------------+----------------------+----------------------+
| 5.0                  | MSFT-0016 Extended   | 5.6.5.3              |
|                      | GPIO-signaled Event  |                      |
|                      | Numbers              |                      |
+----------------------+----------------------+----------------------+
| 5.0                  | MSFT-0015 (0.1) D3   | 7.2.1, 7.2.18        |
|                      | Cold Errata          | through 7.2.22       |
+----------------------+----------------------+----------------------+
| 5.0                  | MSFT-0014            | 5.2.23               |
+----------------------+----------------------+----------------------+
| 5.0                  | MSFT-0013_ADR for    | 6.2                  |
|                      | SIO                  |                      |
+----------------------+----------------------+----------------------+
| 5.0                  | MSFT-0012 ROM (Get   | 5.6.6, 9.16          |
|                      | ROM Data)            |                      |
+----------------------+----------------------+----------------------+
|                      | MSFT-010 Reserved    | 5.2.6                |
|                      | Table Signatures     |                      |
+----------------------+----------------------+----------------------+
| 5.0                  | MSFT-0009            | 9.18                 |
|                      | (0.                  |                      |
|                      | 4)TimeAndAlarmDevice |                      |
|                      | Modification         |                      |
+----------------------+----------------------+----------------------+
| 5.0                  | MSFT-0008            | 8.4.5                |
|                      | Collaborative        |                      |
|                      | Processor            |                      |
|                      | Performance Control  |                      |
+----------------------+----------------------+----------------------+
| 5.0                  | MSFT-0007 Platform   | Ch 14 (new)          |
|                      | Communications       |                      |
|                      | Channel added (new   |                      |
|                      | ch. 14)              |                      |
+----------------------+----------------------+----------------------+
| 5.0                  | MSFT-0007-0008       | (new) 14             |
|                      | -Platfor             |                      |
|                      | m_Communication_Chan |                      |
|                      | nel_and_CPPC_changes |                      |
+----------------------+----------------------+----------------------+
| 5.0                  | MSFT-0006 SPB        | 3.11.3, 5.5.2.4.5.x, |
|                      | Abstraction          | 6.4.3.8.2,           |
|                      |                      | 6.5.8,18.1.3,        |
|                      |                      | 18.1.6, 18.1.7,      |
|                      |                      | 18.5.44,             |
|                      |                      | 18.5x,19.2.5.2       |
+----------------------+----------------------+----------------------+
| 5.0                  | MSFT-0005 GPIO       | 5.5.2.4.x,5.6,       |
|                      | Abstraction          | 5.6.5.x, 6.4.3,      |
|                      |                      | 6.3.8.x, 18.5.51,    |
|                      |                      | 18.5.52, 18.5.89     |
+----------------------+----------------------+----------------------+
| 5.0                  | MSFT-0004 (0.2)      | 6.4.2.9, 18.5.50     |
|                      | Fixed DMA Descriptor |                      |
+----------------------+----------------------+----------------------+
| 5.0                  | MSFT-0003 Device     | 6.1, 6.1.3, 6.1.5,   |
|                      | identification       | 6.1.6, 6.1.9         |
+----------------------+----------------------+----------------------+
| 5.0                  | MSFT-0002 Interrupt  | 5.2.11, 5.2.14-15    |
|                      | Descriptors for      |                      |
|                      | Generic Interrupt    |                      |
|                      | Controller           |                      |
+----------------------+----------------------+----------------------+
| 5.0                  | MSFT-0001 HW-reduced | 3.11.x, 4, 4.1.x,    |
|                      | ACPI                 | 4.3.7, 5.2.9,        |
|                      |                      | 5.2.9.1, 6.4.2.1,    |
|                      |                      | 6.4.3.6, 7.2.11,     |
|                      |                      | 7.3.4, 9.6, 12,      |
|                      |                      | 12.1, 12.6, 12.11,   |
|                      |                      | 12.11.1, 15, 15.1.x, |
|                      |                      | 15.3, 15.3.1.x,      |
|                      |                      | 18.5.55, 18.5.57     |
+----------------------+----------------------+----------------------+
| 5.0                  | INTC-0014 Remove a   | A.2.3                |
|                      | line (reference) not |                      |
|                      | needed               |                      |
+----------------------+----------------------+----------------------+
| 5.0                  | INTC-0013            |                      |
+----------------------+----------------------+----------------------+
| 5.0                  | INTC-0012 fix AML    | 19.3                 |
|                      | opcode table         |                      |
+----------------------+----------------------+----------------------+
| 5.0                  | INTC-0011 fix table  | 18.6.x (tables)      |
|                      | offsets              |                      |
+----------------------+----------------------+----------------------+
| 5.0                  | INTC-0010 Update     | 18.5.88,             |
|                      | Constant             | 18.5.                |
|                      | Descriptions         | 89,18.5.104,18.5.136 |
+----------------------+----------------------+----------------------+
| 5.0                  | **I**\ NTC0009 RASF  | 5.2.20.x             |
+----------------------+----------------------+----------------------+
| 5.0                  | INTC-008             | 5.2.6                |
+----------------------+----------------------+----------------------+
| 5.0                  | INTC-006 Fixed       | 6.2.10.4             |
|                      | Example              |                      |
+----------------------+----------------------+----------------------+
| 5.0                  | INTC-005 Update      | 18.5.92              |
|                      | Package Description  |                      |
+----------------------+----------------------+----------------------+
| 5.0                  | INTC-004 Table       | 20, 21.x             |
|                      | Definition Language  |                      |
+----------------------+----------------------+----------------------+
| 5.0                  | INTC-003 MPST        | 6.1, 6.1.3,          |
|                      |                      | 6.1.5,6.1.6, 6.1.9   |
+----------------------+----------------------+----------------------+
| 5.0                  | INTC-002 EINJ        | 17.6.1, 17.6.3,      |
|                      |                      | 17.6.5               |
+----------------------+----------------------+----------------------+
| 5.0                  | INTC-001 (0.8)       | 5.2.20.4, 5.2.20.6   |
|                      | Firmware Performance |                      |
|                      | Data Table (FPDT)    |                      |
+----------------------+----------------------+----------------------+
| 5.0                  | INTC-001 Firmware    | 5.2.19- 5.2.20.6     |
|                      | Performance Data     |                      |
|                      | Table (FPDT) (0.4)   |                      |
+----------------------+----------------------+----------------------+
| 5.0                  | HP-0002 Additional   | 18.3.2.7             |
|                      | Hardware Error       |                      |
|                      | Notification Types   |                      |
+----------------------+----------------------+----------------------+
| 5.0                  | HP-0001 (0.2) BMC    | 5.6.5, 6.3.5         |
|                      | Requested Graceful   |                      |
|                      | Shutdown             |                      |
+----------------------+----------------------+----------------------+
| 5.0                  | ACPI4.0 \_DSM        | 9.14.1               |
|                      | function 0           |                      |
|                      | clarification        |                      |
+----------------------+----------------------+----------------------+
| 5.0                  | AMD-002 0.3 ROM (Get | B.3.3                |
|                      | ROM Data)            |                      |
+----------------------+----------------------+----------------------+
| 4.0a                 | Errata corrected and | 2.2                  |
| Apr. 2010            | clarifications       |                      |
|                      | added.               | 5.2.6                |
|                      |                      |                      |
|                      | Removed text         | 5.2.12.4             |
|                      | concerning           |                      |
|                      | government           | 5.2.18               |
|                      | requirement of       |                      |
|                      | mechanical off       | 5.5.2.4.3.1          |
|                      |                      |                      |
|                      | Clarified URL update | 5.6.5                |
|                      | document, Corrected  |                      |
|                      | section references   | 5.6.6                |
|                      | for APIC, SLIT, SRAT |                      |
|                      | in Table 5-5, Update | 5.6.7                |
|                      | URLs and reformated  |                      |
|                      | Table 5-6            | 6.4.2.8              |
|                      |                      |                      |
|                      | Corrected reference  | 6.4.3.5.1,2,3        |
|                      | to Interrupt Source  |                      |
|                      | Override Structure   | 6.5.7                |
|                      |                      |                      |
|                      | Corrected name for   | 8.4.3.4              |
|                      | CPEP table           |                      |
|                      |                      | 8.4.4.5              |
|                      | Corrected reference  |                      |
|                      | to SMBus, should be  | 8.4.5                |
|                      | IPMI                 |                      |
|                      |                      | 9.2.5                |
|                      | Clarified BusCheck   |                      |
|                      | and DeviceCheck      | 9.8.2.1.1            |
|                      | notifications in     |                      |
|                      | Table 5-53           | 9.10                 |
|                      |                      |                      |
|                      | Added link to        | 9.13                 |
|                      | non-ACPI Plug and    |                      |
|                      | Play ID reference    | 10.1.3.1             |
|                      | document             |                      |
|                      |                      | 10.2.2               |
|                      | Added missing \_ATT  |                      |
|                      | and \_GAI names,     | 10.2.1.1-2           |
|                      | Corrected            |                      |
|                      | page/section         | 10.2.2.8             |
|                      | references in Table  |                      |
|                      | 5-67                 | 10.2.2.9             |
|                      |                      |                      |
|                      | Corrected EndTag     | 10.3                 |
|                      | name value. Was      |                      |
|                      | 0x78, correct value  | 10.3.3               |
|                      | is 0x79 Table 6-33   |                      |
|                      |                      | 10.4                 |
|                      | Consumer/Producer    |                      |
|                      | bit is ignored       | 10.3.4               |
|                      | (Restored 2.0C       |                      |
|                      | change that had been | 10.4.1               |
|                      | lost)                |                      |
|                      |                      |                      |
|                      | Clarified use of     |                      |
|                      | \_GLK (Global Lock)  |                      |
|                      | object               |                      |
|                      |                      |                      |
|                      | Corrected definition |                      |
|                      | of \_TSD object      |                      |
|                      |                      |                      |
|                      | Corrected definition |                      |
|                      | of \_PSD object      |                      |
|                      |                      |                      |
|                      | Corrected table name |                      |
|                      | (CPEP)               |                      |
|                      |                      |                      |
|                      | Corrected "maximum   |                      |
|                      | positive adjustment" |                      |
|                      | value. Was 500%,     |                      |
|                      | correct value is     |                      |
|                      | 50%, Updated         |                      |
|                      | description of       |                      |
|                      | example – 300 to 400 |                      |
|                      | lux, Eliminated      |                      |
|                      | hardcoded package    |                      |
|                      | lengths in examples, |                      |
|                      | Changed "brightness" |                      |
|                      | to "highest ambient  |                      |
|                      | light value"         |                      |
|                      |                      |                      |
|                      | Corrected reference  |                      |
|                      | to \_IDE, should be  |                      |
|                      | \_GTM. Corrected     |                      |
|                      | table reference      |                      |
|                      |                      |                      |
|                      | Clarified GPE Block  |                      |
|                      | Device Description   |                      |
|                      |                      |                      |
|                      | Corrected \_PLD      |                      |
|                      | object examples      |                      |
|                      |                      |                      |
|                      | Repaired diagram     |                      |
|                      | that would not       |                      |
|                      | display properly     |                      |
|                      | Figure 10-2          |                      |
|                      |                      |                      |
|                      | Added missing \_BCT  |                      |
|                      | method to Table 10-3 |                      |
|                      |                      |                      |
|                      | Clarified that OEM   |                      |
|                      | Information field    |                      |
|                      | should contain NULL  |                      |
|                      | string if not        |                      |
|                      | supported in Table   |                      |
|                      | 10-4 &Table 10-5     |                      |
|                      |                      |                      |
|                      | Corrected            |                      |
|                      | description of \_BTM |                      |
|                      | arguments and return |                      |
|                      | value                |                      |
|                      |                      |                      |
|                      | Clarified            |                      |
|                      | description of \_BCT |                      |
|                      | return value         |                      |
|                      |                      |                      |
|                      | Corrected HID for    |                      |
|                      | Power Source device. |                      |
|                      | Was ACPI0003,        |                      |
|                      | correct value is     |                      |
|                      | ACPI0004             |                      |
|                      |                      |                      |
|                      | Corrected \_PIF      |                      |
|                      | example. First       |                      |
|                      | package element was  |                      |
|                      | a Buffer, should be  |                      |
|                      | Integer, Clarified   |                      |
|                      | that OEM Information |                      |
|                      | field should contain |                      |
|                      | NULL string if not   |                      |
|                      | supported Table      |                      |
|                      | 10-10                |                      |
|                      |                      |                      |
|                      | Corrected            |                      |
|                      | description of \_SHL |                      |
|                      | method Table 10-11   |                      |
|                      |                      |                      |
|                      | Clarified \_PRL      |                      |
|                      | return value, a list |                      |
|                      | of References        |                      |
|                      |                      |                      |
|                      | Corrected \_PMC      |                      |
|                      | example. First       |                      |
|                      | package element was  |                      |
|                      | a Buffer, should be  |                      |
|                      | Integer              |                      |
|                      |                      |                      |
|                      | Clarified that OEM   |                      |
|                      | Information field    |                      |
|                      | should contain NULL  |                      |
|                      | string if not        |                      |
|                      | supported Table      |                      |
|                      | 10-12                |                      |
+----------------------+----------------------+----------------------+
|                      | Removed "TODO" note. | 10.4.1               |
|                      | Updated example      |                      |
|                      |                      | 10.5                 |
|                      | Repaired diagram     |                      |
|                      | that would not       | 15.1                 |
|                      | display properly     |                      |
|                      | Figure 15-1          | 17.1                 |
|                      |                      |                      |
|                      | Corrected error      | 17.3.1               |
|                      | conditions from      |                      |
|                      | "fatal" to           | 17.3.2.6.1           |
|                      | "corrected           |                      |
|                      |                      | 17.3.2.6.2           |
|                      | Corrected several    |                      |
|                      | incorrect section    | 17.4                 |
|                      | references,          |                      |
|                      | Clarified number of  | 17.5.1.1             |
|                      | Generic Error Data   |                      |
|                      | Entry structures is  | 17.6.1               |
|                      | >=1 (not Zero)       |                      |
|                      |                      | 17.6.3               |
|                      | Clarified number of  |                      |
|                      | Generic Error Data   | 18.1.8               |
|                      | Entry structures is  |                      |
|                      | >=1 (not Zero)       | 18.5.44,89           |
|                      |                      |                      |
|                      | Added new section    | 18.5.101             |
|                      | clarifying SCI       |                      |
|                      | notification for     |                      |
|                      | generic error        |                      |
|                      | sources              |                      |
|                      |                      |                      |
|                      | Added new section    |                      |
|                      | describing Firmware  |                      |
|                      | First error handling |                      |
|                      |                      |                      |
|                      | Clarified purpose of |                      |
|                      | the codes Table      |                      |
|                      | 17-17                |                      |
|                      |                      |                      |
|                      | Added reference to   |                      |
|                      | table of             |                      |
|                      | COMMAND_STATUS codes |                      |
|                      | Table 17-23          |                      |
|                      |                      |                      |
|                      | Clarified purpose of |                      |
|                      | the command status   |                      |
|                      | codes in Table 17-27 |                      |
|                      | and the error type   |                      |
|                      | definitions in Table |                      |
|                      | 17-28                |                      |
|                      |                      |                      |
|                      | Added \_ATT resource |                      |
|                      | descriptor field     |                      |
|                      | name                 |                      |
|                      |                      |                      |
|                      | Clarified rules for  |                      |
|                      | Buffer vs. Integer   |                      |
|                      | return types from a  |                      |
|                      | field unit           |                      |
|                      |                      |                      |
|                      | Corrected            |                      |
|                      | section/page         |                      |
|                      | reference            |                      |
+----------------------+----------------------+----------------------+
| 4.0                  | Major specification  |                      |
|                      | revision. Clock      |                      |
| June 2009            | Domains, x2APIC      |                      |
|                      | Support, Logical     |                      |
|                      | Processor Idling,    |                      |
|                      | Corrected Platform   |                      |
|                      | Error Polling Table, |                      |
|                      | Maximum System       |                      |
|                      | Characteristics      |                      |
|                      | Table, Power         |                      |
|                      | Metering and         |                      |
|                      | Budgeting, IPMI      |                      |
|                      | Operation Region,    |                      |
|                      | USB3 Support in      |                      |
|                      | \_PLD, Re-evaluation |                      |
|                      | of \_PPC             |                      |
|                      | acknowledgement via  |                      |
|                      | \_OST, Thermal Model |                      |
|                      | Enhancements, \_OSC  |                      |
|                      | at \\_SB, Wake Alarm |                      |
|                      | Device, Battery      |                      |
|                      | Related Extensions,  |                      |
|                      | Memory Bandwidth     |                      |
|                      | Monitoring and       |                      |
|                      | Reporting, ACPI      |                      |
|                      | Hardware Error       |                      |
|                      | Interfaces, D3hot.   |                      |
+----------------------+----------------------+----------------------+
| 3.0b                 | Errata corrected and |                      |
|                      | clarifications       |                      |
| Oct. 2006            | added.               |                      |
+----------------------+----------------------+----------------------+
| 3.0a                 | Errata corrected and |                      |
| Dec. 2005            | clarifications       |                      |
|                      | added.               |                      |
+----------------------+----------------------+----------------------+
| 3.0                  | Major specification  |                      |
| Sept. 2004           | revision. General    |                      |
|                      | configuration        |                      |
|                      | enhancements.        |                      |
|                      | Inter-Processor      |                      |
|                      | power, performance,  |                      |
|                      | and throttling state |                      |
|                      | dependency support   |                      |
|                      | added. Support for > |                      |
|                      | 256 processors       |                      |
|                      | added. NUMA          |                      |
|                      | Distancing support   |                      |
|                      | added. PCI Express   |                      |
|                      | support added. SATA  |                      |
|                      | support added.       |                      |
|                      | Ambient Light Sensor |                      |
|                      | and User Presence    |                      |
|                      | device support       |                      |
|                      | added. Thermal model |                      |
|                      | extended beyond      |                      |
|                      | processor-centric    |                      |
|                      | support.             |                      |
+----------------------+----------------------+----------------------+
| 2.0c                 | Errata corrected and |                      |
| Aug. 2003            | clarifications       |                      |
|                      | added.               |                      |
+----------------------+----------------------+----------------------+
| 2.0b                 | Errata corrected and |                      |
| Oct. 2002            | clarifications       |                      |
|                      | added.               |                      |
+----------------------+----------------------+----------------------+
| 2.0a                 | Errata corrected and |                      |
| Mar. 2002            | clarifications       |                      |
|                      | added. ACPI 2.0      |                      |
|                      | Errata Document      |                      |
|                      | Revision 1.0 through |                      |
|                      | 1.5 integrated.      |                      |
+----------------------+----------------------+----------------------+
| ACPI 2.0 Errata Doc. | Errata corrected and |                      |
| Rev. 1.5             | clarifications       |                      |
|                      | added.               |                      |
+----------------------+----------------------+----------------------+
| ACPI 2.0 Errata Doc. | Errata corrected and |                      |
| Rev. 1.4             | clarifications       |                      |
|                      | added.               |                      |
+----------------------+----------------------+----------------------+
| ACPI 2.0 Errata Doc. | Errata corrected and |                      |
| Rev. 1.3             | clarifications       |                      |
|                      | added.               |                      |
+----------------------+----------------------+----------------------+
| ACPI 2.0 Errata Doc. | Errata corrected and |                      |
| Rev. 1.2             | clarifications       |                      |
|                      | added.               |                      |
+----------------------+----------------------+----------------------+
| ACPI 2.0 Errata Doc. | Errata corrected and |                      |
| Rev. 1.1             | clarifications       |                      |
|                      | added.               |                      |
+----------------------+----------------------+----------------------+
| ACPI 2.0 Errata Doc. | Errata corrected and |                      |
| Rev. 1.0             | clarifications       |                      |
|                      | added.               |                      |
+----------------------+----------------------+----------------------+
| 2.0                  | Major specification  |                      |
| Aug. 2000            | revision. 64-bit     |                      |
|                      | addressing support   |                      |
|                      | added. Processor and |                      |
|                      | device performance   |                      |
|                      | state support added. |                      |
|                      | Numerous             |                      |
|                      | multiprocessor       |                      |
|                      | workstation and      |                      |
|                      | server-related       |                      |
|                      | enhancements.        |                      |
|                      | Consistency and      |                      |
|                      | readability          |                      |
|                      | enhancements         |                      |
|                      | throughout.          |                      |
+----------------------+----------------------+----------------------+
| 1.0b                 | Errata corrected and |                      |
| Feb. 1999            | clarifications       |                      |
|                      | added. New           |                      |
|                      | interfaces added.    |                      |
+----------------------+----------------------+----------------------+
| 1.0a                 | Errata corrected and |                      |
| Jul. 1998            | clarifications       |                      |
|                      | added. New           |                      |
|                      | interfaces added.    |                      |
+----------------------+----------------------+----------------------+
| 1.0                  | Original Release.    |                      |
| Dec. 1996            |                      |                      |
+----------------------+----------------------+----------------------+
