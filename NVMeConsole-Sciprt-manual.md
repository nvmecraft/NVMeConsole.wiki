
NVMeConsole [Version 2.2.00] (c) Lallasoft Corporation. All rights reserved.
Make sure you have the latest version
https://lallasoft.net

> ListDevice

  Device ##  BDF        Vendor name                    Device name                    Driver name
  ---------- ---------- ------------------------------ ------------------------------ ------------------------------
  0            4:0.0    VMware                         NVMe SSD Controller            Standard NVM Express Controller
  1           19:0.0    VMware                         NVMe SSD Controller            Standard NVM Express Controller
  2           27:0.0    VMware                         NVMe SSD Controller            LallaNVMePin Device

> SelectDevice(2)
 2           27:0.0    VMware                         NVMe SSD Controller            LallaNVMePin Device

> import("dev", ".\lib\nvmedevice.ncs")
> CtrlProperty.List
 CAP_l    - 0x140100FF
 CAP_u    - 0x20
 VS       - 0x10000
 INTMS    - 0x0
 INTMC    - 0x0
 CC       - 0x460001
 CSTS     - 0x1
 NSSR     - 0x0
 AQA      - 0xF000F
 ASQ_l    - 0x37736000
 ASQ_u    - 0x2
 ACQ_l    - 0x3719F000
 ACQ_u    - 0x2
 CMBLOC   - 0x0
 CMBSZ    - 0x0
 BPINFO   - 0x0
 BPRSEL   - 0x0
 BPMBL_l  - 0x0
 BPMBL_u  - 0x0
 CMBMSC_l - 0x0
 CMBMSC_u - 0x0
 CMBSTS   - 0x0
 CMBEBS   - 0x0
 CMBSWTP  - 0x0
 NSSD     - 0x0
 CRTO     - 0x0
 PMRCAP   - 0x0
 PMRCTL   - 0x0
 PMRSTS   - 0x0
 PMREBS   - 0x0
 PMRSWTP  - 0x0
 PMRMSCL  - 0x0
 PMRMSCU  - 0x0
>