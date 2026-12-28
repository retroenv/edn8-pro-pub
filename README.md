# EverDrive N8 PRO community builds

This unofficial fork of [krikzz/edn8-pro-pub](https://github.com/krikzz/edn8-pro-pub)
brings FPGA fixes to EverDrive N8 PRO owners while they await an official release.

## Downloads

Look for the `edn8-pro-mappers_*.zip` asset on
[GitHub Releases](https://github.com/retroenv/edn8-pro-pub/releases).
GitHub’s automatic source archives contain the original upstream `.rbf` files.

The community ZIP includes mapper packs `000`, `001`, `004`, `005`, `021` and
`255`, plus `SHA256SUMS`.
We use Intel Quartus Prime Lite Edition 20.1.1 to compile the mapper packs.

On firmware 2.15 or later, place the game's [mapper pack](fpga/README.md)
beside the ROM on the SD card. Pack `255` runs the EverDrive menu and can
stay in place. Back up any existing file before replacing it.

## Patches on `main`

| Component | Fix | Upstream |
| --- | --- | --- |
| USB FIFO | Prevent reads at `$C0F0` from consuming a byte from the USB FIFO at `$40F0`. | [PR #13](https://github.com/krikzz/edn8-pro-pub/pull/13) |
| CPU open bus | Read the data bus directly so indexed reads that cross a page boundary retain the previous bus value. | [PR #11](https://github.com/krikzz/edn8-pro-pub/pull/11) |
| MMC5 (pack `005`) | Use `$5130` for the upper CHR bank bits so extended attribute backgrounds can access the full 1 MiB of CHR ROM. | [Issue #12](https://github.com/krikzz/edn8-pro-pub/issues/12) |

The USB FIFO and open bus fixes affect the shared FPGA logic. The MMC5 fix
applies only to mapper pack `005`.
