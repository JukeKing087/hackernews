# FreeBSD Boots to X11 Desktop in 2.3 Seconds

| Field | Value |
|---|---|
| **Score** | 1 |
| **Author** | [vermaden](https://news.ycombinator.com/user?id=vermaden) |
| **Comments** | [0](https://news.ycombinator.com/item?id=50941424) |
| **Posted** | Thu, 17 Dec 2026 19:44:26 GMT |

## Link
https://interfacecraft.online/blog/2026/freebsd-in-2-3-seconds-custom-kernel-zfs-parallel-boot/

## Article Preview
FreeBSD in 2.3 Seconds: Custom Kernel, ZFS and Parallel Boot Alexander Deplov FreeBSD in 2.3 Seconds: Custom Kernel, ZFS and Parallel Boot December 17, 2026 • Mastodon • RSS On this page The Goal and the Result Where the 40 Seconds Went What Worked, and Why Role of the New Kernel Build It Yourself What Didn&rsquo;t Work Parallel Boot Is What Matters New Boot Logo The Mouse Was 2 Seconds Late (Fixed) Articles That Inspired Me The Goal and the Result I wanted my FreeBSD desktop to start fast after I press the power button. For three days I had Claude connected to the mini PC over SSH: it measured every boot stage, analyzed the traces and found what could be sped up and where. The result: FreeBSD itself went from about 30 seconds to 2.3 . Unfortunately, the UEFI firmware takes about 10 seconds before FreeBSD even starts, and I couldn&rsquo;t improve that on this computer. It has no Fast Boot option, and a cold start takes exactly as long as a reboot. I also asked Claude to slim down the k

---
_Auto-generated · Thu, 17 Dec 2026 19:49:01 GMT_
