# EX-word DP5 low-memory branch

Based on pgavlin/tinyx db4a12b4d2ca65420432ad59f62200a42a4556e3. This branch deliberately targets the
532-class EX-word LCD (528x320), with a native RGB565 root, Latin-1 fixed
and cursor fonts only, core X11 + selected input/utility extensions.
Upstream main remains unchanged.

Resource XID allocation supports 16 slots (4 client bits); small resource
hashes explicitly handle 4 and 5 bits before the original 6–11 cases.
Connection buffer allocation starts at 1 KiB, default embedded queue limits
are 32 KiB. Existing callers can provide explicit limits.
Font data is an exact subset of existing glyphs, not synthesized, and
additional Helvetica/Lucida fonts are no longer advertised. The general
upstream test suite assumes 24-bit root and additional fonts; the EX-word
integration regression is the compatibility gate for this branch.

4 MiB is an experimental *whole guest* goal, not a proven fit.

Optional compile definition TINYX_DP5_RGB332 selects an 8-bit TrueColor
root (masks e0/1c/03), reducing the 528x320 root allocation from 337920 to
168960 bytes. The embedder must supply matching topology and convert the
pixels to physical RGB565; the 16-bit default remains unchanged. This is
an experimental 4 MiB colour-quality tradeoff, not a proven RAM fit.
