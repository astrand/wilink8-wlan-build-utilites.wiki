Wilink 8.8 patches for 5.4 kernel
| Patch | Needed with 5.4 | Accepted upstream | Comment  |
| ---   | ---             | --                | --       |
| [0001-mesh-mac80211-opcode-get-rate-for-metric-from-driver.patch](https://git.ti.com/cgit/wilink8-wlan/build-utilites/tree/patches/kernel_patches/4.19.38/0001-mesh-mac80211-opcode-get-rate-for-metric-from-driver.patch?h=r8.8) | no | no | Original bitrate calc sufficient | 
| [0002-wlcore-mesh-Add-support-for-RX-Boradcast-Key.patch](https://git.ti.com/cgit/wilink8-wlan/build-utilites/tree/patches/kernel_patches/4.19.38/0002-wlcore-mesh-Add-support-for-RX-Boradcast-Key.patch?h=r8.8) | yes | [since 5.6](https://github.com/torvalds/linux/commit/cf33a7728bf27e6f8c5e9190410db85c11103699) | Needed for SAE |