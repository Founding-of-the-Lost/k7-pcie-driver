# k7-pcie-driver

A minimal Windows kernel driver (`mcpubar.sys`) and command-line client (`mcpupcie.exe`) for the MCPU PCIe card,
a Kintex-7 board running the endpoint from [k7-pcie-endpoint](https://github.com/Founding-of-the-Lost/k7-pcie-endpoint).
The driver gives user mode bounded 32-bit access to the card's 4 KB BAR0. If the card supports DMA, the driver
also allocates one DMA buffer, points the card's hardware address fence at it, and lets user mode copy data out
of it. The card can never be told to write anywhere else. It is a plain WDM driver in C, built with mingw-w64,
and test-signed only.

## Status
- **Driver 1.3.9.0 (this source)** fixes the surprise-removal teardown (see DMA safety). **Hardware-tested 2026-12-24**
  on Windows 11 with the k7-pcie-endpoint Gen1 x4 image: C11 replays byte-identical, all MMIO and DMA tests pass,
  a 50x DMA soak passes, device disable/enable (teardown) followed by another DMA test passes, and the System log
  shows no WHEA or PCI errors. The SCN2 (1 GB change-filter) path was not rerun; it is unchanged from 1.3.8.0.
- **Driver 1.3.8.0** was used in hardware on Windows 11 with the 1 GB change-filter image
  (SCN2 DMA ring, 2026-12-09): 1000/1000 frames byte-identical, 0 fence violations, no DMA or IOMMU errors in the
  System log.
- Its **SCN1 path** (the 256 KB DMA buffer used by the k7-pcie-endpoint image) is the code from driver 1.2.1.0,
  which passed all MMIO and DMA tests on 2026-12-08. In 1.3.8.0 that path only changed to use a stored buffer size.
  On 2026-12-22, 1.3.8.0 passed the full SCN1 test batch (MMIO and DMA) against the Gen1 x4 endpoint image.
- Test-signed only. It is not production-signed and is not meant for machines you care about.

## Hardware and OS
- The MCPU card (PCI ID **10EE:7021**), with an image from k7-pcie-endpoint (SCN1) or mcpu-change-filter (SCN2).
- Windows 10/11 x64, with test signing enabled (see below). Tested on Windows 11.
- A Linux or WSL machine with mingw-w64 to build.

## What it exposes
Device: `\\.\McpuBar0`. Only SYSTEM and Administrators can open it (set in the INF), only one handle at a time,
and only one card per machine.

| IOCTL | Code | What it does |
|---|---|---|
| `IOCTL_MCPU_INFO` | 0x802 | BAR0 physical address, length, mapped flag. |
| `IOCTL_MCPU_READ32` | 0x800 | Read 1-1024 aligned 32-bit words inside BAR0. |
| `IOCTL_MCPU_WRITE32` | 0x801 | Write 1-1024 aligned 32-bit words inside BAR0. Writes that touch **0x440-0x44F** (DMA fence registers) are refused. |
| `IOCTL_MCPU_READWIDE` | 0x803 | Read with 8/16/32-byte CPU loads (one PCIe read per load), only in BAR0 0x600-0xFFF and only if the card reports multi-DWORD read support. Older images answer such reads with an error, so the check runs every time. |
| `IOCTL_MCPU_DMA_INFO` | 0x804 | DMA buffer bus address and size, armed flag, setup status, card fence status and operation count. |
| `IOCTL_MCPU_DMA_COPY` | 0x805 | Copy a range of the DMA buffer to the caller (after a full memory fence). |
| `IOCTL_MCPU_DMA_DIRTY` | 0x806 | SCN1 only: copy the change list and the changed 64-byte lines. |

Function codes shown; all use device type 0x8337 and `METHOD_BUFFERED`, except DMA_COPY / DMA_DIRTY (`METHOD_OUT_DIRECT`). The DMA buffer is never mapped into user space; user mode only gets copies.
The exact request and reply structures are at the top of `mcpubar.c`.

## DMA safety
The card is a bus master, so a bug could let it write anywhere in RAM. The design limits that:
1. **Hardware fence.** The card only writes inside one window, set by base and size registers at BAR0 0x440-0x44F.
   Bursts outside it are dropped and counted.
2. **Only the driver sets the fence.** User-mode writes to 0x440-0x44F are refused.
3. **Arm only after checks.** At start the driver first disarms the card, allocates the buffer (32-bit, page-aligned,
   below 4 GB), enables bus mastering, programs the fence, reads it back, and arms only if everything matches.
4. **Disarm before free.** On stop and remove, the driver disarms the card and waits (bounded) until
   it is idle, and only then frees the buffer.
   **Surprise removal (fixed in 1.3.9.0):** up to 1.3.8.0 the driver freed the buffer without disarming first, on the
   assumption that the card was gone. 1.3.9.0 always attempts the disarm (it stops at once if the card answers
   0xffffffff) and then clears Bus Master Enable before freeing, so a card that is still running cannot write.
   The normal disable/enable teardown was hardware-tested; a real surprise removal was not. Do not hot-unplug the card.
5. **IOMMU (1.3.8.0).** The INF opts the device into Windows DMA remapping (`DMA Management\RemappingSupported`,
   Windows 11 24H2 and later). With an IOMMU the card can reach only memory mapped through the driver's DMA adapter.

SCN1 vs SCN2 (detected from the magic word at BAR0 0x400):
- **SCN1** (k7-pcie-endpoint): one fixed 276 KB buffer (256 KB image, 16 KB change list, sequence word).
- **SCN2** (mcpu-change-filter): a ring of 64 KB to 4 MB (the largest the driver can get) plus a 4 KB status page.
  User mode may write 0x450, the ring read pointer. That is flow control only; the fence does not depend on it.
  Disarm repeats until the card confirms, and also works if the card's DDR3 clock domain has stopped.

Bus mastering is switched on through config-space read/write IRPs, because the Windows PCI driver refused the
`BUS_INTERFACE_STANDARD` query for this device.

## Build (Linux or WSL)
```
sudo apt install gcc-mingw-w64-x86-64     # or your distribution's mingw-w64 package
bash build.sh                             # writes out/mcpubar.sys, out/mcpupcie.exe, out/mcpubar.inf
```
`build.sh` expects the mingw-w64 DDK headers in `/usr/share/mingw-w64/include/ddk`.

## Test signing and install (Windows, as Administrator)
Test signing lowers the security of the machine. Use a test PC.

1. Turn Secure Boot off in the firmware settings (test signing does not work with it on).
2. `bcdedit /set testsigning on`, then restart.
3. Make a test certificate and sign the driver. One way, with the Windows SDK / WDK tools
   (`New-SelfSignedCertificate`, `Inf2Cat`, `signtool`):
   ```
   $c = New-SelfSignedCertificate -Type CodeSigningCert -Subject "CN=MCPU test" -CertStoreLocation Cert:\CurrentUser\My
   Export-Certificate -Cert $c -FilePath mcpu-test.cer
   Import-Certificate -FilePath mcpu-test.cer -CertStoreLocation Cert:\LocalMachine\Root
   Import-Certificate -FilePath mcpu-test.cer -CertStoreLocation Cert:\LocalMachine\TrustedPublisher
   Inf2Cat /driver:out /os:10_X64
   signtool sign /fd sha256 /sha1 $c.Thumbprint out\mcpubar.sys out\mcpubar.cat
   ```
   The exact commands used for the tested build were not recorded; these are the standard steps.
   Keep the certificate and its private key out of any repository.
4. `pnputil /add-driver out\mcpubar.inf /install`
5. Check: `mcpupcie info` should print the BAR0 address and the mailbox magic.

To undo: `pnputil /delete-driver oemNN.inf /uninstall` (find NN with `pnputil /enum-drivers`),
`bcdedit /set testsigning off`, restart, and turn Secure Boot back on.

## Client
`mcpupcie.exe` (run as Administrator):
- `mcpupcie info`: identity, ABI, state, BAR0 address.
- `mcpupcie read OFF [N]`: dump N 32-bit registers.
- `mcpupcie query [N]`: run the C11 query command N times and time it.
- `mcpupcie replay FILE.jsonl [OUT.jsonl]`: replay a recorded C11 campaign and check each reply byte for byte.
  Campaign files are in k7-pcie-endpoint `data/c11-campaigns/`.

The Rust tools in k7-pcie-endpoint `host/` (`mcpu-scan`) use the same IOCTLs, including DMA.

## Practical notes
- The card only enumerates from a flashed image after a full power-on (see k7-pcie-endpoint).
- Before reloading the FPGA over JTAG, disable the device (`pnputil /disable-device "<instance id>"`) so it does not
  vanish under the driver. It stays disabled across restarts until `pnputil /enable-device`.
- If a DMA transfer wedges the card, MMIO reads return 0xFFFFFFFF. Only an FPGA reload and a restart recover it.

## Layout
| File | What |
|---|---|
| `mcpubar.c` | The kernel driver. |
| `mcpubar.inf` | Install file: PCI ID, access rights, IOMMU opt-in. |
| `mcpupcie.c` | The command-line client. |
| `build.sh` | mingw-w64 cross-build. |

## History
- 1.0.0.0 (2026-11-10): BAR0 read/write/info only.
- v35 images: `READWIDE` (8/16/32-byte loads) added.
- 1.2.1.0 (v36/v37, 2026-11-26): SCN1 DMA: one fenced buffer, `DMA_INFO`/`DMA_COPY`/`DMA_DIRTY`, writes to
  0x440-0x44F refused, bus mastering via config-space IRPs. Hardware-tested with the endpoint image.
- 1.3.8.0 (v38, 2026-12-08): adds SCN2: a variable-size DMA ring (4 MB down to 64 KB), a disarm that does not depend
  on the DDR3 clock, `DMA_DIRTY` refused on SCN2, and IOMMU remapping opt-in in the INF. A superset of 1.2.1.0.
- 1.3.9.0 (2026-12-22): teardown always disarms and then clears Bus Master Enable, also on surprise removal.
  Hardware-tested 2026-12-24 with the Gen1 x4 endpoint image (SCN1 path, disable/enable teardown).

## Related repositories
- [k7-pcie-endpoint](https://github.com/Founding-of-the-Lost/k7-pcie-endpoint): the FPGA endpoint (open toolchain) and the Rust host tools.
- [mcpu-change-filter](https://github.com/Founding-of-the-Lost/mcpu-change-filter): the 1 GB DDR3 change-filter experiment (uses the SCN2 path).
- [mcpu-lab](https://github.com/Founding-of-the-Lost/mcpu-lab): Windows GUI demo app.
- [mcpu-pcie-bringup-log](https://github.com/Founding-of-the-Lost/mcpu-pcie-bringup-log): v1-v37 bring-up history.
- [mcpu-fabric-experiments](https://github.com/Founding-of-the-Lost/mcpu-fabric-experiments): earlier on-chip node fabric experiments.
- [mcpu-notes](https://github.com/Founding-of-the-Lost/mcpu-notes): project hub (idea, retrospective, reviews).

## License
MIT, see `LICENSE`. Copyright (c) 2026 Founding-of-the-Lost. Third-party parts keep their own licenses: files adapted from LiteX/LitePCIe/LiteDRAM keep their BSD-2-Clause notices, and anything derived from the UCI handwritten-digits dataset stays under CC BY 4.0 with its attribution. No AMD/Xilinx files are included.
