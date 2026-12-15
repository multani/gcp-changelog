# Container Optimized OS

## 2026-12-09

### Change



### cos-beta-138-20346-0-61

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.67](https://cos.googlesource.com/third_party/kernel/+/7d33e8d97a5d88945a7b72f7752b4993fa6100d9 ) | v29.9.3 | v2.4.2 | [See List](https://storage.googleapis.com/cos-tools/20346.0.61/lakitu/gpu_driver_versions.textproto) |

### Change

Added 64k page size support for iRDMA.

### Change

Added a splash screen which is displayed at login.

### Change

Added support for NVIDIA VR200 devices.

### Change

Added support for R620 NVIDIA drivers.

### Change

Added support for net-fs/lustre-client-drivers v2.14.0\_p256.

### Change

Added support for the `swiotlb=any` kernel command line parameter.

### Change

Enabled JSON support in net-firewall/nftables.

### Change

Enabled automatic loading of RDMA kernel modules when CX-9 devices are detected.

### Change

Enabled kernel configs CONFIG\_I2C\_TEGRA=m, CONFIG\_IOMMU\_DEFAULT\_DMA\_LAZY=y and CONFIG\_RTC\_DRV\_NCT3018Y=m.

### Change

Ensured time sync prior to TLS handshake.

### Change

Updated nvidia-container-toolkit to v1.18.2.

### Change

Updated the Linux kernel to v6.18.67.

### Change

Upgraded dev-libs/jansson to 2.15.1.

### Change

Upgraded net-firewall/nftables to v1.1.7.

### Change

Upgraded net-libs/libnftnl to v1.3.2.

### Change

Upgraded sys-apps/casfs to v0.1.24.

### Feature

Added KVM virtualization support for AMD CPUID faulting.

### Feature

Added RTC support in A4X-Max images.

### Feature

Added TPUDirect support.

### Feature

Added nvidia-container-toolkit to ARM images.

### Feature

Added support for installing the Vast 4.5.8 NFS client drivers with cos-dkms.

### Feature

Added support for loading the CephFS kernel driver.

### Feature

Added support for net-fs/lustre-client-driver v2.16.0\_p60.

### Feature

Added support for zswap in the Linux kernel.

### Feature

Enabled CONFIG\_ARM\_CCA\_GUEST in the Linux kernel for ARM64 to support guest attestation on Arm CCA Confidential VMs.

### Feature

Enabled CONFIG\_MEMORY\_FAILURE in the Linux kernel for ARM64. This should improve memory errors handling when running CUDA workloads.

### Feature

Enabled PCI peer-to-peer direct memory access for 64k kernels.

### Feature

The ext4 journal of the stateful partition is now resized appropriately with the rest of the stateful partition.

### Fixed

Added kernel patch to reduce bcache garbage collection sleep interval to prevent I/O stalls.

### Fixed

Added support for NVIDIA GRID driver version 580.159.03.

### Fixed

Added support for NVIDIA driver v580.178.04.

### Fixed

Added support for NVIDIA driver v580.196.07.

### Fixed

Added support for NVIDIA driver v580.196.11.

### Fixed

Added support for NVIDIA driver v595.112.07.

### Fixed

Added support for NVIDIA driver v595.112.13.

### Fixed

Added support for NVIDIA driver v595.91.07.

### Fixed

Added support for bare metal TPUs.

### Fixed

Added support for net-fs/lustre-client-drivers v2.14.0\_p259.

### Fixed

Added support for net-fs/lustre-client-drivers v2.14.0\_p262-r1.

### Fixed

Added the "watchdog\_timeout" module parameter to the idpf driver.

### Fixed

Changed google-guest-agent's plugin installation path to /var/lib/google/guest-agent.

### Fixed

Enabled periodic fstrim.timer to reclaim unused disk blocks on thin-provisioned storage.

### Fixed

Fixed a bug which could cause DOCA workloads to fail to initialize.

### Fixed

Fixed a segmentation fault in `nvme list` when NVMe firmware revision is blank (for example, on GCE PD Offload / Diorite virtual NVMe disks).

### Fixed

Fixed an issue where temporary efivarfs mounts under /tmp could persist after boot.

### Fixed

Masked nftables-restore.service to address a time-to-SSH regression.

### Fixed

Updated udev rule for protected\_stateful\_partition.

### Fixed

Updated app-admin/node-problem-detector to v0.8.25.

### Fixed

Updated toolbox to v20261020.

### Fixed

Updated dev-cpp/abseil-cpp to v20230802.0; dev-libs/flatbuffers to v24.3.25; sys-devel/autofdo to v0.30-r12; media-libs/cros-camera-hal-fake to v0.0.1-r616; chromeos-base/chromeos-installer to v0.1.0-r4432; chromeos-base/hardware\_verifier\_proto to v0.0.1-r819; chromeos-base/imageloader to v0.0.1-r2064; chromeos-base/libbrillo to v0.0.1-r2547; chromeos-base/libchrome to v0.0.1-r1242; chromeos-base/libhwsec-foundation to v0.0.1-r826; chromeos-base/libstorage to v0.0.1-r162; chromeos-base/metrics to v0.0.2-r3890; chromeos-base/perfetto to v48.1-r69; chromeos-base/quipper to v0.0.1-r3050; chromeos-base/system\_api to v0.0.1-r5972; chromeos-base/update\_engine to v0.0.3-r5184; chromeos-base/vboot\_reference to v1.0-r2986; dev-rust/vboot\_reference-sys to v1.0.0-r36; chromeos-base/verity to v0.0.1-r583; chromeos-base/vpd to v0.0.1-r339.

### Fixed

Updated dev-lang/rust, dev-lang/rust-host, dev-lang/rust-bootstrap to v1.84.1; dev-rust/protobuf-codegen to v2.28.0; dev-rust/system\_api to v0.24.53-r1596; dev-rust/third-party-crates-src to v0.0.1-r288.

### Fixed

Removed packages dev-util/bazel, dev-util/iwyu, dev-util/cvise, and
chromeos-base/crash-reporter.

### Fixed

Updated dev-libs/isa-l to v2.32.1.

### Fixed

Updated google-guest-agent to v20261113.00.
Added opt-in support for the ManagedWorkloadIdentity and GuestTelemetry extensions.

### Fixed

Updated sys-devel/binutils to v2.40.

### Fixed

Updated sys-devel/gdb to v15.1; sys-apps/flashrom to v0.9.9-r1758; and dev-python/pyopenssl to v24.2.1.

### Fixed

Updated sys-devel/llvm to v20.0\_pre547379; sys-libs/compiler-rt to v20.0\_pre547379; sys-libs/libcxx to v20.0\_pre547379; sys-libs/llvm-libunwind to v20.0\_pre547379.

### Fixed

Upgraded Kubernetes to 1.36.1.

### Fixed

Upgraded app-admin/fluent-bit to v4.2.8.

### Fixed

Upgraded app-admin/google-guest-configs to v20261114.03.

### Fixed

Upgraded app-admin/oslogin to v20261021.00.

### Fixed

Upgraded app-admin/sosreport to v4.12.0.

### Fixed

Upgraded app-arch/bzip2 to v1.0.8-r5.

### Fixed

Upgraded app-arch/gzip to v1.15.

### Fixed

Upgraded app-arch/lz4 to v1.11.1.

### Fixed

Upgraded app-arch/unzip to v6.0\_p31.

### Fixed

Upgraded app-arch/xz-utils to v5.8.4.

### Fixed

Upgraded app-arch/zstd to v1.5.7-r1.

### Fixed

Upgraded app-containers/docker, app-containers/docker-cli, and app-containers/docker-test to v29.9.3.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.13.

### Fixed

Upgraded app-containers/docker-registry-test to v2.8.3.

### Fixed

Upgraded app-containers/runc and app-containers/runc-test to v1.5.2.

### Fixed

Upgraded app-crypt/sbsigntools to v0.42.0 and net-misc/m2crypto to v0.42.0.

### Fixed

Upgraded app-editors/nano to v9.2.

### Fixed

Upgraded app-editors/vim and app-editors/vim-core to v9.2.1229.

### Fixed

Upgraded app-misc/ca-certificates to v20260816.3.131.1-r1. This removes the certificates affected by the eMudhra intermediate certificate compromise.

### Fixed

Upgraded app-misc/jq to v1.8.2.

### Fixed

Upgraded app-shells/dash to v0.5.13.6.

### Fixed

Upgraded chromeos-base/chromeos-common-script to v0.0.1-r675.

### Fixed

Upgraded chromeos-base/chromeos-dbus-bindings to v0.0.1-r2802.

### Fixed

Upgraded chromeos-base/debugd-client to v0.0.1-r2742.

### Fixed

Upgraded chromeos-base/google-breakpad to v2026.10.15.232609-r285.

### Fixed

Upgraded chromeos-base/minijail to v18-r200.

### Fixed

Upgraded chromeos-base/power\_manager-client to v0.0.1-r2976.

### Fixed

Upgraded chromeos-base/session\_manager-client to v0.0.1-r2838.

### Fixed

Upgraded dev-db/sqlite to v3.54.1.

### Fixed

Upgraded dev-lang/luajit to v2.1.1787165859.

### Fixed

Upgraded dev-libs/expat to v2.11.0.

### Fixed

Upgraded dev-libs/gmp to v6.3.0-r2.

### Fixed

Upgraded dev-libs/inih to v62.

### Fixed

Upgraded dev-libs/json-c to v0.19-r3.

### Fixed

Upgraded dev-libs/libaio to v0.3.113\_p8.

### Fixed

Upgraded dev-libs/libffi to v3.1-r9.

### Fixed

Upgraded dev-libs/libgcrypt to v1.12.4.

### Fixed

Upgraded dev-libs/libgpg-error to v1.61.

### Fixed

Upgraded dev-libs/libltdl to v2.6.2.

### Fixed

Upgraded dev-libs/libpcre2 to v10.49.

### Fixed

Upgraded dev-libs/libverto to v0.3.2-r1.

### Fixed

Upgraded dev-libs/libxml2 to v2.15.4.

### Fixed

Upgraded dev-libs/nspr to v4.40.

### Fixed

Upgraded dev-libs/nss to v3.134. This removes the certificates affected by the eMudhra intermediate certificate compromise.

### Fixed

Upgraded dev-libs/openssl from v3.5.6 to v3.5.9.

### Fixed

Upgraded dev-libs/popt to v1.19-r1.

### Fixed

Upgraded dev-libs/re2 to v0.2024.07.02-r1.

### Fixed

Upgraded dev-libs/userspace-rcu to v0.15.7.

### Fixed

Upgraded dev-libs/xxhash to v0.8.4.

### Fixed

Upgraded dev-python/cryptography to 48.0.1 to fix GHSA-537c.

### Fixed

Upgraded dev-python/pyjwt to v2.15.1.

### Fixed

Upgraded net-dns/c-ares to v1.34.9.

### Fixed

Upgraded net-fs/cifs-utils to v7.8 and sys-libs/talloc to v2.5.0.

### Fixed

Added support for net-fs/lustre-client-drivers v2.16.0\_p64.

### Fixed

Upgraded net-libs/gnutls to v3.8.13.

### Fixed

Upgraded net-libs/nghttp2 to v1.70.0.

### Fixed

Upgraded net-misc/chrony to v4.8-r2.

### Fixed

Upgraded net-misc/openssh to v10.6\_p2.

### Fixed

Upgraded net-misc/socat to v1.8.1.3.

### Fixed

Upgraded sys-apps/acl to v2.4.0-r2.

### Fixed

Upgraded sys-apps/attr to v2.6.0.

### Fixed

Upgraded sys-apps/ethtool to v7.0.

### Fixed

Upgraded sys-apps/hwdata to v0.413.

### Fixed

Upgraded sys-apps/less to v710.

### Fixed

Upgraded sys-apps/pciutils to v3.15.0.

### Fixed

Upgraded sys-apps/pv to v1.12.7.

### Fixed

Upgraded sys-apps/rootdev to v0.0.1-r52.

### Fixed

Upgraded sys-apps/xemu to v0.0.11.

### Fixed

Upgraded sys-auth/passwdqc to v2.1.0-r1.

### Fixed

Upgraded sys-devel/binutils-config to v5.6.

### Fixed

Upgraded sys-fs/e2fsprogs to v1.47.4.

### Fixed

Upgraded sys-fs/mdadm to v4.6-r1.

### Fixed

Upgraded sys-libs/glibc to v2.41-r5.

### Fixed

Upgraded sys-libs/libcap-ng to v0.9.6.

### Fixed

Upgraded sys-libs/libxcrypt to v4.5.2-r1.

### Fixed

Upgraded sys-libs/zlib to v1.4.

### Fixed

Upgraded sys-process/lsof to v4.99.7.

### Fixed

Upgraded virtual/pkgconfig to v3.

### Security

Added 32-bit syscall auditing for socket creation in cloud-audit-config.

### Security

Fixed CVE-2024-25621, CVE-2026-53488 in google-osconfig-agent.

### Security

Fixed CVE-2024-41110 in cri-tools.

### Security

Fixed CVE-2024-45339 in kubernetes.

### Security

Fixed CVE-2024-4741 in dev-libs/openssl.

### Security

Fixed CVE-2025-15367 in dev-lang/python.

### Security

Fixed CVE-2025-31133 in cri-tools.

### Security

Fixed CVE-2025-52565 in nvidia-container-toolkit.

### Security

Fixed CVE-2025-65637, CVE-2026-84445 in node-problem-detector.

### Security

Fixed CVE-2025-8869 in dev-python/ensurepip-pip.

### Security

Fixed CVE-2025-9230 in dev-libs/openssl.

### Security

Fixed CVE-2026-0864 in dev-lang/python.

### Security

Fixed CVE-2026-103111 in dev-libs/libpcre.

### Security

Fixed CVE-2026-116587 in containerd.

### Security

Fixed CVE-2026-116587 in cos-extensions.

### Security

Fixed CVE-2026-116587 in google-osconfig-agent.

### Security

Fixed CVE-2026-14456 in dev-libs/openssl.

### Security

Fixed CVE-2026-15146 in net-misc/wget.

### Security

Fixed CVE-2026-18220 in sys-libs/binutils-libs.

### Security

Fixed CVE-2026-19499, CVE-2026-18374 in sys-libs/glibc.

### Security

Fixed CVE-2026-25645 in dev-python/requests.

### Security

Fixed CVE-2026-26007 in dev-python/cryptography.

### Security

Fixed CVE-2026-29111 in sys-apps/systemd.

### Security

Fixed CVE-2026-29181 in guest-agent.

### Security

Fixed CVE-2026-3219 in dev-python/ensurepip-pip.

### Security

Fixed CVE-2026-33186 in cni-plugins.

### Security

Fixed CVE-2026-33186 in cri-tools.

### Security

Fixed CVE-2026-33186 in google-osconfig-agent.

### Security

Fixed CVE-2026-33814 in auth-provider-gcp.

### Security

Fixed CVE-2026-35469 in cri-tools.

### Security

Fixed CVE-2026-35535 in app-admin/sudo.

### Security

Fixed CVE-2026-39821 in containerd.

### Security

Fixed CVE-2026-39827, CVE-2026-39828, CVE-2026-39829, CVE-2026-39830, CVE-2026-39831, CVE-2026-39832, CVE-2026-39833, CVE-2026-39834, CVE-2026-39835, CVE-2026-42508, CVE-2026-46595, CVE-2026-46597, and CVE-2026-46598 in dev-go/crypto.

### Security

Fixed CVE-2026-39831 in node-problem-detector.

### Security

Fixed CVE-2026-39831, CVE-2026-46595 in docker.

### Security

Fixed CVE-2026-39832, CVE-2026-46595 in kubernetes.

### Security

Fixed CVE-2026-39833 in nvidia-container-toolkit.

### Security

Fixed CVE-2026-39833, CVE-2026-39832, CVE-2026-39834, CVE-2026-39830, CVE-2026-42508 in google-osconfig-agent.

### Security

Fixed CVE-2026-40225 in sys-apps/systemd.

### Security

Fixed CVE-2026-40355 and CVE-2026-40356 in app-crypt/mit-krb5.

### Security

Fixed CVE-2026-4046 in sys-libs/glibc.

### Security

Fixed CVE-2026-41567 in cri-tools.

### Security

Fixed CVE-2026-42250 in app-arch/bzip2.

### Security

Fixed CVE-2026-42508, CVE-2026-39830, CVE-2026-39834 in google-guest-agent.

### Security

Fixed CVE-2026-4438 in sys-libs/glibc.

### Security

Fixed CVE-2026-46595, CVE-2026-39831 in google-osconfig-agent.

### Security

Fixed CVE-2026-46595, CVE-2026-39832 in cri-tools.

### Security

Fixed CVE-2026-53489 in docker.

### Security

Fixed CVE-2026-5435 in sys-libs/glibc.

### Security

Fixed CVE-2026-5450 in sys-libs/glibc.

### Security

Fixed CVE-2026-56391 in sys-apps/coreutils.

### Security

Fixed CVE-2026-58469, CVE-2026-58471, CVE-2026-58472 in net-misc/wget.

### Security

Fixed CVE-2026-58470 in net-misc/wget.

### Security

Fixed CVE-2026-59890 in dev-python/setuptools.

### Security

Fixed CVE-2026-63209 in node-problem-detector.

### Security

Fixed CVE-2026-63209, CVE-2025-65637, CVE-2026-71556 in google-osconfig-agent.

### Security

Fixed CVE-2026-6368 in sys-libs/glibc.

### Security

Fixed CVE-2026-69247 in dev-python/cryptography.

### Security

Fixed CVE-2026-69249 in dev-python/cryptography.

### Security

Fixed CVE-2026-77214 in dev-libs/expat.

### Security

Fixed CVE-2026-78663 in containerd.

### Security

Fixed CVE-2026-78663 in cos-extensions.

### Security

Fixed CVE-2026-78663 in cri-tools.

### Security

Fixed CVE-2026-78663 in docker.

### Security

Fixed CVE-2026-78663 in google-guest-agent.

### Security

Fixed CVE-2026-78663 in google-osconfig-agent.

### Security

Fixed CVE-2026-78663 in kubernetes.

### Security

Fixed CVE-2026-78663 in node-problem-detector.

### Security

Fixed CVE-2026-82474 in app-admin/sudo.

### Security

Fixed CVE-2026-84304 in cni-plugins.

### Security

Fixed CVE-2026-84304 in containerd.

### Security

Fixed CVE-2026-84304 in kubernetes.

### Security

Fixed CVE-2026-84304, CVE-2026-29181 in node-problem-detector.

### Security

Fixed CVE-2026-84304, CVE-2026-32285 in cri-tools.

### Security

Fixed CVE-2026-84304, CVE-2026-34986 in google-guest-agent.

### Security

Fixed CVE-2026-84304, CVE-2026-45022, CVE-2026-84445 in google-osconfig-agent.

### Security

Fixed CVE-2026-84445 in containerd.

### Security

Fixed CVE-2026-84445 in kubernetes.

### Security

Fixed CVE-2026-84445, CVE-2025-52881 in cri-tools.

### Security

Fixed CVE-2026-84445, CVE-2026-24051, CVE-2026-84304, CVE-2026-39831, CVE-2026-39829, CVE-2026-39834, CVE-2026-34986, CVE-2026-39835, CVE-2026-39832, CVE-2026-39827, CVE-2026-81870, CVE-2026-46598, CVE-2026-29181, CVE-2026-39830, CVE-2026-46595, CVE-2026-39828, CVE-2026-25680, CVE-2026-39833, CVE-2026-39883, CVE-2026-84303, CVE-2026-46597, CVE-2026-42508 in cos-extensions.

### Security

Fixed CVE-2026-84445, CVE-2026-32285 in cni-plugins.

### Security

Fixed CVE-2026-8643, CVE-2026-13346, CVE-2026-6357 in dev-python/ensurepip-pip.

### Security

Fixed CVE-2026-86805 in sys-libs/glibc.

### Security

Fixed CVE-2026-89092 in sys-libs/glibc.

### Security

Fixed CVE-2026-90054 in the Linux kernel.

### Security

Fixed CVE-2026-98432 in the Linux kernel.

### Security

Fixed CVE-2026-99999 in the Linux kernel.

### Security

Fixed GHSA-hrxh-6v49-42gf in cri-tools.

### Security

Fixed KCTF-8173f7e in the Linux kernel.

### Security

Restricted kdump report permission.

### Security

Updated dev-go/net to v0.55.0 to fix CVE-2026-25680.

### Security

Updated app-arch/brotli to 1.0.10. This resolves CVE-2026-111497.

### Security

Fixed CVE-2026-46680, CVE-2026-50195, CVE-2026-53488, and CVE-2026-53492 in containerd.

### Security

Updated cos-gpu-installer to v2.8.1. It installs microcode firmware for VR200 and for R615 and newer GPU driver versions.

### Security

Fixed CVE-2026-18924, CVE-2026-13608, CVE-2026-80229, CVE-2026-80255, and CVE-2026-19931 in net-misc/curl.

### Security

Updated dev-libs/libusb to 1.0.30 to fix CVE-2026-23679 and CVE-2026-47104.

### Security

Updated dev-python/urllib3 to 2.8.0. This resolves CVE-2026-97687 and CVE-2026-97689.

### Security

Updated glib and gdbus-codegen to v2.89.1. This resolves CVE-2026-58013, CVE-2026-58014, CVE-2026-58015, and CVE-2026-58016.

### Security

Fixed CVE-2026-101918 and CVE-2026-102275 in dev-python/pyjwt.

### Security

Upgraded app-containers/containerd to v2.4.2. This fixes CVE-2026-95839.

### Security

Fixed CVE-2026-111943 in dev-lang/go.

### Security

Fixed CVE-2026-39822 in dev-lang/go.

### Security

Fixed CVE-2026-94447 in dev-lang/go.

### Security

Upgraded dev-lang/go to v1.27.4. This fixes CVE-2026-97043, CVE-2026-97040, CVE-2026-97034, CVE-2026-97033.

### Security

Fixed CVE-2026-15308 in dev-lang/python.

### Security

Fixed CVE-2026-19445 in dev-lang/python.

### Security

Upgraded dev-lang/python to v3.13.18. This fixes CVE-2026-12345.

### Security

Fixed CVE-2026-102633 in dev-libs/expat.

### Security

Fixed CVE-2026-0989, CVE-2026-0990, and CVE-2026-0992 in dev-libs/libxml2.

### Security

Upgraded dev-python/oauthlib to v4.0.1. This fixes CVE-2026-49272.

### Security

Upgraded dev-python/pyasn1 to v0.6.5. This fixes CVE-2026-59884, CVE-2026-119196, CVE-2026-59885, CVE-2026-59886.

### Security

Upgraded github.com/prometheus/prometheus to v0.305.3 in node-problem-detector to fix CVE-2026-42154.

### Security

Upgraded net-libs/libpcap to v1.10.7. This fixes CVE-2026-0799.

### Security

Fixed CVE-2026-58055 in net-libs/nghttp2.

### Security

Upgraded net-misc/curl to v8.23.0. This fixes CVE-2026-92392.

### Security

Fixed CVE-2026-35387 and CVE-2026-35388 in net-misc/openssh.

### Security

Upgraded net-misc/rsync to v3.5.2. This fixes CVE-2026-119741.

### Security

Fixed CVE-2026-53791, CVE-2026-53784, CVE-2026-53786, CVE-2026-53789, CVE-2026-53795, CVE-2026-53797, CVE-2026-53798, CVE-2026-53799, CVE-2026-53800, CVE-2026-53801, CVE-2026-53802, CVE-2026-53803, CVE-2026-70455, CVE-2026-70457, CVE-2026-70459, CVE-2026-70461, and CVE-2026-70463 in net-misc/rsync.

### Security

Fixed CVE-2026-35177 in app-editors/vim and app-editors/vim-core.

### Change

Runtime sysctl changes:

* Changed: fs.epoll.max\_user\_watches: 1808094 -> 1807627
* Changed: fs.fanotify.max\_user\_marks: 68395 -> 68378
* Changed: fs.inotify.max\_user\_watches: 64173 -> 64158
* Changed: kernel.threads-max: 63460 -> 63443
* Changed: user.max\_cgroup\_namespaces: 31730 -> 31721
* Changed: user.max\_fanotify\_marks: 68395 -> 68378
* Changed: user.max\_inotify\_watches: 64173 -> 64158
* Changed: user.max\_ipc\_namespaces: 31730 -> 31721
* Changed: user.max\_mnt\_namespaces: 31730 -> 31721
* Changed: user.max\_net\_namespaces: 31730 -> 31721
* Changed: user.max\_pid\_namespaces: 31730 -> 31721
* Changed: user.max\_time\_namespaces: 31730 -> 31721
* Changed: user.max\_user\_namespaces: 31730 -> 31721
* Changed: user.max\_uts\_namespaces: 31730 -> 31721
* Changed: vm.lowmem\_reserve\_ratio: 256 256 32 0 -> 256 256 32 0 0

### Change



### cos-dev-139-20408-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.65](https://cos.googlesource.com/third_party/kernel/+/f4f8b27d0febd2e728ff68ac1cbbfac252a7baa7 ) | v29.9.3 | v2.4.2 | [See List](https://storage.googleapis.com/cos-tools/20408.0.0/lakitu/gpu_driver_versions.textproto) |

### Change

Added support for NVIDIA VR200 devices.

### Change

Added support for R620 Nvidia drivers.

### Change

Enabled JSON support in net-firewall/nftables.

### Change

Updated dev-lang/rust, dev-lang/rust-host and dev-lang/rust-bootstrap to v1.98.1.

### Change

Updated dev-libs/libbpf to v1.4.5.

### Change

Updated dev-rust/bindgen to v0.72.1.

### Change

Updated dev-util/pahole to v1.27.

### Change

Updated sys-devel/binutils to v2.47.

### Change

Updated the Linux kernel to v6.18.65.

### Change

Upgraded dev-libs/jansson to 2.15.1.

### Change

Upgraded net-firewall/nftables to v1.1.7.

### Change

Upgraded net-libs/libnftnl to v1.3.2.

### Change

Upgraded vim and vim-core to 9.2.1373.

### Feature

Enabled CONFIG\_SWIOTLB\_DYNAMIC in the arm64 kernel.

### Fixed

Added support for NVIDIA driver v580.196.11.

### Fixed

Fixed a TCP stream corruption issue that occurred on N4 VMs.

### Fixed

Fixed a kernel deadlock in \_\_mm\_cid\_try\_get() that could cause softlockup panics or node freezes under dynamic cpuset/CPU affinity changes.

### Fixed

Fixed a segmentation fault in `nvme list` when NVMe firmware revision is blank (e.g., on GCE PD Offload / Diorite virtual NVMe disks).

### Fixed

Fixed an integer overflow issue in TCP congestion control.

### Fixed

Fixed an issue in the GVE driver that sometimes resulted in incorrect packet checksums

### Fixed

Updated google-guest-agent to v20261113.00.
Added opt-in support for the ManagedWorkloadIdentity and GuestTelemetry extensions.

### Fixed

Upgraded app-admin/google-guest-configs to v20261114.03.

### Fixed

Upgraded app-admin/oslogin to v20261114.00.

### Fixed

Upgraded app-arch/lz4 to v1.11.1.

### Fixed

Upgraded app-containers/docker, app-containers/docker-cli, and app-containers/docker-test to v29.9.3.

### Fixed

Upgraded app-editors/nano to v9.3.

### Fixed

Upgraded app-misc/ca-certificates to v20260816.3.131.1-r1.

### Fixed

Upgraded app-shells/dash to v0.5.13.6.

### Fixed

Upgraded chromeos-base/chromeos-common-script to v0.0.1-r676.

### Fixed

Upgraded chromeos-base/debugd-client to v0.0.1-r2743.

### Fixed

Upgraded chromeos-base/google-breakpad to v2026.11.20.162838-r289.

### Fixed

Upgraded chromeos-base/session\_manager-client to v0.0.1-r2841.

### Fixed

Upgraded dev-libs/expat to v2.11.0.

### Fixed

Upgraded dev-libs/nspr to v4.41.

### Fixed

Upgraded dev-libs/nss to v3.134.

### Fixed

Upgraded dev-libs/userspace-rcu to v0.15.7.

### Fixed

Upgraded dev-libs/xxhash to v0.8.4.

### Fixed

Upgraded dev-python/cryptography to 48.0.1 to fix GHSA-537c.

### Fixed

Upgraded dev-python/pyjwt to v2.15.1.

### Fixed

Upgraded net-libs/gnutls to v3.8.14.

### Fixed

Upgraded net-libs/nghttp2 to v1.71.0.

### Fixed

Upgraded net-misc/openssh to v10.6\_p2.

### Fixed

Upgraded sys-apps/ethtool to v7.2.

### Fixed

Upgraded sys-apps/hwdata to v0.413.

### Fixed

Upgraded sys-apps/makedumpfile to v1.8.0.

### Fixed

Upgraded sys-apps/pv to v1.12.7.

### Fixed

Upgraded sys-libs/libxcrypt to v4.5.2-r1.

### Fixed

Upgraded sys-libs/zlib to v1.4.

### Security

Added 32-bit syscall auditing for socket creation in cloud-audit-config.

### Security

Fixed CVE-2024-45339 in kubernetes.

### Security

Fixed CVE-2025-11065 in nvidia-container-toolkit.

### Security

Fixed CVE-2025-15367 in dev-lang/python.

### Security

Fixed CVE-2025-31133 in cri-tools.

### Security

Fixed CVE-2025-65637, CVE-2026-84445 in node-problem-detector.

### Security

Fixed CVE-2026-15146 in net-misc/wget.

### Security

Fixed CVE-2026-19499, CVE-2026-18374 in sys-libs/glibc.

### Security

Fixed CVE-2026-26007 in dev-python/cryptography.

### Security

Fixed CVE-2026-3219, CVE-2026-6357 in dev-python/ensurepip-pip.

### Security

Fixed CVE-2026-32285 in cni-plugins.

### Security

Fixed CVE-2026-33814 in auth-provider-gcp.

### Security

Fixed CVE-2026-35535 in app-admin/sudo.

### Security

Fixed CVE-2026-39821 in containerd.

### Security

Fixed CVE-2026-4046 in sys-libs/glibc.

### Security

Fixed CVE-2026-53493 in google-osconfig-agent.

### Security

Fixed CVE-2026-6409 in dev-libs/protobuf.

### Security

Fixed CVE-2026-69248 in dev-python/cryptography.

### Security

Fixed CVE-2026-69249, CVE-2026-69247 in dev-python/cryptography.

### Security

Fixed CVE-2026-71556, CVE-2026-116587, CVE-2025-65637 in google-osconfig-agent.

### Security

Fixed CVE-2026-78663 in containerd.

### Security

Fixed CVE-2026-78663 in cos-extensions.

### Security

Fixed CVE-2026-78663 in cri-tools.

### Security

Fixed CVE-2026-78663 in docker.

### Security

Fixed CVE-2026-78663 in google-guest-agent.

### Security

Fixed CVE-2026-78663 in google-osconfig-agent.

### Security

Fixed CVE-2026-78663 in kubernetes.

### Security

Fixed CVE-2026-78663 in node-problem-detector.

### Security

Fixed CVE-2026-84304 in kubernetes.

### Security

Fixed CVE-2026-84445, CVE-2025-52881 in cri-tools.

### Security

Fixed CVE-2026-86805 in sys-libs/glibc.

### Security

Fixed CVE-2026-95838 in google-osconfig-agent.

### Security

Fixed GHSA-hrxh-6v49-42gf in cri-tools.

### Security

Restricted kdump report permission.

### Security

Updated cos-gpu-installer to v2.8.1.

### Security

Updated dev-libs/libusb to 1.0.30 to fix CVE-2026-23679 and CVE-2026-47104.

### Security

Updated dev-python/urllib3 to 2.8.0. This resolves CVE-2026-97687 and CVE-2026-97689.

### Security

Fixed CVE-2026-101918 and CVE-2026-102275 in dev-python/pyjwt.

### Security

Upgraded app-containers/containerd to v2.4.2. This fixes CVE-2026-95839.

### Security

Upgraded dev-lang/go to v1.27.4. This fixes CVE-2026-97037, CVE-2026-97035, CVE-2026-97033, CVE-2026-97043, CVE-2026-97040.

### Security

Upgraded dev-lang/python to v3.13.18. This fixes CVE-2026-12345.

### Security

Fixed CVE-2026-102633 in dev-libs/expat

### Security

Upgraded dev-python/idna to 3.20. This fixes CVE-2026-45409 and CVE-2024-3651.

### Security

Upgraded dev-python/oauthlib to v4.0.1. This fixes CVE-2026-49272.

### Security

Upgraded dev-python/pyasn1 to v0.6.5. This fixes CVE-2026-59884, CVE-2026-119196, CVE-2026-59885, CVE-2026-59886.

### Security

Upgraded github.com/prometheus/prometheus to v0.305.3 in node-problem-detector to fix CVE-2026-42154.

### Security

Upgraded net-analyzer/tcpdump to 4.99.4-r1 (fixes CVE-2018-16301).

### Security

Upgraded net-libs/libpcap to v1.10.7. This fixes CVE-2026-0799.

### Security

Upgraded net-misc/curl to v8.23.0. This fixes CVE-2026-92392.

### Security

Upgraded net-misc/rsync to v3.5.2. This fixes CVE-2026-119741.

### Security

Upgraded x11-libs/libX11 and x11-misc/compose-tables to 1.8.13 (fixes CVE-2023-43787, CVE-2023-43786, CVE-2023-43785, CVE-2023-3138).

---
## 2026-12-07

### Change



### cos-121-18867-757-13

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.163](https://cos.googlesource.com/third_party/kernel/+/0e6dd34101f0bd02c598b92c8d2ea295ceb9d3de ) | v27.5.1 | v2.0.12 | [See List](https://storage.googleapis.com/cos-tools/18867.757.13/lakitu/gpu_driver_versions.textproto) |

### Fixed

Added support for net-fs/lustre-client-drivers-2\_16 v2.16.0\_p64.

### Security

Fixed CVE-2026-128085 in cos-extensions.

### Security

Fixed CVE-2026-128085 in google-osconfig-agent.

### Security

Fixed CVE-2026-3446 in dev-lang/python.

### Security

Fixed CVE-2026-39984 in docker.

### Security

Fixed CVE-2026-77696 in dev-libs/openssl.

### Security

Upgraded app-containers/containerd to v2.0.12. This fixes CVE-2026-53495.

### Security

Upgraded dev-python/idna to 3.20. This fixes CVE-2024-3651.

### Change



### cos-125-19216-903-17

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.120](https://cos.googlesource.com/third_party/kernel/+/55460492dfc1bf1c005de2d18a7bfa62a4cbae42 ) | v27.5.1 | v2.2.10 | [See List](https://storage.googleapis.com/cos-tools/19216.903.17/lakitu/gpu_driver_versions.textproto) |

### Change

Updated the Linux kernel to v6.12.120.

### Fixed

Added support for net-fs/lustre-client-drivers-2\_16 v2.16.0\_p64.

### Security

Fixed CVE-2026-116587, CVE-2026-116586 in guest-agent.

### Security

Fixed CVE-2026-128085 in google-guest-agent.

### Security

Fixed CVE-2026-73282 in net-misc/openssh.

### Security

Fixed CVE-2026-8674 in sys-libs/glibc.

### Security

Upgraded dev-python/idna to 3.20. This fixes CVE-2024-3651.

### Change



### cos-133-19999-372-19

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.66](https://cos.googlesource.com/third_party/kernel/+/cdeeada8343cf60f1a4b12d21533e1aaf57fead5 ) | v29.4.3 | v2.4.2 | [See List](https://storage.googleapis.com/cos-tools/19999.372.19/lakitu/gpu_driver_versions.textproto) |

### Change

Updated nvidia-container-toolkit to v1.18.2.

### Change

Updated the Linux kernel to v6.18.66.

### Fixed

Added support for net-fs/lustre-client-drivers-2\_16 v2.16.0\_p64.

### Security

Fixed CVE-2024-45339 in kubernetes.

### Security

Fixed CVE-2026-106585 in net-misc/openssh.

### Security

Fixed CVE-2026-81872 in docker.

### Change



### cos-129-19506-739-12

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.120](https://cos.googlesource.com/third_party/kernel/+/5b1ec6b19492aa53c15cb823833cfe052ffd4a01 ) | v27.5.1 | v2.3.7 | [See List](https://storage.googleapis.com/cos-tools/19506.739.12/lakitu/gpu_driver_versions.textproto) |

### Change

Updated the Linux kernel to v6.12.120.

### Fixed

Added support for net-fs/lustre-client-drivers-2\_16 v2.16.0\_p64.

### Security

Fixed CVE-2025-11065 in kubernetes.

### Security

Fixed CVE-2026-128085 in google-guest-agent.

### Security

Fixed CVE-2026-128085, CVE-2024-45339 in kubernetes.

### Security

Fixed CVE-2026-73282 in net-misc/openssh.

---
## 2026-12-03

### Change



### cos-133-19999-372-9

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.65](https://cos.googlesource.com/third_party/kernel/+/2bb9479fac218439df46d01b9b71f8e9e9cfc4a2 ) | v29.4.3 | v2.4.2 | [See List](https://storage.googleapis.com/cos-tools/19999.372.9/lakitu/gpu_driver_versions.textproto) |

### Announcement

This is an [LTS Refresh release.](https://docs.cloud.google.com/container-optimized-os/docs/concepts/versioning#lts_refresh_releases)

### Change

Added support for NVIDIA VR200 devices.

### Change

Added support for R620 Nvidia drivers.

### Change

Updated the Linux kernel to v6.18.65.

### Feature

Enabled CONFIG\_SWIOTLB\_DYNAMIC in the arm64 kernel.

### Feature

Enabled the Landlock LSM (CONFIG\_SECURITY\_LANDLOCK) in the kernel.

### Fixed

Added support for NVIDIA driver v580.196.11.

### Fixed

Fixed a TCP stream corruption issue that occurred on N4 VMs.

### Fixed

Fixed a kernel deadlock in \_\_mm\_cid\_try\_get() that could cause softlockup panics or node freezes under dynamic cpuset/CPU affinity changes.

### Fixed

Fixed a segmentation fault in `nvme list` when NVMe firmware revision is blank (e.g., on GCE PD Offload / Diorite virtual NVMe disks).

### Fixed

Fixed an issue in the GVE driver that sometimes resulted in incorrect packet checksums

### Fixed

Upgraded app-admin/google-guest-configs to v20261114.03.

### Fixed

Upgraded app-admin/oslogin to v20261114.00.

### Fixed

Upgraded app-arch/lz4 to v1.11.1.

### Fixed

Upgraded app-shells/dash to v0.5.13.6.

### Fixed

Upgraded dev-libs/expat to v2.11.0.

### Fixed

Upgraded dev-libs/nss to v3.134.

### Fixed

Upgraded dev-libs/re2 to v0.2024.07.02-r1.

### Fixed

Upgraded dev-python/pyjwt to v2.15.1.

### Fixed

Upgraded net-fs/cifs-utils to v7.9, Upgraded sys-libs/talloc to v2.5.0.

### Fixed

Upgraded net-libs/gnutls to v3.8.14.

### Fixed

Upgraded sys-apps/hwdata to v0.413.

### Fixed

Upgraded sys-libs/timezone-data to v2026f.

### Fixed

Upgraded sys-libs/zlib to v1.4.

### Security

Added 32-bit syscall auditing for socket creation in cloud-audit-config.

### Security

Fixed CVE-2024-3651 in dev-python/idna.

### Security

Fixed CVE-2025-11065 in nvidia-container-toolkit.

### Security

Fixed CVE-2025-31133 in cri-tools.

### Security

Fixed CVE-2025-65637, CVE-2026-84445 in node-problem-detector.

### Security

Fixed CVE-2026-100080 in the Linux kernel.

### Security

Fixed CVE-2026-100081 in the Linux kernel.

### Security

Fixed CVE-2026-100082 in the Linux kernel.

### Security

Fixed CVE-2026-116587, CVE-2026-84304 in guest-agent.

### Security

Fixed CVE-2026-128085 in cos-extensions.

### Security

Fixed CVE-2026-128085 in google-guest-agent.

### Security

Fixed CVE-2026-13769 in app-admin/awscli.

### Security

Fixed CVE-2026-18654 in app-admin/awscli.

### Security

Fixed CVE-2026-19542, CVE-2026-89092 in sys-libs/glibc.

### Security

Fixed CVE-2026-25645 in dev-python/requests.

### Security

Fixed CVE-2026-3219, CVE-2025-8869 in dev-python/ensurepip-pip.

### Security

Fixed CVE-2026-39821 in containerd.

### Security

Fixed CVE-2026-69247 in dev-python/cryptography.

### Security

Fixed CVE-2026-69249 in dev-python/cryptography.

### Security

Fixed CVE-2026-73281 in net-misc/openssh.

### Security

Fixed CVE-2026-73282 in net-misc/openssh.

### Security

Fixed CVE-2026-84304 in cos-extensions.

### Security

Fixed CVE-2026-84304 in kubernetes.

### Security

Fixed CVE-2026-84445 in cni-plugins.

### Security

Fixed CVE-2026-84445, CVE-2025-52881 in cri-tools.

### Security

Fixed CVE-2026-84445, CVE-2026-116587 in app-admin/google-osconfig-agent.

### Security

Fixed CVE-2026-8643 in dev-python/ensurepip-pip.

### Security

Fixed CVE-2026-95839, CVE-2026-48702 in docker.

### Security

Fixed CVE-2026-99274 in the Linux kernel.

### Security

Fixed CVE-2026-99281 in the Linux kernel.

### Security

Fixed CVE-2026-99282 in the Linux kernel.

### Security

Fixed CVE-2026-99283 in the Linux kernel.

### Security

Fixed CVE-2026-99284 in the Linux kernel.

### Security

Fixed CVE-2026-99287 in the Linux kernel.

### Security

Restricted kdump report permission.

### Security

Updated cos-gpu-installer to v2.8.1.

### Security

Upgraded app-containers/containerd to v2.4.2. This fixes CVE-2026-95839.

### Change



### cos-125-19216-903-7

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.119](https://cos.googlesource.com/third_party/kernel/+/46649d6ebbee58220c65442ad1938dc16b621ea0 ) | v27.5.1 | v2.2.10 | [See List](https://storage.googleapis.com/cos-tools/19216.903.7/lakitu/gpu_driver_versions.textproto) |

### Announcement

This is an [LTS Refresh release.](https://docs.cloud.google.com/container-optimized-os/docs/concepts/versioning#lts_refresh_releases)

### Change

Added support for R620 Nvidia drivers.

### Change

Fixed container creation failure when publishing ports without specifying an explicit host port.

### Change

Updated the Linux kernel to v6.12.119.

### Fixed

Fixed an integer overflow issue in TCP congestion control.

### Fixed

Fixed an issue in the GVE driver that sometimes resulted in incorrect packet checksums

### Fixed

Upgraded app-admin/google-guest-configs to v20261114.03.

### Fixed

Upgraded app-arch/unzip to v6.0\_p29-r2.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.13.

### Fixed

Upgraded app-shells/dash to v0.5.13.6.

### Fixed

Upgraded dev-db/sqlite to v3.53.1.

### Fixed

Upgraded dev-libs/expat to v2.11.0.

### Fixed

Upgraded dev-libs/expat to v2.8.0.

### Fixed

Upgraded dev-libs/libyaml to v0.2.7.

### Fixed

Upgraded dev-libs/xxhash to v0.8.4.

### Fixed

Upgraded google-guest-agent to fix a crash in the Guest Agent Manager when a VM extension plugin crashes with a log larger than 1 KiB.

### Fixed

Upgraded net-libs/libnetfilter\_queue to v1.0.5-r1.

### Fixed

Upgraded net-libs/libtirpc to v1.3.7-r2.

### Fixed

Upgraded sys-apps/acl to v2.3.2-r3.

### Fixed

Upgraded sys-apps/gentoo-functions to v1.7.6.

### Fixed

Upgraded sys-apps/hwdata to v0.413.

### Fixed

Upgraded sys-libs/libcap to v2.78.

### Fixed

Upgraded sys-libs/zlib to v1.3.2-r1.

### Security

Added 32-bit syscall auditing for socket creation in cloud-audit-config.

### Security

Fixed CVE-2025-11065 in nvidia-container-toolkit.

### Security

Fixed CVE-2025-65637, CVE-2026-84445 in node-problem-detector.

### Security

Fixed CVE-2026-106552 in net-misc/openssh.

### Security

Fixed CVE-2026-106582 in net-misc/openssh.

### Security

Fixed CVE-2026-116587, CVE-2026-84445 in google-guest-agent.

### Security

Fixed CVE-2026-13769 in app-admin/awscli.

### Security

Fixed CVE-2026-18654 in app-admin/awscli.

### Security

Fixed CVE-2026-25645 in dev-python/requests.

### Security

Fixed CVE-2026-29181 in cri-tools.

### Security

Fixed CVE-2026-33814 in app-admin/localtoast.

### Security

Fixed CVE-2026-3446 in dev-lang/python.

### Security

Fixed CVE-2026-39821 in cri-tools.

### Security

Fixed CVE-2026-45409 in dev-python/idna.

### Security

Fixed CVE-2026-46680, CVE-2026-53488, CVE-2025-65637, CVE-2026-84445, CVE-2026-71556 in google-osconfig-agent.

### Security

Fixed CVE-2026-49834, CVE-2026-48702 in docker.

### Security

Fixed CVE-2026-53493 in google-osconfig-agent.

### Security

Fixed CVE-2026-59890 in dev-python/ensurepip-setuptools.

### Security

Fixed CVE-2026-61801 in google-osconfig-agent.

### Security

Fixed CVE-2026-61801, CVE-2026-84445, CVE-2026-39821 in kubernetes.

### Security

Fixed CVE-2026-6357, CVE-2026-13346 in dev-python/ensurepip-pip.

### Security

Fixed CVE-2026-73281 in net-misc/openssh.

### Security

Fixed CVE-2026-84304 in cni-plugins.

### Security

Fixed CVE-2026-84304, CVE-2026-84445 in guest-agent.

### Security

Fixed CVE-2026-84445 in cni-plugins.

### Security

Fixed CVE-2026-84445 in containerd.

### Security

Fixed CVE-2026-84445 in kubernetes.

### Security

Fixed CVE-2026-84445, CVE-2026-39883, CVE-2026-35469, CVE-2026-84304 in cri-tools.

### Security

Fixed CVE-2026-8643 in dev-python/ensurepip-pip.

### Security

Fixed CVE-2026-89092 in sys-libs/glibc.

### Security

Fixed GHSA-hrxh-6v49-42gf in cri-tools.

### Security

Restricted kdump report permission.

### Security

Updated cos-gpu-installer to v2.8.1.

### Security

Upgraded app-containers/containerd to v2.2.10. This fixes CVE-2026-95839.

### Security

Upgraded app-emulation/kubernetes to v1.30.10. This fixes CVE-2025-0426.

### Security

Upgraded app-emulation/kubernetes to v1.30.9. This fixes CVE-2024-9042.

### Change



### cos-121-18867-757-6

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.163](https://cos.googlesource.com/third_party/kernel/+/0e6dd34101f0bd02c598b92c8d2ea295ceb9d3de ) | v27.5.1 | v2.0.10 | [See List](https://storage.googleapis.com/cos-tools/18867.757.6/lakitu/gpu_driver_versions.textproto) |

### Announcement

This is an [LTS Refresh release.](https://docs.cloud.google.com/container-optimized-os/docs/concepts/versioning#lts_refresh_releases)

### Change

Updated the Linux kernel to v6.6.163.

### Fixed

Added support for NVIDIA driver v580.196.11.

### Fixed

Fixed an integer overflow issue in TCP congestion control.

### Fixed

Upgraded app-admin/google-guest-configs to v20261114.03.

### Fixed

Upgraded app-arch/lz4 to v1.11.1.

### Fixed

Upgraded app-arch/unzip to v6.0\_p29-r2.

### Fixed

Upgraded app-containers/cni-plugins to v1.9.1.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.13.

### Fixed

Upgraded app-misc/ca-certificates to v20260816.3.131.1-r1.

### Fixed

Upgraded app-shells/dash to v0.5.13.6.

### Fixed

Upgraded dev-db/sqlite to v3.53.1.

### Fixed

Upgraded dev-libs/expat to v2.11.0.

### Fixed

Upgraded dev-libs/expat to v2.8.0.

### Fixed

Upgraded dev-libs/xxhash to v0.8.4.

### Fixed

Upgraded net-libs/libnetfilter\_queue to v1.0.5-r1.

### Fixed

Upgraded sys-apps/hwdata to v0.413.

### Fixed

Upgraded sys-libs/libcap to v2.78.

### Fixed

Upgraded sys-libs/zlib to v1.3.2-r1.

### Security

Added 32-bit syscall auditing for socket creation in cloud-audit-config.

### Security

Fixed CVE-2025-11065 in nvidia-container-toolkit.

### Security

Fixed CVE-2025-15367, CVE-2025-15366 in dev-lang/python.

### Security

Fixed CVE-2025-65637, CVE-2026-84445 in node-problem-detector.

### Security

Fixed CVE-2026-106552 in net-misc/openssh.

### Security

Fixed CVE-2026-106586 in net-misc/openssh.

### Security

Fixed CVE-2026-116587 in google-guest-agent.

### Security

Fixed CVE-2026-116587, CVE-2026-84445 in cos-extensions.

### Security

Fixed CVE-2026-13346 in dev-python/ensurepip-pip.

### Security

Fixed CVE-2026-13769 in app-admin/awscli.

### Security

Fixed CVE-2026-16599 in net-misc/wget.

### Security

Fixed CVE-2026-19542, CVE-2026-89092 in sys-libs/glibc.

### Security

Fixed CVE-2026-23240 (KCTF-7bb0931) in the Linux kernel.

### Security

Fixed CVE-2026-25645 in dev-python/requests.

### Security

Fixed CVE-2026-25680, CVE-2026-53493, CVE-2026-84304, CVE-2025-65637 in google-osconfig-agent.

### Security

Fixed CVE-2026-29181 in cri-tools.

### Security

Fixed CVE-2026-39821 in cri-tools.

### Security

Fixed CVE-2026-48702, CVE-2026-84445, CVE-2026-84304 in docker.

### Security

Fixed CVE-2026-61801, CVE-2026-84445, CVE-2026-39821 in kubernetes.

### Security

Fixed CVE-2026-73281 in net-misc/openssh.

### Security

Fixed CVE-2026-75806 in dev-libs/openssl.

### Security

Fixed CVE-2026-84304, CVE-2026-84445, CVE-2026-32285 in cni-plugins.

### Security

Fixed CVE-2026-84445 in kubernetes.

### Security

Fixed CVE-2026-84445, CVE-2026-116587 in containerd.

### Security

Fixed CVE-2026-84445, CVE-2026-39883, CVE-2026-35469, CVE-2026-84304 in cri-tools.

### Security

Fixed CVE-2026-8643 in dev-python/ensurepip-pip.

### Security

Fixed CVE-2026-8674 in sys-libs/glibc.

### Security

Fixed CVE-2026-86805 in sys-libs/glibc.

### Security

Fixed CVE-2026-95839, CVE-2026-61711 in app-containers/docker.

### Security

Fixed GHSA-hrxh-6v49-42gf in cri-tools.

### Security

Restricted kdump report permission.

### Security

Updated cos-gpu-installer to v2.8.1.

### Security

Upgraded app-emulation/kubernetes to v1.30.10. This fixes CVE-2025-0426.

### Security

Upgraded app-emulation/kubernetes to v1.30.9. This fixes CVE-2024-9042.

### Change

Runtime sysctl changes:

* Added: kernel.apparmor\_restrict\_unprivileged\_unconfined: 0

### Change



### cos-129-19506-739-7

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.119](https://cos.googlesource.com/third_party/kernel/+/d803488fe3383b3cd857522cad256dfd4c3d2f35 ) | v27.5.1 | v2.3.7 | [See List](https://storage.googleapis.com/cos-tools/19506.739.7/lakitu/gpu_driver_versions.textproto) |

### Announcement

This is an [LTS Refresh release.](https://docs.cloud.google.com/container-optimized-os/docs/concepts/versioning#lts_refresh_releases)

### Change

Added support for R620 Nvidia drivers.

### Change

Updated the Linux kernel to v6.12.119.

### Fixed

Added support for NVIDIA driver v580.196.11.

### Fixed

Fixed a segmentation fault in `nvme list` when NVMe firmware revision is blank (e.g., on GCE PD Offload / Diorite virtual NVMe disks).

### Fixed

Fixed an integer overflow issue in TCP congestion control.

### Fixed

Fixed an issue in the GVE driver that sometimes resulted in incorrect packet checksums

### Fixed

Upgraded app-admin/google-guest-configs to v20261114.03.

### Fixed

Upgraded app-arch/gzip to v1.15.

### Fixed

Upgraded app-arch/unzip to v6.0\_p31-r1.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.13.

### Fixed

Upgraded app-shells/dash to v0.5.13.6-r1.

### Fixed

Upgraded dev-libs/expat to v2.11.0.

### Fixed

Upgraded dev-libs/expat to v2.8.1.

### Fixed

Upgraded dev-libs/libyaml to v0.2.7.

### Fixed

Upgraded dev-libs/xxhash to v0.8.4.

### Fixed

Upgraded sys-apps/gentoo-functions to v1.7.7.

### Fixed

Upgraded sys-apps/hwdata to v0.413.

### Fixed

Upgraded sys-apps/less to v710.

### Fixed

Upgraded sys-libs/libcap to v2.78.

### Fixed

Upgraded sys-libs/zlib to v1.4.

### Security

Added 32-bit syscall auditing for socket creation in cloud-audit-config.

### Security

Fixed CVE-2025-11065 in nvidia-container-toolkit.

### Security

Fixed CVE-2025-15367 in dev-lang/python.

### Security

Fixed CVE-2025-31133 in cri-tools.

### Security

Fixed CVE-2025-52881, CVE-2026-46680 in docker.

### Security

Fixed CVE-2025-65637, CVE-2026-84445 in node-problem-detector.

### Security

Fixed CVE-2026-106582 in net-misc/openssh.

### Security

Fixed CVE-2026-116587 in cos-extensions.

### Security

Fixed CVE-2026-116587 in google-guest-agent.

### Security

Fixed CVE-2026-116587, CVE-2026-84304 in app-admin/google-osconfig-agent.

### Security

Fixed CVE-2026-128085 in guest-agent.

### Security

Fixed CVE-2026-25645 in dev-python/requests.

### Security

Fixed CVE-2026-33747, CVE-2026-33748, CVE-2026-53488, CVE-2026-61711, CVE-2026-84445, CVE-2026-95838 in app-containers/docker.

### Security

Fixed CVE-2026-3446, CVE-2025-15366 in dev-lang/python.

### Security

Fixed CVE-2026-35469, CVE-2026-84445 in kubernetes.

### Security

Fixed CVE-2026-45409 in dev-python/idna.

### Security

Fixed CVE-2026-59890 in dev-python/ensurepip-setuptools.

### Security

Fixed CVE-2026-78660 in app-containers/docker.

### Security

Fixed CVE-2026-84304 in google-guest-agent.

### Security

Fixed CVE-2026-84304 in guest-agent.

### Security

Fixed CVE-2026-84445 in cni-plugins.

### Security

Fixed CVE-2026-84445, CVE-2025-52881 in cri-tools.

### Security

Fixed CVE-2026-84445, CVE-2026-84304 in cos-extensions.

### Security

Fixed CVE-2026-8643 in dev-python/ensurepip-pip.

### Security

Fixed CVE-2026-86805 in sys-libs/glibc.

### Security

Fixed CVE-2026-89092, CVE-2026-8674 in sys-libs/glibc.

### Security

Restricted kdump report permission.

### Security

Updated cos-gpu-installer to v2.8.1.

### Security

Upgraded dev-python/idna to 3.20. This fixes CVE-2024-3651.

---
## 2026-11-25

### Change



### cos-125-19216-801-82

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.118](https://cos.googlesource.com/third_party/kernel/+/a400917f2cd092fba3310a2787214feb04fc0ee9 ) | v27.5.1 | v2.2.7 | [See List](https://storage.googleapis.com/cos-tools/19216.801.82/lakitu/gpu_driver_versions.textproto) |

### Change

Updated the Linux kernel to v6.12.118.

### Fixed

Fixed an integer overflow issue in TCP congestion control.

### Security

Fixed CVE-2026-101918 in dev-python/pyjwt.

### Security

Fixed CVE-2026-106555, CVE-2026-106553 in net-misc/openssh.

### Security

Fixed CVE-2026-24051 in cri-tools.

### Security

Fixed CVE-2026-39821 in containerd.

### Security

Fixed CVE-2026-116587 in containerd.

### Security

Fixed CVE-2026-78663 in cos-extensions.

### Security

Fixed CVE-2026-78663 in cri-tools.

### Security

Fixed CVE-2026-78663 in google-guest-agent.

### Security

Fixed CVE-2026-78663 in node-problem-detector.

### Security

Fixed GHSA-hrxh-6v49-42gf and CVE-2026-84304 in google-osconfig-agent.

### Security

Fixed GHSA-hrxh-6v49-42gf in cni-plugins.

### Security

Fixed KCTF-0dc2a4d in the Linux kernel.

### Security

Updated cos-gpu-installer to v2.8.0.

### Security

Upgrade dev-libs/libuv from 1.43.0 to 1.51.0-r1 (fixes CVE-2024-24806).

### Security

Upgraded dev-lang/go to 1.26.11. This fixes CVE-2026-56857, CVE-2026-78660, CVE-2026-94448, CVE-2026-97030, CVE-2026-97033, CVE-2026-97034, CVE-2026-97035, CVE-2026-97036, CVE-2026-97037, CVE-2026-97038, CVE-2026-97039, CVE-2026-97040, CVE-2026-97041, CVE-2026-97042, CVE-2026-97043 and CVE-2026-97054.

### Security

Upgraded github.com/prometheus/prometheus to v0.305.3 in node-problem-detector to fix CVE-2026-42154.

### Security

Upgraded net-analyzer/tcpdump to 4.99.4-r1 (fixes CVE-2018-16301).

### Security

Upgraded net-libs/libpcap to v1.10.7. This fixes CVE-2026-0799.

### Security

Upgraded x11-libs/libX11 and x11-misc/compose-tables to 1.8.13 (fixes CVE-2023-43787, CVE-2023-43786, CVE-2023-43785, CVE-2023-3138).

### Change



### cos-129-19506-625-71

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.118](https://cos.googlesource.com/third_party/kernel/+/f2bc1662780fb75174fcf586440698919e2a7d26 ) | v27.5.1 | v2.3.7 | [See List](https://storage.googleapis.com/cos-tools/19506.625.71/lakitu/gpu_driver_versions.textproto) |

### Change

Updated the Linux kernel to v6.12.118.

### Security

Fixed CVE-2026-102275 in dev-python/pyjwt.

### Security

Fixed CVE-2026-15146 in net-misc/wget.

### Security

Fixed CVE-2026-6368 in sys-libs/glibc.

### Security

Fixed CVE-2026-78663 in docker.

### Security

Fixed CVE-2026-78663 in google-guest-agent.

### Security

Fixed CVE-2026-78663 in google-osconfig-agent.

### Security

Fixed CVE-2026-78663 in guest-agent.

### Security

Fixed CVE-2026-78663 in node-problem-detector.

### Security

Fixed CVE-2026-97687 in dev-python/urllib3.

### Security

Fixed GHSA-hrxh-6v49-42gf in cos-extensions.

### Security

Fixed GHSA-hrxh-6v49-42gf in cri-tools.

### Security

Fixed KCTF-0dc2a4d in the Linux kernel.

### Security

Updated cos-gpu-installer to v2.8.0.

### Security

Upgraded dev-lang/go to v1.26.11. This fixes CVE-2026-97040, CVE-2026-97034, CVE-2026-97033.

### Security

Upgraded github.com/prometheus/prometheus to v0.305.3 in node-problem-detector to fix CVE-2026-42154.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250714 376068 -> 188034 250715 376068

### Change



### cos-121-18867-652-94

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.162](https://cos.googlesource.com/third_party/kernel/+/e9028854d989b5187d16d0410b9a83d1a8b2348f ) | v27.5.1 | v2.0.10 | [See List](https://storage.googleapis.com/cos-tools/18867.652.94/lakitu/gpu_driver_versions.textproto) |

### Fixed

Fixed an integer overflow issue in TCP congestion control.

### Security

Fixed CVE-2026-102633 in dev-libs/expat.

### Security

Fixed CVE-2026-23240 (KCTF-7bb0931) in the Linux kernel.

### Security

Fixed CVE-2026-24051 in cri-tools.

### Security

Fixed CVE-2026-6368 in sys-libs/glibc.

### Security

Fixed CVE-2026-78663 in containerd.

### Security

Fixed CVE-2026-78663 in cri-tools.

### Security

Fixed CVE-2026-78663 in docker.

### Security

Fixed KCTF-0dc2a4d in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.tcp\_mem: 94044 125392 188088 -> 94041 125391 188082
* Changed: net.ipv4.udp\_mem: 188088 250784 376176 -> 188085 250783 376170

### Change



### cos-133-19999-44-277

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.60](https://cos.googlesource.com/third_party/kernel/+/ea5349bafc4643f162a7bf777b85924f26ab05a5 ) | v29.4.3 | v2.4.1 | [See List](https://storage.googleapis.com/cos-tools/19999.44.277/lakitu/gpu_driver_versions.textproto) |

### Fixed

Fixed an integer overflow issue in TCP congestion control.

### Security

Fixed CVE-2026-106553, CVE-2026-106555 in net-misc/openssh.

### Security

Fixed CVE-2026-84304 in google-guest-agent.

### Security

Fixed CVE-2026-99320 in the Linux kernel.

### Security

Fixed GHSA-hrxh-6v49-42gf and CVE-2026-84304 in google-osconfig-agent.

### Security

Fixed GHSA-hrxh-6v49-42gf in cri-tools.

### Security

Fixed KCTF-0dc2a4d in the Linux kernel.

### Security

Upgraded dev-lang/go to v1.26.11. This fixes CVE-2026-97033, CVE-2026-97040.

---
## 2026-11-20

### Change



### cos-133-19999-44-261

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.60](https://cos.googlesource.com/third_party/kernel/+/115fd460027c15b247be68592c0b006be7de7efb ) | v29.4.3 | v2.4.1 | [See List](https://storage.googleapis.com/cos-tools/19999.44.261/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-99270 in the Linux kernel.

### Security

Fixed CVE-2026-99288 in the Linux kernel.

---
## 2026-11-19

### Change



### cos-121-18867-652-79

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.162](https://cos.googlesource.com/third_party/kernel/+/868a9e32b10b7e24e54a60c41e56ae83e011c413 ) | v27.5.1 | v2.0.10 | [See List](https://storage.googleapis.com/cos-tools/18867.652.79/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-35535 in app-admin/sudo.

### Security

Fixed CVE-2026-6409 in dev-libs/protobuf.

### Security

Fixed CVE-2026-75805 in dev-libs/openssl.

### Security

Fixed CVE-2026-77214 in dev-libs/expat.

### Security

Fixed CVE-2026-78663 in cos-extensions.

### Security

Fixed CVE-2026-78663 in google-guest-agent.

### Security

Fixed CVE-2026-78663 in google-osconfig-agent.

### Security

Fixed CVE-2026-78663 in node-problem-detector.

### Security

Fixed CVE-2026-84782 in dev-libs/openssl.

### Security

Fixed CVE-2026-99270 in the Linux kernel.

### Security

Fixed CVE-2026-99288 in the Linux kernel.

### Security

Fixed GHSA-hrxh-6v49-42gf in cni-plugins.

### Security

Fixed GHSA-hrxh-6v49-42gf in docker.

### Security

Updated cos-gpu-installer to v2.8.0.

### Security

Upgraded dev-lang/go to 1.26.11. This fixes CVE-2026-56857, CVE-2026-94448, CVE-2026-97030, CVE-2026-97033, CVE-2026-97034, CVE-2026-97035, CVE-2026-97036, CVE-2026-97037, CVE-2026-97038, CVE-2026-97039, CVE-2026-97040, CVE-2026-97041, CVE-2026-97042, CVE-2026-97043 and CVE-2026-97054.

### Security

Upgraded github.com/prometheus/prometheus to v0.305.3 in node-problem-detector to fix CVE-2026-42154.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.tcp\_mem: 94041 125391 188082 -> 94044 125392 188088
* Changed: net.ipv4.udp\_mem: 188085 250783 376170 -> 188088 250784 376176

### Change



### cos-133-19999-44-260

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.60](https://cos.googlesource.com/third_party/kernel/+/9f9b8846f869c73f0504d689477fcc0efc3aa594 ) | v29.4.3 | v2.4.1 | [See List](https://storage.googleapis.com/cos-tools/19999.44.260/lakitu/gpu_driver_versions.textproto) |

### Change

Updated the Linux kernel to v6.18.60.

### Fixed

Upgraded dev-python/cryptography to 48.0.1 to fix GHSA-537c.

### Security

Fixed CVE-2026-78663 in containerd.

### Security

Fixed CVE-2026-78663 in docker.

### Security

Fixed CVE-2026-78663 in google-guest-agent.

### Security

Fixed CVE-2026-78663 in guest-agent.

### Security

Fixed CVE-2026-78663 in kubernetes.

### Security

Fixed CVE-2026-78663 in node-problem-detector.

### Security

Updated cos-gpu-installer to v2.8.0.

### Security

Updated dev-python/urllib3 to 2.8.0. This fixes CVE-2025-66418, CVE-2025-66471, CVE-2026-21441, CVE-2026-97687 and CVE-2026-97689.

---
## 2026-11-17

### Change



### cos-133-19999-44-250

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.59](https://cos.googlesource.com/third_party/kernel/+/386cd3cd8629b00ee2c117c87205271dc2f13daf ) | v29.4.3 | v2.4.1 | [See List](https://storage.googleapis.com/cos-tools/19999.44.250/lakitu/gpu_driver_versions.textproto) |

### Fixed

Fixed an issue that caused suspend to fail with UNSUPPORTED\_OPERATION.

### Fixed

Added opt-in support for the ManagedWorkloadIdentity and GuestTelemetry extensions in google-guest-agent.

### Security

Fixed CVE-2026-118669 in dev-python/oauthlib.

### Security

Fixed CVE-2026-33814 in auth-provider-gcp.

### Security

Fixed CVE-2026-35535 in app-admin/sudo.

### Security

Fixed CVE-2026-78663 in google-osconfig-agent.

### Security

Upgraded github.com/prometheus/prometheus to v0.305.3 in node-problem-detector to fix CVE-2026-42154.

### Security

Upgraded net-misc/rsync to v3.5.2. This fixes CVE-2026-119741.

---
## 2026-11-16

### Change



### cos-125-19216-801-52

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.117](https://cos.googlesource.com/third_party/kernel/+/fbaa10a640894117aded64302a054d0b7d7317a1 ) | v27.5.1 | v2.2.7 | [See List](https://storage.googleapis.com/cos-tools/19216.801.52/lakitu/gpu_driver_versions.textproto) |

### Fixed

Updated sys-apps/acl to v2.4.0.

### Security

Fixed CVE-2024-47611 in app-arch/xz-utils.

### Security

Fixed CVE-2026-102275 in dev-python/pyjwt.

### Security

Fixed CVE-2026-102633 in dev-libs/expat.

### Security

Fixed CVE-2026-118669 in dev-python/oauthlib.

### Security

Fixed CVE-2026-35535 in app-admin/sudo.

### Security

Fixed CVE-2026-39821 in google-osconfig-agent.

### Security

Fixed CVE-2026-6409 in dev-libs/protobuf.

### Security

Fixed CVE-2026-78663 and CVE-2026-39821 in google-guest-agent.

### Security

Fixed CVE-2026-78663 in docker.

### Security

Fixed CVE-2026-78663 in google-osconfig-agent.

### Security

Fixed CVE-2026-92392 in net-misc/curl.

### Security

Fixed CVE-2026-94439, CVE-2026-94447 in dev-lang/go.

### Security

Fixed CVE-2026-94440, CVE-2026-56866, CVE-2026-78667 in dev-lang/go.

### Security

Fixed CVE-2026-94444 in dev-lang/go.

### Security

Fixed CVE-2026-97687, CVE-2026-97689 in dev-python/urllib3.

### Security

Upgraded dev-python/pyasn1 to v0.6.5. This fixes CVE-2026-119195, CVE-2026-119194, CVE-2026-59885, CVE-2026-59886.

### Security

Upgraded google.golang.org/grpc to v1.82.1 in guest-agent to fix GHSA-hrxh-6v49-42gf.

### Security

Upgraded net-misc/rsync to v3.5.2. This fixes CVE-2026-119741.

### Change



### cos-129-19506-625-45

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.117](https://cos.googlesource.com/third_party/kernel/+/cb4598dd2ea0bfc784f5aa55976aaae87501eaf6 ) | v27.5.1 | v2.3.7 | [See List](https://storage.googleapis.com/cos-tools/19506.625.45/lakitu/gpu_driver_versions.textproto) |

### Change

Upgraded containerd to v2.3.7.

### Security

Fixed CVE-2026-101918 in dev-python/pyjwt.

### Security

Fixed CVE-2026-106583 in net-misc/openssh.

### Security

Fixed CVE-2026-35535 in app-admin/sudo.

### Security

Fixed CVE-2026-39821 in google-osconfig-agent.

### Security

Fixed CVE-2026-39821 in guest-agent.

### Security

Fixed CVE-2026-59885 in dev-python/pyasn1.

### Security

Fixed CVE-2026-6409 in dev-libs/protobuf.

### Security

Fixed CVE-2026-78663 in cos-extensions.

### Security

Fixed CVE-2026-78663 in cri-tools.

### Security

Fixed CVE-2026-78663 in kubernetes.

### Security

Fixed CVE-2026-78663 in runc.

### Security

Fixed CVE-2026-92392 in net-misc/curl.

### Security

Fixed CVE-2026-97689 in dev-python/urllib3.

### Security

Upgraded dev-python/pyasn1 to v0.6.5. This fixes CVE-2026-119195, CVE-2026-59884, CVE-2026-59886.

### Security

Upgraded net-libs/libpcap to v1.10.7. This fixes CVE-2026-0799.

### Security

Upgraded net-misc/rsync to v3.5.2. This fixes CVE-2026-119741.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250715 376068 -> 188034 250714 376068

### Change



### cos-121-18867-652-66

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.162](https://cos.googlesource.com/third_party/kernel/+/2370c3daa5fc9e7a4dffcfb4de19edb8d5a5dbbc ) | v27.5.1 | v2.0.10 | [See List](https://storage.googleapis.com/cos-tools/18867.652.66/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-101918 in dev-python/pyjwt.

### Security

Fixed CVE-2026-102275 in dev-python/pyjwt.

### Security

Fixed CVE-2026-106553 and CVE-2026-106555 in net-misc/openssh.

### Security

Fixed CVE-2026-106583 in net-misc/openssh.

### Security

Fixed CVE-2026-118669 in dev-python/oauthlib.

### Security

Fixed CVE-2026-15146 in net-misc/wget.

### Security

Fixed CVE-2026-78660 in dev-lang/go.

### Security

Fixed CVE-2026-94439, CVE-2026-97031, CVE-2026-94444, CVE-2026-56866, CVE-2026-78667 in dev-lang/go.

### Security

Fixed CVE-2026-94447, CVE-2026-94440 in dev-lang/go.

### Security

Fixed CVE-2026-97687 in dev-python/urllib3.

### Security

Fixed CVE-2026-97689 in dev-python/urllib3.

### Security

Upgraded dev-python/pyasn1 to v0.6.5. This fixes CVE-2026-119195, CVE-2026-119196, CVE-2026-30922, CVE-2026-59884, CVE-2026-59885.

### Security

Upgraded golang.org/x/net to v0.60.0 in guest-agent to fix CVE-2026-78663.

### Security

Upgraded net-misc/rsync to v3.5.2. This fixes CVE-2026-119741.

### Change



### cos-133-19999-44-242

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.59](https://cos.googlesource.com/third_party/kernel/+/d37f50867b41cebe472b50dd00109f38b69b570d ) | v29.4.3 | v2.4.1 | [See List](https://storage.googleapis.com/cos-tools/19999.44.242/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2024-25621, CVE-2026-53488 in google-osconfig-agent.

### Security

Fixed CVE-2026-116587 in cos-extensions.

### Security

Fixed CVE-2026-15146 in net-misc/wget.

### Security

Fixed CVE-2026-39821 in google-guest-agent.

### Security

Fixed CVE-2026-41080 in dev-lang/python.

### Security

Fixed CVE-2026-6409 in dev-libs/protobuf.

### Security

Fixed CVE-2026-78663 in cos-extensions.

### Security

Fixed CVE-2026-92392 in net-misc/curl.

### Security

Fixed CVE-2026-97687, CVE-2026-97689 in dev-python/urllib3.

### Security

Upgraded dev-python/pyasn1 to v0.6.5. This fixes CVE-2026-119195, CVE-2026-119197.

### Security

Upgraded net-libs/libpcap to v1.10.7. This fixes CVE-2026-0799.

---
## 2026-11-12

### Change



### cos-133-19999-44-229

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.59](https://cos.googlesource.com/third_party/kernel/+/16a12e2e8b91457c083bbbc7189d96f2869df606 ) | v29.4.3 | v2.4.1 | [See List](https://storage.googleapis.com/cos-tools/19999.44.229/lakitu/gpu_driver_versions.textproto) |

### Change

Fixed a 60 second outage after an idpf function reset on IPU E2100 caused
by misreading PFGEN\_RSTAT.

### Change

Enabled kernel configs CONFIG\_I2C\_TEGRA=m, CONFIG\_IOMMU\_DEFAULT\_DMA\_LAZY=y and CONFIG\_RTC\_DRV\_NCT3018Y=m.

### Feature

Added support for lustre-client-driver v2.16.0\_p60 in new lustre package net-fs/lustre-client-drivers-2\_16.

### Fixed

Upgraded net-misc/rsync to v3.5.1.

### Security

Fixed CVE-2025-52565 in nvidia-container-toolkit.

### Security

Fixed CVE-2026-101918 in dev-python/pyjwt.

### Security

Fixed CVE-2026-102275 in dev-python/pyjwt.

### Security

Fixed CVE-2026-103111 in dev-libs/libpcre.

### Security

Fixed CVE-2026-106583 in net-misc/openssh.

### Security

Fixed CVE-2026-116587 in google-guest-agent.

### Security

Fixed CVE-2026-18374 in sys-libs/glibc.

### Security

Fixed CVE-2026-41567 in cri-tools.

### Security

Fixed CVE-2026-45022, CVE-2026-71556 in google-osconfig-agent.

### Security

Fixed CVE-2026-59885, CVE-2026-59886, CVE-2026-119196 in dev-python/pyasn1.

### Security

Fixed CVE-2026-78663 in cni-plugins.

### Security

Fixed CVE-2026-78663 in cri-tools.

### Security

Fixed CVE-2026-84445 in cos-extensions.

### Security

Fixed CVE-2026-84445, CVE-2026-34986 in guest-agent.

### Security

Fixed CVE-2026-84445, CVE-2026-95837, CVE-2026-17106, CVE-2026-63209,
CVE-2026-53492 in docker.

### Security

Updated curl to v8.22.0. This resolves CVE-2026-18924, CVE-2026-13608,
CVE-2026-80229, CVE-2026-80255 and CVE-2026-19931.

### Security

Updated libpcre2 to v10.49. This resolves CVE-2026-86145
and CVE-2026-103111.

---
## 2026-11-11

### Change



### cos-dev-138-20309-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.60](https://cos.googlesource.com/third_party/kernel/+/2e51c2b69f224ad0c59ce7b3a5bb0b8272de0488 ) | v29.4.3 | v2.4.1 | [See List](https://storage.googleapis.com/cos-tools/20309.0.0/lakitu/gpu_driver_versions.textproto) |

### Change

Added 64k page size support for iRDMA.

### Change

Enabled kernel configs CONFIG\_I2C\_TEGRA=m, CONFIG\_IOMMU\_DEFAULT\_DMA\_LAZY=y and CONFIG\_RTC\_DRV\_NCT3018Y=m.

### Change

Updated app-admin/google-guest-configs to v20261025.00.

### Change

Updated the Linux kernel to v6.18.60.

### Feature

Added RTC support in A4X-Max images.

### Feature

Added support for net-fs/lustre-client-driver
v2.16.0\_p60.

### Feature

Enabled PCI peer to peer direct memory access for 64k
kernels.

### Feature

The ext4 journal of the stateful partition is now resized
appropriately with the rest of the stateful partition.

### Fixed

Added support for NVIDIA driver v580.196.07.

### Fixed

Added support for NVIDIA driver v595.112.07.

### Fixed

Enabled periodic fstrim.timer to reclaim unused disk blocks on thin-provisioned storage.

### Fixed

Updated cos-gpu-installer to v2.7.12. It installs ucodes
firmwares for r615 and newer GPU driver versions.

### Fixed

Upgraded app-admin/oslogin to v20261021.00.

### Fixed

Upgraded app-arch/bzip2 to v1.0.8-r5.

### Fixed

Upgraded app-arch/gzip to v1.15.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.12.

### Fixed

Upgraded app-editors/nano to v9.2.

### Fixed

Upgraded app-editors/vim to v9.2.1229, Upgraded app-editors/vim-core to v9.2.1229.

### Fixed

Upgraded app-misc/ca-certificates to v20260816.3.131.1.

### Fixed

Upgraded app-misc/jq to v1.8.2.

### Fixed

Upgraded chromeos-base/google-breakpad to v2026.10.15.232609-r285.

### Fixed

Upgraded chromeos-base/minijail to v18-r200.

### Fixed

Upgraded dev-db/sqlite to v3.54.1.

### Fixed

Upgraded dev-libs/json-c to v0.19-r3.

### Fixed

Upgraded dev-libs/libffi to v3.1-r9.

### Fixed

Upgraded dev-libs/libltdl to v2.6.2.

### Fixed

Upgraded dev-libs/nspr to v4.40.

### Fixed

Upgraded dev-libs/nss to v3.132.

### Fixed

Upgraded dev-libs/re2 to v0.2024.07.02-r1.

### Fixed

Upgraded net-dns/c-ares to v1.34.9.

### Fixed

Upgraded net-fs/cifs-utils to v7.8, Upgraded sys-libs/talloc to v2.5.0.

### Fixed

Upgraded net-libs/gnutls to v3.8.13.

### Fixed

Upgraded net-misc/openssh to v10.6\_p1.

### Fixed

Upgraded net-misc/rsync to v3.5.1.

### Fixed

Upgraded sys-apps/less to v710.

### Fixed

Upgraded sys-apps/rootdev to v0.0.1-r52.

### Fixed

Upgraded sys-fs/e2fsprogs to v1.47.4.

### Fixed

Upgraded sys-fs/mdadm to v4.6-r1.

### Fixed

Upgraded sys-libs/libcap-ng to v0.9.6.

### Fixed

Upgraded sys-libs/libxcrypt to v4.5.2.

### Fixed

Upgraded virtual/pkgconfig to v3.

### Security

Fixed CVE-2024-25621, CVE-2026-53488 in google-osconfig-agent.

### Security

Fixed CVE-2024-41110 in cri-tools.

### Security

Fixed CVE-2025-52565 in nvidia-container-toolkit.

### Security

Fixed CVE-2025-9230 in dev-libs/openssl.

### Security

Fixed CVE-2026-103111 in dev-libs/libpcre.

### Security

Fixed CVE-2026-116587 in containerd.

### Security

Fixed CVE-2026-116587 in cos-extensions.

### Security

Fixed CVE-2026-14456 in dev-libs/openssl.

### Security

Fixed CVE-2026-29181 in guest-agent.

### Security

Fixed CVE-2026-33186 in cni-plugins.

### Security

Fixed CVE-2026-33186 in google-osconfig-agent.

### Security

Fixed CVE-2026-34986 in guest-agent.

### Security

Fixed CVE-2026-35469 in cri-tools.

### Security

Fixed CVE-2026-39833, CVE-2026-39832, CVE-2026-39834, CVE-2026-39830, CVE-2026-42508 in google-osconfig-agent.

### Security

Fixed CVE-2026-41567 in cri-tools.

### Security

Fixed CVE-2026-4438 in sys-libs/glibc.

### Security

Fixed CVE-2026-53489 in docker.

### Security

Fixed CVE-2026-63209 in google-osconfig-agent.

### Security

Fixed CVE-2026-63209 in node-problem-detector.

### Security

Fixed CVE-2026-6368 in sys-libs/glibc.

### Security

Fixed CVE-2026-77214 in dev-libs/expat.

### Security

Fixed CVE-2026-84304 in cni-plugins.

### Security

Fixed CVE-2026-84304 in containerd.

### Security

Fixed CVE-2026-84304, CVE-2026-29181 in node-problem-detector.

### Security

Fixed CVE-2026-84304, CVE-2026-32285 in cri-tools.

### Security

Fixed CVE-2026-84304, CVE-2026-34986 in google-guest-agent.

### Security

Fixed CVE-2026-84304, CVE-2026-45022, CVE-2026-84445 in google-osconfig-agent.

### Security

Fixed CVE-2026-84445 in cni-plugins.

### Security

Fixed CVE-2026-84445 in containerd.

### Security

Fixed CVE-2026-84445 in kubernetes.

### Security

Updated app-arch/brotli to 1.0.10. This resolves CVE-2026-111497.

### Security

Updated curl to v8.22.0. This resolves CVE-2026-18924, CVE-2026-13608, CVE-2026-80229, CVE-2026-80255 and CVE-2026-19931.

### Change



### cos-121-18867-652-49

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.159](https://cos.googlesource.com/third_party/kernel/+/c87b8de2956ad6b99b07834c48be0a022d71d1d4 ) | v27.5.1 | v2.0.10 | [See List](https://storage.googleapis.com/cos-tools/18867.652.49/lakitu/gpu_driver_versions.textproto) |

### Feature

Added suppport for lustre-client-driver 2.16 in
new lustre package lustre-client-drivers-2\_16.

### Security

Fixed CVE-2024-25621 in cri-tools.

### Security

Fixed CVE-2025-31133 in cri-tools.

### Security

Fixed CVE-2025-52565 in nvidia-container-toolkit.

### Security

Fixed CVE-2026-103111 in dev-libs/libpcre.

### Security

Fixed CVE-2026-116587 in guest-agent.

### Security

Fixed CVE-2026-32285 in cri-tools.

### Security

Fixed CVE-2026-33747 and CVE-2026-33748 in docker.

### Security

Fixed CVE-2026-35189 in dev-libs/openssl.

### Security

Fixed CVE-2026-39883 in docker.

### Security

Fixed CVE-2026-53488 in google-osconfig-agent.

### Security

Fixed CVE-2026-84304, CVE-2026-29181 in node-problem-detector.

### Security

Fixed CVE-2026-84445 in google-guest-agent.

### Security

Fixed CVE-2026-92392 in net-misc/curl.

### Security

Fixed CVE-2026-97032, CVE-2026-78663 in dev-lang/go.

### Security

Updated curl to v8.22.0. This resolves CVE-2026-18924, CVE-2026-13608, CVE-2026-80229, CVE-2026-80255 and CVE-2026-19931.

### Security

Updated libpcre2 to v10.49. This resolves CVE-2026-86145
and CVE-2026-103111.

### Security

Updated pyjwt to v2.14.0. This resolves CVE-2026-102266, CVE-2026-102267, CVE-2026-102268 and CVE-2026-102271.

### Security

Upgraded dev-libs/expat to v2.8.5. This fixes CVE-2026-93990.

### Security

Upgraded dev-libs/openssl to v3.0.22. This fixes CVE-2026-63076, CVE-2026-75803.

### Security

Upgraded net-libs/libpcap to v1.10.7. This fixes CVE-2026-0799.

### Change



### cos-125-19216-801-29

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.114](https://cos.googlesource.com/third_party/kernel/+/1dcdbc3f0dcd16137863cab1347dee8c604b87c0 ) | v27.5.1 | v2.2.7 | [See List](https://storage.googleapis.com/cos-tools/19216.801.29/lakitu/gpu_driver_versions.textproto) |

### Feature

Added suppport for lustre-client-driver 2.16 in
new lustre package lustre-client-drivers-2\_16.

### Security

Fixed CVE-2024-25621 in cri-tools.

### Security

Fixed CVE-2025-52565 in nvidia-container-toolkit.

### Security

Fixed CVE-2026-103111 in dev-libs/libpcre.

### Security

Fixed CVE-2026-106583 in net-misc/openssh.

### Security

Fixed CVE-2026-119196 in dev-python/pyasn1.

### Security

Fixed CVE-2026-15146 in net-misc/wget.

### Security

Fixed CVE-2026-30922 in dev-python/pyasn1.

### Security

Fixed CVE-2026-33747 in docker.

### Security

Fixed CVE-2026-44973 in google-osconfig-agent.

### Security

Fixed CVE-2026-78663, CVE-2026-97031 in dev-lang/go.

### Security

Fixed CVE-2026-84304 in cos-extensions.

### Change



### cos-129-19506-625-25

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.114](https://cos.googlesource.com/third_party/kernel/+/1bac64d736f17f5ed23cbcb8ec3f6edf39ccab9a ) | v27.5.1 | v2.2.7 | [See List](https://storage.googleapis.com/cos-tools/19506.625.25/lakitu/gpu_driver_versions.textproto) |

### Feature

Added suppport for lustre-client-driver 2.16 in
new lustre package lustre-client-drivers-2\_16.

### Security

Fixed CVE-2025-45582 in app-arch/tar.

### Security

Fixed CVE-2025-52565 in nvidia-container-toolkit.

### Security

Fixed CVE-2026-103111 in dev-libs/libpcre.

### Security

Fixed CVE-2026-118669 in dev-python/oauthlib.

### Security

Fixed CVE-2026-30922 in dev-python/pyasn1.

### Security

Fixed CVE-2026-41567 in cri-tools.

### Security

Fixed CVE-2026-63209 in docker.

### Change



### cos-133-19999-44-197

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.55](https://cos.googlesource.com/third_party/kernel/+/e794243e77b51f9bdf8954da0cb3ce2c79661328 ) | v29.4.3 | v2.4.1 | [See List](https://storage.googleapis.com/cos-tools/19999.44.197/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-32285, CVE-2026-84304 in cni-plugins.

### Security

Fixed CVE-2026-84304, CVE-2026-29181 in node-problem-detector.

### Security

Fixed CVE-2026-84445 in google-guest-agent.

### Security

Updated pyjwt to v2.14.0. This resolves CVE-2026-102266, CVE-2026-102267, CVE-2026-102268 and CVE-2026-102271.

---
## 2026-10-30

### Change



### cos-129-19506-578-33

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.113](https://cos.googlesource.com/third_party/kernel/+/d85203a42d8b86ef624aecfdbd44361fa8a62c51 ) | v27.5.1 | v2.2.7 | [See List](https://storage.googleapis.com/cos-tools/19506.578.33/lakitu/gpu_driver_versions.textproto) |

### Fixed

Fixed an IDPF bug that could cause indefinite IPv4 route loss after a hard NIC reset.

### Feature

Enabled EROFS support.

### Fixed

Added support for NVIDIA driver v580.196.07.

### Fixed

Added support for NVIDIA driver v595.112.07.

### Fixed

Upgraded app-arch/zstd to v1.5.7-r1.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.12.

### Fixed

Upgraded app-editors/vim to v9.2.1229, Upgraded app-editors/vim-core to v9.2.1229.

### Fixed

Upgraded app-misc/ca-certificates to v20260816.3.131.1.

### Fixed

Upgraded dev-db/sqlite to v3.54.1.

### Fixed

Upgraded dev-libs/expat to v2.9.0.

### Fixed

Upgraded dev-libs/nss to v3.132.

### Fixed

Upgraded net-fs/nfs-utils to v2.6.4.

### Fixed

Upgraded sys-libs/libxcrypt to v4.4.38-r1.

### Security

Fixed CVE-2026-33186 in cni-plugins.

### Security

Fixed CVE-2026-33186 in containerd.

### Security

Fixed CVE-2026-33186 in google-osconfig-agent.

### Security

Fixed CVE-2026-42508, CVE-2026-39834, CVE-2026-39832, CVE-2026-39831, CVE-2026-46595 in google-osconfig-agent.

### Security

Fixed KCTF-d095321 in the Linux kernel.

### Security

Updated app-arch/brotli to 1.0.10. This resolves CVE-2026-111497.

### Change



### cos-125-19216-760-32

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.113](https://cos.googlesource.com/third_party/kernel/+/44bf8b7767ac63010cad3d8a3afa241b262193de ) | v27.5.1 | v2.2.7 | [See List](https://storage.googleapis.com/cos-tools/19216.760.32/lakitu/gpu_driver_versions.textproto) |

### Fixed

Fixed an IDPF bug that could cause indefinite IPv4 route loss after a hard NIC reset.

### Security

Fixed CVE-2024-41110, CVE-2026-33186 in cri-tools.

### Security

Fixed CVE-2026-33186 in cni-plugins.

### Security

Fixed CVE-2026-33186 in containerd.

### Security

Fixed CVE-2026-33186 in guest-agent.

### Security

Fixed CVE-2026-39832, CVE-2026-33186, CVE-2026-46595, CVE-2026-39831 in docker.

### Security

Fixed CVE-2026-39834, CVE-2026-39831 in google-osconfig-agent.

### Security

Fixed CVE-2026-77214 in dev-libs/expat.

### Security

Fixed KCTF-d095321 in the Linux kernel.

### Security

Updated app-arch/brotli to 1.0.10. This resolves CVE-2026-111497.

### Change



### cos-133-19999-44-174

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.55](https://cos.googlesource.com/third_party/kernel/+/ebad2aad500721882e43d07ea6b43fef5882463d ) | v29.4.3 | v2.4.1 | [See List](https://storage.googleapis.com/cos-tools/19999.44.174/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-42508, CVE-2026-39830, CVE-2026-39833 in google-osconfig-agent.

### Security

Fixed CVE-2026-82474 in app-admin/sudo.

### Security

Updated app-arch/brotli to 1.0.10. This resolves CVE-2026-111497.

### Security

Fixed CVE-2026-98432 in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: fs.epoll.max\_user\_watches: 1807671 -> 1807627
* Changed: fs.fanotify.max\_user\_marks: 68382 -> 68378
* Changed: fs.inotify.max\_user\_watches: 64161 -> 64158
* Changed: kernel.threads-max: 63445 -> 63443
* Changed: net.ipv4.tcp\_mem: 93972 125298 187944 -> 93969 125295 187938
* Changed: net.ipv4.udp\_mem: 187947 250597 375894 -> 187941 250590 375882
* Changed: user.max\_cgroup\_namespaces: 31722 -> 31721
* Changed: user.max\_fanotify\_marks: 68382 -> 68378
* Changed: user.max\_inotify\_watches: 64161 -> 64158
* Changed: user.max\_ipc\_namespaces: 31722 -> 31721
* Changed: user.max\_mnt\_namespaces: 31722 -> 31721
* Changed: user.max\_net\_namespaces: 31722 -> 31721
* Changed: user.max\_pid\_namespaces: 31722 -> 31721
* Changed: user.max\_time\_namespaces: 31722 -> 31721
* Changed: user.max\_user\_namespaces: 31722 -> 31721
* Changed: user.max\_uts\_namespaces: 31722 -> 31721

---
## 2026-10-27

### Change



### cos-dev-138-20248-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.57](https://cos.googlesource.com/third_party/kernel/+/8d63d0a98e25398e4dda752bc9b925ab47532d8d ) | v29.4.3 | v2.4.1 | [See List](https://storage.googleapis.com/cos-tools/20248.0.0/lakitu/gpu_driver_versions.textproto) |

### Change

Updated the Linux kernel to v6.18.57.

### Change

Upgraded sys-apps/casfs to v0.1.24.

### Feature

Added KVM virtualization support for AMD CPUID faulting.

### Feature

Added nvidia-container-toolkit to ARM images.

### Fixed

Updated cos-gpu-installer to v2.7.11 and toolbox to v20261020.

### Fixed

Upgraded app-editors/vim to v9.2.1152, Upgraded app-editors/vim-core to v9.2.1152.

### Fixed

Upgraded app-misc/ca-certificates to v20260816.3.125. This removes the certificates affected by the eMudhra intermediate certificate compromise.

### Fixed

Upgraded dev-libs/nss to v3.131.1. This removes the certificates affected by the eMudhra intermediate certificate compromise.

### Fixed

Upgraded sys-libs/glibc to v2.41-r5.

### Security

Fixed CVE-2024-4741 in dev-libs/openssl.

### Security

Fixed CVE-2026-33186 in cri-tools.

### Security

Fixed CVE-2026-39830 in guest-agent.

### Security

Fixed CVE-2026-39831 in node-problem-detector.

### Security

Fixed CVE-2026-39831, CVE-2026-46595 in docker.

### Security

Fixed CVE-2026-39832, CVE-2026-46595 in kubernetes.

### Security

Fixed CVE-2026-39833 in nvidia-container-toolkit.

### Security

Fixed CVE-2026-42508, CVE-2026-39830, CVE-2026-39834 in google-guest-agent.

### Security

Fixed CVE-2026-46595, CVE-2026-39831 in google-osconfig-agent.

### Security

Fixed CVE-2026-46595, CVE-2026-39832 in cri-tools.

### Security

Fixed CVE-2026-5435 in sys-libs/glibc.

### Security

Fixed CVE-2026-82474 in app-admin/sudo.

### Security

Fixed CVE-2026-84445, CVE-2026-24051, CVE-2026-84304, CVE-2026-39831, CVE-2026-39829, CVE-2026-39834, CVE-2026-34986, CVE-2026-39835, CVE-2026-39832, CVE-2026-39827, CVE-2026-81870, CVE-2026-46598, CVE-2026-29181, CVE-2026-39830, CVE-2026-46595, CVE-2026-39828, CVE-2026-25680, CVE-2026-39833, CVE-2026-39883, CVE-2026-84303, CVE-2026-46597, CVE-2026-42508 in cos-extensions.

### Security

Fixed CVE-2026-98432 in the Linux kernel.

### Security

Fixed CVE-2026-99999 in the Linux kernel.

### Security

Upgraded dev-lang/go to v1.26.10. This fixes CVE-2026-111943.

### Security

Upgraded dev-lang/go to v1.26.5. This fixes CVE-2026-39822.

### Security

Upgraded dev-lang/go to v1.26.9. This fixes CVE-2026-94447.

### Security

Upgraded dev-lang/python to v3.13.15. This fixes CVE-2026-15308.

### Security

Upgraded dev-lang/python to v3.13.16. This fixes CVE-2026-19445.

### Change



### cos-125-19216-760-20

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.113](https://cos.googlesource.com/third_party/kernel/+/c0c0e54972faeecef0eb8728e9c1d6291f4f7dee ) | v27.5.1 | v2.2.7 | [See List](https://storage.googleapis.com/cos-tools/19216.760.20/lakitu/gpu_driver_versions.textproto) |

### Change

Updated app-admin/google-guest-configs to v20261025.00.

### Security

Fixed CVE-2026-33186 in google-osconfig-agent.

### Security

Fixed CVE-2026-82474 in app-admin/sudo.

### Change

Runtime sysctl changes:

* Changed: fs.epoll.max\_user\_watches: 1808562 -> 1808517
* Changed: fs.fanotify.max\_user\_marks: 68416 -> 68412
* Changed: fs.inotify.max\_user\_watches: 64192 -> 64189
* Changed: kernel.threads-max: 63183 -> 63178
* Changed: net.ipv4.tcp\_mem: 94020 125361 188040 -> 94017 125357 188034
* Changed: net.ipv4.udp\_mem: 188040 250722 376080 -> 188034 250715 376068
* Changed: user.max\_cgroup\_namespaces: 31591 -> 31589
* Changed: user.max\_fanotify\_marks: 68416 -> 68412
* Changed: user.max\_inotify\_watches: 64192 -> 64189
* Changed: user.max\_ipc\_namespaces: 31591 -> 31589
* Changed: user.max\_mnt\_namespaces: 31591 -> 31589
* Changed: user.max\_net\_namespaces: 31591 -> 31589
* Changed: user.max\_pid\_namespaces: 31591 -> 31589
* Changed: user.max\_time\_namespaces: 31591 -> 31589
* Changed: user.max\_user\_namespaces: 31591 -> 31589
* Changed: user.max\_uts\_namespaces: 31591 -> 31589

### Change



### cos-129-19506-578-21

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.113](https://cos.googlesource.com/third_party/kernel/+/120d67cd4f74b312486d3b1efa79fde8fa440eaa ) | v27.5.1 | v2.2.7 | [See List](https://storage.googleapis.com/cos-tools/19506.578.21/lakitu/gpu_driver_versions.textproto) |

### Change

Updated app-admin/google-guest-configs to v20261025.00.

### Security

Fixed CVE-2026-77214 in dev-libs/expat.

### Change

Runtime sysctl changes:

* Changed: fs.epoll.max\_user\_watches: 1808562 -> 1808517
* Changed: fs.fanotify.max\_user\_marks: 68416 -> 68412
* Changed: fs.inotify.max\_user\_watches: 64192 -> 64189
* Changed: kernel.threads-max: 63183 -> 63178
* Changed: net.ipv4.tcp\_mem: 94020 125361 188040 -> 94017 125357 188034
* Changed: net.ipv4.udp\_mem: 188040 250722 376080 -> 188034 250715 376068
* Changed: user.max\_cgroup\_namespaces: 31591 -> 31589
* Changed: user.max\_fanotify\_marks: 68416 -> 68412
* Changed: user.max\_inotify\_watches: 64192 -> 64189
* Changed: user.max\_ipc\_namespaces: 31591 -> 31589
* Changed: user.max\_mnt\_namespaces: 31591 -> 31589
* Changed: user.max\_net\_namespaces: 31591 -> 31589
* Changed: user.max\_pid\_namespaces: 31591 -> 31589
* Changed: user.max\_time\_namespaces: 31591 -> 31589
* Changed: user.max\_user\_namespaces: 31591 -> 31589
* Changed: user.max\_uts\_namespaces: 31591 -> 31589

### Change



### cos-121-18867-652-12

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.159](https://cos.googlesource.com/third_party/kernel/+/f32de83646bdc7b4c004477f6c4977ebd5b03cd7 ) | v27.5.1 | v2.0.10 | [See List](https://storage.googleapis.com/cos-tools/18867.652.12/lakitu/gpu_driver_versions.textproto) |

### Change

Updated app-admin/google-guest-configs to v20261025.00.

### Security

Fixed CVE-2026-33186 in google-osconfig-agent.

### Change

Runtime sysctl changes:

* Changed: fs.epoll.max\_user\_watches: 1809051 -> 1809007
* Changed: kernel.threads-max: 63204 -> 63199
* Changed: net.ipv4.tcp\_mem: 94044 125395 188088 -> 94041 125391 188082
* Changed: net.ipv4.udp\_mem: 188091 250790 376182 -> 188085 250783 376170
* Changed: user.max\_cgroup\_namespaces: 31602 -> 31599
* Changed: user.max\_ipc\_namespaces: 31602 -> 31599
* Changed: user.max\_mnt\_namespaces: 31602 -> 31599
* Changed: user.max\_net\_namespaces: 31602 -> 31599
* Changed: user.max\_pid\_namespaces: 31602 -> 31599
* Changed: user.max\_time\_namespaces: 31602 -> 31599
* Changed: user.max\_user\_namespaces: 31602 -> 31599
* Changed: user.max\_uts\_namespaces: 31602 -> 31599

### Change



### cos-beta-133-19999-44-170

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.55](https://cos.googlesource.com/third_party/kernel/+/90c4c51012dc5bb5d116a470e49476dd9dd3998c ) | v29.4.3 | v2.4.1 | [See List](https://storage.googleapis.com/cos-tools/19999.44.170/lakitu/gpu_driver_versions.textproto) |

### Change

Updated app-admin/google-guest-configs to v20261025.00.

---
## 2026-10-22

### Change



### cos-133-19999-44-159

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.55](https://cos.googlesource.com/third_party/kernel/+/90c4c51012dc5bb5d116a470e49476dd9dd3998c ) | v29.4.3 | v2.4.1 | [See List](https://storage.googleapis.com/cos-tools/19999.44.159/lakitu/gpu_driver_versions.textproto) |

### Feature

Added KVM virtualization support for AMD CPUID faulting.

### Feature

Added nvidia-container-toolkit to ARM images.

### Fixed

Added support for net-fs/lustre-client-drivers v2.14.0\_p262-r1.

### Fixed

Updated cos-gpu-installer to v2.7.11 and toolbox to v20261020.

### Fixed

Upgraded app-editors/vim to v9.2.1152, Upgraded app-editors/vim-core to v9.2.1152.

### Fixed

Upgraded app-misc/ca-certificates to v20260816.3.125. This removes the certificates affected by the eMudhra intermediate certificate compromise.

### Fixed

Upgraded dev-libs/nss to v3.131.1. This removes the certificates affected by the eMudhra intermediate certificate compromise.

### Security

Fix CVE-2026-80256 in net-misc/curl.

### Security

Fixed CVE-2026-33186 in cri-tools.

### Security

Fixed CVE-2026-33186 in google-osconfig-agent.

### Security

Fixed CVE-2026-39830 in cos-extensions.

### Security

Fixed CVE-2026-39831 in node-problem-detector.

### Security

Fixed CVE-2026-39832, CVE-2026-39833 in docker.

### Security

Fixed CVE-2026-39832, CVE-2026-39834, CVE-2026-39830, CVE-2026-42508 in google-guest-agent.

### Security

Fixed CVE-2026-39832, CVE-2026-46595 in kubernetes.

### Security

Fixed CVE-2026-39833 in nvidia-container-toolkit.

### Security

Fixed CVE-2026-42508 in guest-agent.

### Security

Fixed CVE-2026-46595, CVE-2026-39832 in cri-tools.

### Security

Fixed CVE-2026-5435 in sys-libs/glibc.

### Security

Upgraded dev-lang/go to v1.26.10. This fixes CVE-2026-111943.

### Change

Runtime sysctl changes:

* Changed: fs.epoll.max\_user\_watches: 1807627 -> 1807671
* Changed: fs.fanotify.max\_user\_marks: 68378 -> 68382
* Changed: fs.inotify.max\_user\_watches: 64158 -> 64161
* Changed: kernel.threads-max: 63443 -> 63445
* Changed: net.ipv4.tcp\_mem: 93969 125295 187938 -> 93972 125298 187944
* Changed: net.ipv4.udp\_mem: 187941 250590 375882 -> 187947 250597 375894
* Changed: user.max\_cgroup\_namespaces: 31721 -> 31722
* Changed: user.max\_fanotify\_marks: 68378 -> 68382
* Changed: user.max\_inotify\_watches: 64158 -> 64161
* Changed: user.max\_ipc\_namespaces: 31721 -> 31722
* Changed: user.max\_mnt\_namespaces: 31721 -> 31722
* Changed: user.max\_net\_namespaces: 31721 -> 31722
* Changed: user.max\_pid\_namespaces: 31721 -> 31722
* Changed: user.max\_time\_namespaces: 31721 -> 31722
* Changed: user.max\_user\_namespaces: 31721 -> 31722
* Changed: user.max\_uts\_namespaces: 31721 -> 31722

### Change



### cos-125-19216-760-8

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.113](https://cos.googlesource.com/third_party/kernel/+/bac32aa947d1d7d52552c51d3bd2f355ecc21464 ) | v27.5.1 | v2.2.7 | [See List](https://storage.googleapis.com/cos-tools/19216.760.8/lakitu/gpu_driver_versions.textproto) |

### Announcement

This is an [LTS Refresh release.](https://docs.cloud.google.com/container-optimized-os/docs/concepts/versioning#lts_refresh_releases)

### Fixed

Updated cos-gpu-installer to v2.7.11 and toolbox to v20261020.

### Fixed

Upgraded app-misc/ca-certificates to v20260816.3.125. This removes the certificates affected by the eMudhra intermediate certificate compromise.

### Fixed

Upgraded dev-libs/nss to v3.131.1. This removes the certificates affected by the eMudhra intermediate certificate compromise.

### Security

Fixed CVE-2026-111943 in dev-lang/go.

### Security

Fixed CVE-2026-39831 in guest-agent.

### Security

Fixed CVE-2026-39831 in node-problem-detector.

### Security

Fixed CVE-2026-39832, CVE-2026-39831 in cos-extensions.

### Security

Fixed CVE-2026-39833 in nvidia-container-toolkit.

### Security

Fixed CVE-2026-39833, CVE-2024-28180, CVE-2025-11065, CVE-2026-25680, CVE-2025-47914, GHSA-w67g-5rqw-f597, CVE-2026-84304, GHSA-fv92-fjc5-jj9h, CVE-2023-47108, CVE-2024-51744, CVE-2026-35469, CVE-2025-65637, CVE-2025-30204, CVE-2024-45337, CVE-2025-52565, CVE-2026-42508, CVE-2026-46598, CVE-2023-45142, CVE-2024-45310, CVE-2026-39830, CVE-2026-41579, CVE-2026-46595, CVE-2024-24786, CVE-2026-39832, CVE-2026-10722, CVE-2026-39831, CVE-2025-22869 in kubernetes.

### Security

Fixed CVE-2026-42508, CVE-2026-46595 in cri-tools.

### Security

Fixed CVE-2026-46595 in google-guest-agent.

### Security

Fixed CVE-2026-46595, CVE-2026-42508 in google-osconfig-agent.

### Security

Fixed CVE-2026-98432 in the Linux kernel.

### Change



### cos-121-18867-652-7

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.159](https://cos.googlesource.com/third_party/kernel/+/f32de83646bdc7b4c004477f6c4977ebd5b03cd7 ) | v27.5.1 | v2.0.10 | [See List](https://storage.googleapis.com/cos-tools/18867.652.7/lakitu/gpu_driver_versions.textproto) |

### Announcement

This is an [LTS Refresh release.](https://docs.cloud.google.com/container-optimized-os/docs/concepts/versioning#lts_refresh_releases)

### Fixed

Updated cos-gpu-installer to v2.7.11 and toolbox to v20261020.

### Fixed

Upgraded app-misc/ca-certificates to v20260816.3.125. This removes the certificates affected by the eMudhra intermediate certificate compromise.

### Fixed

Upgraded dev-libs/nss to v3.131.1. This removes the certificates affected by the eMudhra intermediate certificate compromise.

### Security

Fixed CVE-2026-111943 in dev-lang/go.

### Security

Fixed CVE-2026-39830 in google-osconfig-agent.

### Security

Fixed CVE-2026-39831 in node-problem-detector.

### Security

Fixed CVE-2026-39832 in cos-extensions.

### Security

Fixed CVE-2026-39833 in nvidia-container-toolkit.

### Security

Fixed CVE-2026-39833, CVE-2024-28180, CVE-2025-11065, CVE-2026-25680, CVE-2025-47914, GHSA-w67g-5rqw-f597, CVE-2026-84304, GHSA-fv92-fjc5-jj9h, CVE-2023-47108, CVE-2024-51744, CVE-2026-35469, CVE-2025-65637, CVE-2025-30204, CVE-2024-45337, CVE-2025-52565, CVE-2026-42508, CVE-2026-46598, CVE-2023-45142, CVE-2024-45310, CVE-2026-39830, CVE-2026-41579, CVE-2026-46595, CVE-2024-24786, CVE-2026-39832, CVE-2026-10722, CVE-2026-39831, CVE-2025-22869 in kubernetes.

### Security

Fixed CVE-2026-42508, CVE-2026-46595 in cri-tools.

### Security

Fixed CVE-2026-42508, CVE-2026-46595, CVE-2026-39831, CVE-2026-39830 in containerd.

### Security

Fixed CVE-2026-46595 in guest-agent.

### Security

Fixed CVE-2026-98432 in the Linux kernel.

### Change



### cos-129-19506-578-9

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.113](https://cos.googlesource.com/third_party/kernel/+/38d8fc183d307b8c9fd3db3d33f44d32f55ae31e ) | v27.5.1 | v2.2.7 | [See List](https://storage.googleapis.com/cos-tools/19506.578.9/lakitu/gpu_driver_versions.textproto) |

### Announcement

This is an [LTS Refresh release.](https://docs.cloud.google.com/container-optimized-os/docs/concepts/versioning#lts_refresh_releases)

### Fixed

Updated cos-gpu-installer to v2.7.11 and toolbox to v20261020.

### Fixed

Upgraded app-misc/ca-certificates to v20260816.3.125. This removes the certificates affected by the eMudhra intermediate certificate compromise.

### Fixed

Upgraded dev-libs/nss to v3.131.1. This removes the certificates affected by the eMudhra intermediate certificate compromise.

### Security

Fixed CVE-2026-111943 in dev-lang/go.

### Security

Fixed CVE-2026-33186 in cri-tools.

### Security

Fixed CVE-2026-39831 in node-problem-detector.

### Security

Fixed CVE-2026-39833 in nvidia-container-toolkit.

### Security

Fixed CVE-2026-46595, CVE-2026-39832 in cri-tools.

### Security

Fixed CVE-2026-98432 in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: fs.epoll.max\_user\_watches: 1808517 -> 1808562
* Changed: fs.fanotify.max\_user\_marks: 68412 -> 68416
* Changed: fs.inotify.max\_user\_watches: 64189 -> 64192
* Changed: kernel.threads-max: 63178 -> 63183
* Changed: net.ipv4.tcp\_mem: 94017 125357 188034 -> 94020 125361 188040
* Changed: net.ipv4.udp\_mem: 188034 250715 376068 -> 188040 250722 376080
* Changed: user.max\_cgroup\_namespaces: 31589 -> 31591
* Changed: user.max\_fanotify\_marks: 68412 -> 68416
* Changed: user.max\_inotify\_watches: 64189 -> 64192
* Changed: user.max\_ipc\_namespaces: 31589 -> 31591
* Changed: user.max\_mnt\_namespaces: 31589 -> 31591
* Changed: user.max\_net\_namespaces: 31589 -> 31591
* Changed: user.max\_pid\_namespaces: 31589 -> 31591
* Changed: user.max\_time\_namespaces: 31589 -> 31591
* Changed: user.max\_user\_namespaces: 31589 -> 31591
* Changed: user.max\_uts\_namespaces: 31589 -> 31591

---
## 2026-10-19

### Change



### cos-129-19506-549-22

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.112](https://cos.googlesource.com/third_party/kernel/+/f4481ae514bfb44391addf1ce0dc85a372e5023f ) | v27.5.1 | v2.2.7 | [See List](https://storage.googleapis.com/cos-tools/19506.549.22/lakitu/gpu_driver_versions.textproto) |

### Fixed

Added support for loading the pci-pf-stub module.

### Fixed

Fix docker cp failure when copying to/from containers with nested bind mounts.

### Fixed

Upgraded app-editors/vim to v9.2.1152, Upgraded app-editors/vim-core to v9.2.1152.

### Security

Fix CVE-2026-19445 by upgrading to python 3.11.17.

### Security

Fix CVE-2026-82474 on app-admin/sudo

### Security

Fixed CVE-2026-5435 in sys-libs/glibc.

### Security

Fixed CVE-2026-99999 in the Linux kernel.

### Security

Upgraded dev-lang/python to v3.11.16. This fixes CVE-2026-6100.

### Change



### cos-125-19216-739-16

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.112](https://cos.googlesource.com/third_party/kernel/+/d70e5f8042c76c3a2b0c640806692e13ddae3ecf ) | v27.5.1 | v2.2.7 | [See List](https://storage.googleapis.com/cos-tools/19216.739.16/lakitu/gpu_driver_versions.textproto) |

### Fixed

Added support for loading the pci-pf-stub module.

### Fixed

Fix docker cp failure when copying to/from containers with nested bind mounts.

### Fixed

Upgraded app-editors/vim to v9.2.1125, Upgraded app-editors/vim-core to v9.2.1125.

### Security

Fix CVE-2026-19445 by upgrading to python 3.11.17.

### Security

Fixed CVE-2026-5435 in sys-libs/glibc.

### Security

Fixed CVE-2026-99999 in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: fs.epoll.max\_user\_watches: 1808517 -> 1808562
* Changed: fs.fanotify.max\_user\_marks: 68412 -> 68416
* Changed: fs.inotify.max\_user\_watches: 64189 -> 64192
* Changed: kernel.threads-max: 63178 -> 63183
* Changed: net.ipv4.tcp\_mem: 94017 125357 188034 -> 94020 125361 188040
* Changed: net.ipv4.udp\_mem: 188034 250715 376068 -> 188040 250722 376080
* Changed: user.max\_cgroup\_namespaces: 31589 -> 31591
* Changed: user.max\_fanotify\_marks: 68412 -> 68416
* Changed: user.max\_inotify\_watches: 64189 -> 64192
* Changed: user.max\_ipc\_namespaces: 31589 -> 31591
* Changed: user.max\_mnt\_namespaces: 31589 -> 31591
* Changed: user.max\_net\_namespaces: 31589 -> 31591
* Changed: user.max\_pid\_namespaces: 31589 -> 31591
* Changed: user.max\_time\_namespaces: 31589 -> 31591
* Changed: user.max\_user\_namespaces: 31589 -> 31591
* Changed: user.max\_uts\_namespaces: 31589 -> 31591

### Change



### cos-121-18867-638-13

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.158](https://cos.googlesource.com/third_party/kernel/+/3220615da162e0194ca698feb342f7985fdc2709 ) | v27.5.1 | v2.0.10 | [See List](https://storage.googleapis.com/cos-tools/18867.638.13/lakitu/gpu_driver_versions.textproto) |

### Fixed

Fix docker cp failure when copying to/from containers with nested bind mounts.

### Fixed

Upgraded app-editors/vim to v9.2.1152, Upgraded app-editors/vim-core to v9.2.1152.

### Security

Fixed CVE-2026-5435 in sys-libs/glibc.

### Security

Fixed CVE-2026-82474 in app-admin/sudo.

### Security

Fixed CVE-2026-99999 in the Linux kernel.

### Security

Upgraded dev-lang/python to v3.11.17. This fixes CVE-2026-19445.

### Change

Runtime sysctl changes:

* Changed: fs.epoll.max\_user\_watches: 1809007 -> 1809051
* Changed: kernel.threads-max: 63199 -> 63204
* Changed: net.ipv4.tcp\_mem: 94041 125391 188082 -> 94044 125395 188088
* Changed: net.ipv4.udp\_mem: 188085 250783 376170 -> 188091 250790 376182
* Changed: user.max\_cgroup\_namespaces: 31599 -> 31602
* Changed: user.max\_ipc\_namespaces: 31599 -> 31602
* Changed: user.max\_mnt\_namespaces: 31599 -> 31602
* Changed: user.max\_net\_namespaces: 31599 -> 31602
* Changed: user.max\_pid\_namespaces: 31599 -> 31602
* Changed: user.max\_time\_namespaces: 31599 -> 31602
* Changed: user.max\_user\_namespaces: 31599 -> 31602
* Changed: user.max\_uts\_namespaces: 31599 -> 31602

---
## 2026-10-12

### Change



### cos-dev-138-20198-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.55](https://cos.googlesource.com/third_party/kernel/+/bdbde7078cc46500653d60b76e7490df2fdbbee5 ) | v29.4.3 | v2.4.1 | [See List](https://storage.googleapis.com/cos-tools/20198.0.0/lakitu/gpu_driver_versions.textproto) |

### Change

Updated default cos-gpu-installer version to v2.7.9. It
installs ucodes firmwares for VR200.

### Change

Updated the Linux kernel to v6.18.55.

### Feature

Enabled CONFIG\_ARM\_CCA\_GUEST in the Linux kernel for ARM64 to support guest attestation on Arm CCA Confidential VMs.

### Feature

Security: Disable Magic SysRq for gmec-tdx-kernel-host

### Fixed

Added support for net-fs/lustre-client-drivers v2.14.0\_p262-r1

### Fixed

Added support for net-fs/lustre-client-drivers v2.14.0\_p262.

### Fixed

Added the "watchdog\_timeout" module parameter to the idpf driver.

### Fixed

Updated app-admin/google-guest-configs to v20260928.00.

### Fixed

Upgraded app-admin/google-guest-configs to v20260928.00.

### Fixed

Upgraded app-admin/oslogin to v20260924.00.

### Fixed

Upgraded app-containers/runc to v1.5.2, Upgraded app-containers/runc-test to v1.5.2.

### Fixed

Upgraded dev-libs/expat to v2.8.5.

### Fixed

Upgraded dev-libs/libgcrypt to v1.12.4.

### Fixed

Upgraded dev-libs/libpcre2 to v10.49.

### Fixed

Upgraded dev-python/oauthlib to v4.0.0.

### Fixed

Upgraded sys-apps/pv to v1.12.0.

### Fixed

Upgraded sys-apps/xemu to v0.0.11.

### Security

Fixed CVE-2026-18220 in sys-libs/binutils-libs.

### Security

Fixed CVE-2026-5450 in sys-libs/glibc.

### Change



### cos-133-19999-44-126

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.55](https://cos.googlesource.com/third_party/kernel/+/e4cb133e82a5c21d80531e07527d018402f04630 ) | v29.4.3 | v2.4.1 | [See List](https://storage.googleapis.com/cos-tools/19999.44.126/lakitu/gpu_driver_versions.textproto) |

### Change

Fixed an issue where openssl 3.2 was being incorrectly
installed. Openssl is now on version 3.5.7.

### Change

Updated dev-libs/openssl to v3.5.9.

### Fixed

Upgraded app-admin/oslogin to v20261006.00.

### Fixed

Upgraded app-arch/gzip to v1.15.

### Fixed

Upgraded dev-libs/expat to v2.9.0.

### Fixed

Upgraded dev-libs/xxhash to v0.8.3-r2.

### Fixed

Upgraded net-misc/openssh to v10.4\_p1-r1.

### Fixed

Upgraded sys-apps/less to v710.

### Security

Fixed CVE-2026-18220 in sys-libs/binutils-libs.

### Security

Fixed CVE-2026-5450 in sys-libs/glibc.

### Security

Patch CVE-2026-49264, CVE-2026-49265 on dev-python/oauthlib.

### Change

Runtime sysctl changes:

* Changed: kernel.threads-max: 63444 -> 63443
* Changed: net.ipv4.udp\_mem: 187941 250591 375882 -> 187941 250590 375882
* Changed: user.max\_cgroup\_namespaces: 31722 -> 31721
* Changed: user.max\_ipc\_namespaces: 31722 -> 31721
* Changed: user.max\_mnt\_namespaces: 31722 -> 31721
* Changed: user.max\_net\_namespaces: 31722 -> 31721
* Changed: user.max\_pid\_namespaces: 31722 -> 31721
* Changed: user.max\_time\_namespaces: 31722 -> 31721
* Changed: user.max\_user\_namespaces: 31722 -> 31721
* Changed: user.max\_uts\_namespaces: 31722 -> 31721

### Change



### cos-121-18867-638-5

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.158](https://cos.googlesource.com/third_party/kernel/+/ed1f77ef4535cd613776d78cf046773a9d90789b ) | v27.5.1 | v2.0.10 | [See List](https://storage.googleapis.com/cos-tools/18867.638.5/lakitu/gpu_driver_versions.textproto) |

### Announcement

This is an [LTS Refresh release.](https://docs.cloud.google.com/container-optimized-os/docs/concepts/versioning#lts_refresh_releases)

### Fixed

Added support for net-fs/lustre-client-drivers v2.14.0\_p262-r1

### Fixed

Added support for net-fs/lustre-client-drivers v2.14.0\_p262.

### Security

Fixed CVE-2026-18220 in sys-libs/binutils-libs.

### Security

Fixed CVE-2026-5450 in sys-libs/glibc.

### Security

Patch CVE-2026-49264, CVE-2026-49265 on dev-python/oauthlib.

### Change



### cos-129-19506-549-7

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.112](https://cos.googlesource.com/third_party/kernel/+/e0eda3654b9ec529967ef7a996ea61b8f133bb95 ) | v27.5.1 | v2.2.7 | [See List](https://storage.googleapis.com/cos-tools/19506.549.7/lakitu/gpu_driver_versions.textproto) |

### Announcement

This is an [LTS Refresh release.](https://docs.cloud.google.com/container-optimized-os/docs/concepts/versioning#lts_refresh_releases)

### Fixed

Added support for lustre v2.14.0\_p262-r1

### Security

Fixed CVE-2026-18220 in sys-libs/binutils-libs.

### Security

Fixed CVE-2026-5450 in sys-libs/glibc.

### Security

Patch CVE-2026-49264, CVE-2026-49265 on dev-python/oauthlib.

### Change



### cos-125-19216-739-5

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.112](https://cos.googlesource.com/third_party/kernel/+/91e56902b9c6999dabbff541fd5baf20aee3108b ) | v27.5.1 | v2.2.7 | [See List](https://storage.googleapis.com/cos-tools/19216.739.5/lakitu/gpu_driver_versions.textproto) |

### Announcement

This is an [LTS Refresh release.](https://docs.cloud.google.com/container-optimized-os/docs/concepts/versioning#lts_refresh_releases)

### Fixed

Added support for lustre v2.14.0\_p262-r1

### Security

Fixed CVE-2026-18220 in sys-libs/binutils-libs.

### Security

Fixed CVE-2026-5450 in sys-libs/glibc.

### Security

Patch CVE-2026-49264, CVE-2026-49265 on dev-python/oauthlib.

---
## 2026-10-06

### Change



### cos-129-19506-505-25

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.110](https://cos.googlesource.com/third_party/kernel/+/e8aea8a5b77baffbe8202925d0d4857248041049 ) | v27.5.1 | v2.2.7 | [See List](https://storage.googleapis.com/cos-tools/19506.505.25/lakitu/gpu_driver_versions.textproto) |

### Change

Updated dev-libs/openssl to v3.5.9.

### Fixed

Added support for NVIDIA driver v595.91.07.

### Fixed

Added support for net-fs/lustre-client-drivers v2.14.0\_p262.

### Fixed

Added the "watchdog\_timeout" module parameter to the idpf driver.

### Fixed

Rebuilt Go binaries with Go 1.25.14.

### Fixed

Upgraded app-admin/google-guest-configs to v20260928.00.

### Fixed

Upgraded dev-libs/expat to v2.8.5.

### Fixed

Upgraded sys-apps/xemu to v0.0.11.

### Fixed

Upgraded sys-libs/timezone-data to v2026e.

### Fixed

Upgraded sys-process/lsof to v4.99.7.

### Security

Fixed CVE-2026-5928 in sys-libs/glibc.

### Security

Upgraded dev-libs/libxml2 to v2.15.4. This fixes CVE-2026-86140.

### Change



### cos-125-19216-700-23

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.110](https://cos.googlesource.com/third_party/kernel/+/016be3984fda059a05c980c7133651fec7536d1c ) | v27.5.1 | v2.2.7 | [See List](https://storage.googleapis.com/cos-tools/19216.700.23/lakitu/gpu_driver_versions.textproto) |

### Change

Updated dev-libs/openssl to v3.5.9.

### Fixed

Added support for net-fs/lustre-client-drivers v2.14.0\_p262.

### Fixed

Added the "watchdog\_timeout" module parameter to the idpf driver.

### Fixed

Upgraded app-admin/google-guest-configs to v20260928.00.

### Fixed

Upgraded dev-libs/expat to v2.8.5.

### Fixed

Upgraded sys-apps/xemu to v0.0.11.

### Fixed

Upgraded sys-process/lsof to v4.99.7.

### Security

Fixed CVE-2026-5928 in sys-libs/glibc.

### Security

Upgraded dev-libs/libxml2 to v2.15.4. This fixes CVE-2026-86140.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250714 376068 -> 188034 250715 376068

### Change



### cos-133-19999-44-106

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.53](https://cos.googlesource.com/third_party/kernel/+/b72635466157d63e31f9ccfb6ae86ca6683ba729 ) | v29.4.3 | v2.4.1 | [See List](https://storage.googleapis.com/cos-tools/19999.44.106/lakitu/gpu_driver_versions.textproto) |

### Change

Updated default cos-gpu-installer version to v2.7.9. It
installs ucodes firmwares for VR200.

### Fixed

Updated app-admin/google-guest-configs to v20260928.00.

### Fixed

Upgraded app-admin/oslogin to v20260924.00.

### Fixed

Upgraded sys-apps/xemu to v0.0.11.

### Change

Runtime sysctl changes:

* Changed: kernel.threads-max: 63443 -> 63444
* Changed: net.ipv4.udp\_mem: 187941 250590 375882 -> 187941 250591 375882
* Changed: user.max\_cgroup\_namespaces: 31721 -> 31722
* Changed: user.max\_ipc\_namespaces: 31721 -> 31722
* Changed: user.max\_mnt\_namespaces: 31721 -> 31722
* Changed: user.max\_net\_namespaces: 31721 -> 31722
* Changed: user.max\_pid\_namespaces: 31721 -> 31722
* Changed: user.max\_time\_namespaces: 31721 -> 31722
* Changed: user.max\_user\_namespaces: 31721 -> 31722
* Changed: user.max\_uts\_namespaces: 31721 -> 31722

### Change



### cos-121-18867-624-8

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.157](https://cos.googlesource.com/third_party/kernel/+/d3eba511730ad022ab42709e5700ada54b787344 ) | v27.5.1 | v2.0.10 | [See List](https://storage.googleapis.com/cos-tools/18867.624.8/lakitu/gpu_driver_versions.textproto) |

### Change

Ensure time sync prior to TLS handshake.

### Fixed

Updated app-admin/google-guest-configs to v20260928.00.

### Fixed

Upgraded sys-apps/xemu to v0.0.11.

### Security

Upgraded dev-libs/libxml2 to v2.15.4. This fixes CVE-2026-86140.

---
## 2026-09-28

### Change



### cos-dev-138-20162-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.51](https://cos.googlesource.com/third_party/kernel/+/e2eaa37d91b2b8020497e55ee941fa23bb334d64 ) | v29.4.3 | v2.4.1 | [See List](https://storage.googleapis.com/cos-tools/20162.0.0/lakitu/gpu_driver_versions.textproto) |

### Change

Enabled automatic loading of RDMA kernel modules when CX-9 devices are detected.

### Change

Ensure time sync prior to TLS handshake.

### Change

Updated cos-gpu-installer to v2.7.8.

### Change

Updated google-guest-configs to v20260918.00.

### Change

Updated the Linux kernel to v6.18.51.

### Feature

Added support for loading the CephFS kernel driver.

### Fixed

Added support for NVIDIA driver v580.178.04.

### Fixed

Added support for NVIDIA driver v595.91.07.

### Fixed

Added support for bare metal TPUs.

### Fixed

Fixed a bug which could cause DOCA workloads to fail to initialize.

### Fixed

Fixed an issue where temporary efivarfs mounts under /tmp could persist after boot.

### Fixed

Upgraded app-admin/oslogin to v20260902.00.

### Fixed

Upgraded app-admin/sosreport to v4.12.0.

### Fixed

Upgraded app-arch/unzip to v6.0\_p31.

### Fixed

Upgraded app-arch/xz-utils to v5.8.4.

### Fixed

Upgraded app-misc/ca-certificates to v20260601.3.112.5.

### Fixed

Upgraded chromeos-base/chromeos-common-script to v0.0.1-r675.

### Fixed

Upgraded chromeos-base/debugd-client to v0.0.1-r2742.

### Fixed

Upgraded chromeos-base/google-breakpad to v2026.09.04.193747-r281.

### Fixed

Upgraded chromeos-base/power\_manager-client to v0.0.1-r2976.

### Fixed

Upgraded chromeos-base/session\_manager-client to v0.0.1-r2838.

### Fixed

Upgraded containerd and containerd-test to v2.4.1.

### Fixed

Upgraded dev-lang/luajit to v2.1.1787165859.

### Fixed

Upgraded dev-libs/expat to v2.8.4.

### Fixed

Upgraded dev-libs/json-c to v0.19-r2.

### Fixed

Upgraded dev-libs/libgcrypt to v1.12.3-r1.

### Fixed

Upgraded dev-libs/libpcre2 to v10.48.

### Fixed

Upgraded dev-libs/libxml2 to v2.15.4.

### Fixed

Upgraded dev-libs/xxhash to v0.8.3-r2.

### Fixed

Upgraded dev-python/pyjwt to v2.14.0.

### Fixed

Upgraded sys-devel/binutils-config to v5.6.

### Security

Fixed CVE-2026-0864 in dev-lang/python.

### Security

Fixed CVE-2026-56391 in sys-apps/coreutils.

### Security

Fixed CVE-2026-90054 in the Linux kernel.

### Security

Upgraded net-misc/rsync to version 3.5.0. This fixes CVE-2026-53791, CVE-2026-53784, CVE-2026-53786, CVE-2026-53789, CVE-2026-53795, CVE-2026-53797, CVE-2026-53798, CVE-2026-53799, CVE-2026-53800, CVE-2026-53801, CVE-2026-53802, CVE-2026-53803, CVE-2026-70455, CVE-2026-70457, CVE-2026-70459, CVE-2026-70461, and CVE-2026-70463.

### Change



### cos-133-19999-44-85

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.48](https://cos.googlesource.com/third_party/kernel/+/21a2b64279c09aacca101f3eeda3503a9fefeed0 ) | v29.4.3 | v2.4.1 | [See List](https://storage.googleapis.com/cos-tools/19999.44.85/lakitu/gpu_driver_versions.textproto) |

### Change

Enabled automatic loading of RDMA kernel modules when CX-9 devices are detected.

### Change

Ensure time sync prior to TLS handshake.

### Security

Fixed CVE-2026-0864 in dev-lang/python.

### Change

Updated cos-gpu-installer to v2.7.8.

### Change

Updated google-guest-configs to v20260918.00.

### Security

Upgraded net-misc/rsync to version 3.5.0. This fixes CVE-2026-53791, CVE-2026-53784, CVE-2026-53786, CVE-2026-53789, CVE-2026-53795, CVE-2026-53797, CVE-2026-53798, CVE-2026-53799, CVE-2026-53800, CVE-2026-53801, CVE-2026-53802, CVE-2026-53803, CVE-2026-70455, CVE-2026-70457, CVE-2026-70459, CVE-2026-70461, and CVE-2026-70463.

### Fixed

Added support for NVIDIA driver v580.178.04.

### Fixed

Added support for NVIDIA driver v595.91.07.

### Fixed

Added support for bare metal TPUs.

### Fixed

Fixed an issue where temporary efivarfs mounts under /tmp could persist after boot.

### Fixed

Upgraded app-admin/oslogin to v20260902.00.

### Fixed

Upgraded app-arch/zstd to v1.5.7-r1.

### Fixed

Upgraded containerd and containerd-test to v2.4.1.

### Fixed

Upgraded dev-libs/expat to v2.8.4.

### Fixed

Upgraded dev-libs/libverto to v0.3.2-r1.

### Fixed

Upgraded dev-libs/libxml2 to v2.15.4.

### Fixed

Upgraded dev-libs/popt to v1.19-r1.

### Security

Fixed CVE-2026-15308 in dev-lang/python.

### Change



### cos-125-19216-700-7

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.110](https://cos.googlesource.com/third_party/kernel/+/393cf3f7db2dfb458f3f1513e7eb6ef3a81930ba ) | v27.5.1 | v2.2.7 | [See List](https://storage.googleapis.com/cos-tools/19216.700.7/lakitu/gpu_driver_versions.textproto) |

### Announcement

This is an [LTS Refresh release.](https://docs.cloud.google.com/container-optimized-os/docs/concepts/versioning#lts_refresh_releases)

### Change

Ensure time sync prior to TLS handshake.

### Fixed

Added support for bare metal TPUs.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250715 376068 -> 188034 250714 376068

### Change



### cos-117-18613-767-2

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.157](https://cos.googlesource.com/third_party/kernel/+/04c29e4b70e72c933c0bf02443f8334f4bb78d32 ) | v24.0.9 | v1.7.34 | [See List](https://storage.googleapis.com/cos-tools/18613.767.2/lakitu/gpu_driver_versions.textproto) |

### Announcement

This is an [LTS Refresh release.](https://docs.cloud.google.com/container-optimized-os/docs/concepts/versioning#lts_refresh_releases)

### Change

Ensure time sync prior to TLS handshake.

### Fixed

Added support for bare metal TPUs.

### Fixed

Upgraded app-admin/google-guest-configs to v20260911.00.

### Change



### cos-129-19506-505-8

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.110](https://cos.googlesource.com/third_party/kernel/+/39c6d6f687e655460d68a8405647b6b44e6e688b ) | v27.5.1 | v2.2.7 | [See List](https://storage.googleapis.com/cos-tools/19506.505.8/lakitu/gpu_driver_versions.textproto) |

### Announcement

This is an [LTS Refresh release.](https://docs.cloud.google.com/container-optimized-os/docs/concepts/versioning#lts_refresh_releases)

### Change

Ensure time sync prior to TLS handshake.

### Fixed

Added support for bare metal TPUs.

### Change



### cos-121-18867-624-2

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.157](https://cos.googlesource.com/third_party/kernel/+/d3eba511730ad022ab42709e5700ada54b787344 ) | v27.5.1 | v2.0.10 | [See List](https://storage.googleapis.com/cos-tools/18867.624.2/lakitu/gpu_driver_versions.textproto) |

### Announcement

This is an [LTS Refresh release.](https://docs.cloud.google.com/container-optimized-os/docs/concepts/versioning#lts_refresh_releases)

### Fixed

Added support for bare metal TPUs.

### Fixed

Upgraded app-arch/bzip2 to v1.0.8-r5.

---
## 2026-09-21

### Change



### cos-125-19216-655-40

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.105](https://cos.googlesource.com/third_party/kernel/+/1133af89a76cd21b91110351a353e7300d39c96b ) | v27.5.1 | v2.2.7 | [See List](https://storage.googleapis.com/cos-tools/19216.655.40/lakitu/gpu_driver_versions.textproto) |

### Feature

Added support for loading the CephFS kernel driver.

### Fixed

Fixed an issue where temporary efivarfs mounts under /tmp could persist after boot.

### Fixed

Upgraded app-arch/bzip2 to v1.0.8-r5.

### Fixed

Upgraded app-shells/dash to v0.5.13.5.

### Security

Fixed CVE-2026-0864 in dev-lang/python.

### Security

Fixed CVE-2026-15308 in dev-lang/python.

### Security

Upgraded net-misc/rsync to version 3.5.0. This fixes CVE-2026-53791, CVE-2026-53784, CVE-2026-53786, CVE-2026-53789, CVE-2026-53795, CVE-2026-53797, CVE-2026-53798, CVE-2026-53799, CVE-2026-53800, CVE-2026-53801, CVE-2026-53802, CVE-2026-53803, CVE-2026-70455, CVE-2026-70457, CVE-2026-70459, CVE-2026-70461, and CVE-2026-70463.

### Change



### cos-129-19506-448-53

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.105](https://cos.googlesource.com/third_party/kernel/+/59eca8c9ae14588103453a37c861e6ab42230de4 ) | v27.5.1 | v2.2.7 | [See List](https://storage.googleapis.com/cos-tools/19506.448.53/lakitu/gpu_driver_versions.textproto) |

### Feature

Added support for loading the CephFS kernel driver.

### Feature

Fixed a performance issue in the GVE driver on multi-NUMA systems.

### Fixed

Fixed an issue where temporary efivarfs mounts under /tmp could persist after boot.

### Security

Fixed CVE-2026-0864 in dev-lang/python.

### Security

Fixed CVE-2026-15308 in dev-lang/python.

### Security

Upgraded net-misc/rsync to version 3.5.0. This fixes CVE-2026-53791, CVE-2026-53784, CVE-2026-53786, CVE-2026-53789, CVE-2026-53795, CVE-2026-53797, CVE-2026-53798, CVE-2026-53799, CVE-2026-53800, CVE-2026-53801, CVE-2026-53802, CVE-2026-53803, CVE-2026-70455, CVE-2026-70457, CVE-2026-70459, CVE-2026-70461, and CVE-2026-70463.

### Change



### cos-121-18867-584-32

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.153](https://cos.googlesource.com/third_party/kernel/+/6e1e80a35e6e73b5aa0e3d6e0c87668f627b06f1 ) | v27.5.1 | v2.0.10 | [See List](https://storage.googleapis.com/cos-tools/18867.584.32/lakitu/gpu_driver_versions.textproto) |

### Fixed

Fixed an issue where temporary efivarfs mounts under /tmp could persist after boot.

### Fixed

Upgraded app-misc/jq to v1.8.2.

### Security

Fixed CVE-2026-0864 in dev-lang/python.

### Security

Fixed CVE-2026-15308 in dev-lang/python.

### Security

Fixed CVE-2026-80916 in the Linux kernel.

### Security

Upgraded net-misc/rsync to version 3.5.0. This fixes CVE-2026-53791, CVE-2026-53784, CVE-2026-53786, CVE-2026-53789, CVE-2026-53795, CVE-2026-53797, CVE-2026-53798, CVE-2026-53799, CVE-2026-53800, CVE-2026-53801, CVE-2026-53802, CVE-2026-53803, CVE-2026-70455, CVE-2026-70457, CVE-2026-70459, CVE-2026-70461, and CVE-2026-70463.

### Change



### cos-117-18613-731-29

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.153](https://cos.googlesource.com/third_party/kernel/+/6ee831c40108c3b447bc8edad4c4ebd45b746574 ) | v24.0.9 | v1.7.34 | [See List](https://storage.googleapis.com/cos-tools/18613.731.29/lakitu/gpu_driver_versions.textproto) |

### Fixed

Fixed an issue where temporary efivarfs mounts under /tmp could persist after boot.

### Fixed

Upgraded dev-libs/expat to v2.8.4.

### Security

Fixed CVE-2026-0864 in dev-lang/python.

### Security

Upgraded net-misc/rsync to version 3.5.0. This fixes CVE-2026-53791, CVE-2026-53784, CVE-2026-53786, CVE-2026-53789, CVE-2026-53795, CVE-2026-53797, CVE-2026-53798, CVE-2026-53799, CVE-2026-53800, CVE-2026-53801, CVE-2026-53802, CVE-2026-53803, CVE-2026-70455, CVE-2026-70457, CVE-2026-70459, CVE-2026-70461, and CVE-2026-70463.

---
## 2026-09-17

### Change



### cos-beta-133-19999-44-44

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.48](https://cos.googlesource.com/third_party/kernel/+/6bfdf4d7391f8e3426a22b132b8661067f86017a ) | v29.4.3 | v2.3.4 | [See List](https://storage.googleapis.com/cos-tools/19999.44.44/lakitu/gpu_driver_versions.textproto) |

### Change



### cos-129-19506-448-36

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.105](https://cos.googlesource.com/third_party/kernel/+/043c0c8ea2535cc8f7eda40e60161f375a3878ad ) | v27.5.1 | v2.2.7 | [See List](https://storage.googleapis.com/cos-tools/19506.448.36/lakitu/gpu_driver_versions.textproto) |

### Change

Fixed CVE-2026-56391 in sys-apps/coreutils.

### Security

Fixed CVE-2026-56391 in sys-apps/coreutils.

### Security

Fixed CVE-2026-58470 in net-misc/wget.

### Security

Fixed CVE-2026-80590 in the Linux kernel.

### Security

Fixed CVE-2026-59890 in dev-python/setuptools.

### Security

Fixed CVE-2026-80737 in the Linux kernel.

### Security

Upgraded net-libs/nghttp2 to 1.69.0 and fixed CVE-2026-58055.

### Security

Fixed CVE-2026-80788 in the Linux kernel.

### Security

Fixed CVE-2026-80789 in the Linux kernel.

### Security

Fixed CVE-2026-80791 in the Linux kernel.

### Security

Fixed CVE-2026-80792 in the Linux kernel.

### Security

Fixed CVE-2026-80793 in the Linux kernel.

### Security

Fixed CVE-2026-80805 in the Linux kernel.

### Security

Fixed CVE-2026-80806 in the Linux kernel.

### Security

Fixed CVE-2026-80808 in the Linux kernel.

### Security

Fixed CVE-2026-80837 in the Linux kernel.

### Security

Fixed CVE-2026-80838 in the Linux kernel.

### Security

Fixed CVE-2026-80839 in the Linux kernel.

### Security

Fixed CVE-2026-80842 in the Linux kernel.

### Security

Fixed CVE-2026-80843 in the Linux kernel.

### Security

Fixed CVE-2026-80845 in the Linux kernel.

### Security

Fixed CVE-2026-80852 in the Linux kernel.

### Security

Fixed CVE-2026-80854 in the Linux kernel.

### Security

Fixed CVE-2026-80855 in the Linux kernel.

### Security

Fixed CVE-2026-80856 in the Linux kernel.

### Security

Fixed CVE-2026-80862 in the Linux kernel.

### Security

Fixed CVE-2026-80916 in the Linux kernel.

### Security

Fixed CVE-2026-80917 in the Linux kernel.

### Change



### cos-125-19216-655-28

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.105](https://cos.googlesource.com/third_party/kernel/+/8b85c09213b2044542f81eae6f4b12adafdf848e ) | v27.5.1 | v2.2.7 | [See List](https://storage.googleapis.com/cos-tools/19216.655.28/lakitu/gpu_driver_versions.textproto) |

### Feature

Fixed a performance issue in the GVE driver on multi-NUMA systems.

### Fixed

Upgraded net-libs/libnftnl to v1.2.9.

### Security

Fixed CVE-2026-80590 in the Linux kernel.

### Security

Fixed CVE-2026-80737 in the Linux kernel.

### Security

Fixed CVE-2026-80788 in the Linux kernel.

### Security

Fixed CVE-2026-80789 in the Linux kernel.

### Security

Fixed CVE-2026-80791 in the Linux kernel.

### Security

Fixed CVE-2026-80792 in the Linux kernel.

### Security

Fixed CVE-2026-80793 in the Linux kernel.

### Security

Fixed CVE-2026-80805 in the Linux kernel.

### Security

Fixed CVE-2026-80806 in the Linux kernel.

### Security

Fixed CVE-2026-80808 in the Linux kernel.

### Security

Fixed CVE-2026-80837 in the Linux kernel.

### Security

Fixed CVE-2026-80838 in the Linux kernel.

### Security

Fixed CVE-2026-80839 in the Linux kernel.

### Security

Fixed CVE-2026-80842 in the Linux kernel.

### Security

Fixed CVE-2026-80843 in the Linux kernel.

### Security

Fixed CVE-2026-80845 in the Linux kernel.

### Security

Fixed CVE-2026-80852 in the Linux kernel.

### Security

Fixed CVE-2026-80854 in the Linux kernel.

### Security

Fixed CVE-2026-80855 in the Linux kernel.

### Security

Fixed CVE-2026-80856 in the Linux kernel.

### Security

Fixed CVE-2026-80862 in the Linux kernel.

### Security

Fixed CVE-2026-80916 in the Linux kernel.

### Security

Fixed CVE-2026-80917 in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250714 376068 -> 188034 250715 376068

### Change



### cos-117-18613-731-21

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.153](https://cos.googlesource.com/third_party/kernel/+/6ee831c40108c3b447bc8edad4c4ebd45b746574 ) | v24.0.9 | v1.7.34 | [See List](https://storage.googleapis.com/cos-tools/18613.731.21/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-80590 in the Linux kernel.

### Security

Fixed CVE-2026-80737 in the Linux kernel.

### Security

Fixed CVE-2026-80788 in the Linux kernel.

### Security

Fixed CVE-2026-80789 in the Linux kernel.

### Security

Fixed CVE-2026-80791 in the Linux kernel.

### Security

Fixed CVE-2026-80792 in the Linux kernel.

### Security

Fixed CVE-2026-80793 in the Linux kernel.

### Security

Fixed CVE-2026-80805 in the Linux kernel.

### Security

Fixed CVE-2026-80806 in the Linux kernel.

### Security

Fixed CVE-2026-80808 in the Linux kernel.

### Security

Fixed CVE-2026-80842 in the Linux kernel.

### Security

Fixed CVE-2026-80843 in the Linux kernel.

### Security

Fixed CVE-2026-80852 in the Linux kernel.

### Security

Fixed CVE-2026-80854 in the Linux kernel.

### Security

Fixed CVE-2026-80855 in the Linux kernel.

### Security

Fixed CVE-2026-80856 in the Linux kernel.

### Security

Fixed CVE-2026-80916 in the Linux kernel.

### Security

Fixed CVE-2026-80917 in the Linux kernel.

### Change



### cos-121-18867-584-23

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.153](https://cos.googlesource.com/third_party/kernel/+/94e66fe5faf0c54135ca57e0fc71495f3727f0e5 ) | v27.5.1 | v2.0.10 | [See List](https://storage.googleapis.com/cos-tools/18867.584.23/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-80590 in the Linux kernel.

### Security

Fixed CVE-2026-80737 in the Linux kernel.

### Security

Fixed CVE-2026-80788 in the Linux kernel.

### Security

Fixed CVE-2026-80789 in the Linux kernel.

### Security

Fixed CVE-2026-80791 in the Linux kernel.

### Security

Fixed CVE-2026-80792 in the Linux kernel.

### Security

Fixed CVE-2026-80793 in the Linux kernel.

### Security

Fixed CVE-2026-80805 in the Linux kernel.

### Security

Fixed CVE-2026-80806 in the Linux kernel.

### Security

Fixed CVE-2026-80808 in the Linux kernel.

### Security

Fixed CVE-2026-80842 in the Linux kernel.

### Security

Fixed CVE-2026-80843 in the Linux kernel.

### Security

Fixed CVE-2026-80852 in the Linux kernel.

### Security

Fixed CVE-2026-80854 in the Linux kernel.

### Security

Fixed CVE-2026-80855 in the Linux kernel.

### Security

Fixed CVE-2026-80856 in the Linux kernel.

### Security

Fixed CVE-2026-80917 in the Linux kernel.

---
## 2026-09-08

### Change



### cos-beta-133-19999-44-28

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.48](https://cos.googlesource.com/third_party/kernel/+/84f978496731ef2e17206873e397a8129c813697 ) | v29.4.3 | v2.3.4 | [See List](https://storage.googleapis.com/cos-tools/19999.44.28/lakitu/gpu_driver_versions.textproto) |

### Change



### cos-129-19506-448-20

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.105](https://cos.googlesource.com/third_party/kernel/+/583df4fb246cc3cdc69bbb933a78ef88032ecfd6 ) | v27.5.1 | v2.2.7 | [See List](https://storage.googleapis.com/cos-tools/19506.448.20/lakitu/gpu_driver_versions.textproto) |

### Change



### cos-dev-138-20098-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.49](https://cos.googlesource.com/third_party/kernel/+/3c4a8bfeaddc3759224158bd0440c337bb253d46 ) | v29.4.3 | v2.3.2 | [See List](https://storage.googleapis.com/cos-tools/20098.0.0/lakitu/gpu_driver_versions.textproto) |

### Change

Updated containerd and containerd-test to v2.3.4.

### Fixed

Updated the Linux kernel to v6.18.48.

### Fixed

Fixed CVE-2026-33186 in app-containers/docker.

### Change

Updated the Linux kernel to v6.18.48.

### Fixed

Fixed docker cp failure when copying to/from containers with symlinked bind mounts.

### Change

Updated the Linux kernel to v6.18.49.

### Fixed

Fixed CVE-2026-33186 in app-admin/extensions-manager.

### Fixed

Updated sys-devel/binutils to v2.40.

### Fixed

Fixed CVE-2026-33186 in app-admin/google-osconfig-agent.

### Security

Update dev-go/net to v0.55.0 to fix CVE-2026-25680.

### Fixed

Fixed CVE-2026-33186 in app-admin/node-problem-detector.

### Fixed

Fixed CVE-2026-33186 in app-containers/containerd.

### Fixed

Fixed CVE-2026-33186 in app-emulation/kubernetes.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.9.

### Fixed

Upgraded dev-db/sqlite to v3.53.4.

### Fixed

Upgraded dev-libs/expat to v2.8.4.

### Fixed

Upgraded dev-libs/xxhash to v0.8.3-r2.

### Fixed

Upgraded net-libs/libnftnl to v1.2.9.

### Fixed

Fixed CVE-2026-6238 in sys-libs/glibc.

### Security

Updated dev-go/net to v0.55.0 to fix CVE-2026-25680.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250714 376068 -> 188034 250715 376068

### Change



### cos-117-18613-731-6

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.153](https://cos.googlesource.com/third_party/kernel/+/3f9d5994b9233645cbedcc27ffb9885482af3d41 ) | v24.0.9 | v1.7.34 | [See List](https://storage.googleapis.com/cos-tools/18613.731.6/lakitu/gpu_driver_versions.textproto) |

### Fixed

Fixed docker cp failure when copying to/from containers with symlinked bind mounts.

### Fixed

Upgraded app-admin/google-guest-configs to v20260819.00.

### Fixed

Upgraded app-arch/zstd to v1.5.7-r1.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.9.

### Fixed

Upgraded app-shells/dash to v0.5.13.5.

### Fixed

Upgraded dev-db/sqlite to v3.53.4.

### Fixed

Upgraded dev-libs/expat to v2.8.3.

### Fixed

Upgraded dev-libs/libverto to v0.3.2-r1.

### Fixed

Upgraded dev-libs/popt to v1.19-r1.

### Fixed

Upgraded dev-libs/xxhash to v0.8.3-r2.

### Fixed

Upgraded net-libs/libnftnl to v1.2.9.

### Fixed

Upgraded sys-apps/acl to v2.4.0-r2.

### Fixed

Upgraded sys-auth/passwdqc to v2.0.3-r1.

### Fixed

Upgraded sys-process/lsof to v4.99.7.

### Security

Fixed CVE-2026-6238 in sys-libs/glibc.

### Security

Updated dev-go/net to v0.55.0 to fix CVE-2026-25680.

### Change



### cos-121-18867-584-7

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.153](https://cos.googlesource.com/third_party/kernel/+/bce7645596996d31068d8b3c7ad0f24fc8848df3 ) | v27.5.1 | v2.0.10 | [See List](https://storage.googleapis.com/cos-tools/18867.584.7/lakitu/gpu_driver_versions.textproto) |

### Fixed

Fixed docker cp failure when copying to/from containers with symlinked bind mounts.

### Fixed

Upgraded app-admin/google-guest-configs to v20260819.00.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.9.

### Fixed

Upgraded dev-db/sqlite to v3.53.4.

### Fixed

Upgraded net-libs/libnftnl to v1.2.9.

### Fixed

Upgraded sys-auth/passwdqc to v2.0.3-r1.

### Security

Fixed CVE-2026-6238 in sys-libs/glibc.

### Security

Updated dev-go/net to v0.55.0 to fix CVE-2026-25680.

### Change



### cos-125-19216-655-12

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.105](https://cos.googlesource.com/third_party/kernel/+/728af8e16745d2a2cef9323806e50619cc900208 ) | v27.5.1 | v2.2.7 | [See List](https://storage.googleapis.com/cos-tools/19216.655.12/lakitu/gpu_driver_versions.textproto) |

### Fixed

Added support for NVIDIA driver v595.91.07.

### Fixed

Fixed docker cp failure when copying to/from containers with symlinked bind mounts.

### Fixed

Upgraded dev-db/sqlite to v3.53.4.

### Security

Fixed CVE-2026-6238 in sys-libs/glibc.

### Security

Updated dev-go/net to v0.55.0 to fix CVE-2026-25680.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250715 376068 -> 188034 250714 376068

---
## 2026-08-31

### Change



### cos-beta-133-19999-44-21

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.46](https://cos.googlesource.com/third_party/kernel/+/8a624874a5e03d8358d92374b02facb4cef881f8 ) | v29.4.3 | v2.3.2 | [See List](https://storage.googleapis.com/cos-tools/19999.44.21/lakitu/gpu_driver_versions.textproto) |

### Change



### cos-129-19506-448-8

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.105](https://cos.googlesource.com/third_party/kernel/+/583df4fb246cc3cdc69bbb933a78ef88032ecfd6 ) | v27.5.1 | v2.2.7 | [See List](https://storage.googleapis.com/cos-tools/19506.448.8/lakitu/gpu_driver_versions.textproto) |

### Change



### cos-dev-138-20085-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.46](https://cos.googlesource.com/third_party/kernel/+/80c4ee1448ac9d5efa455b31d1aaff342fcc1c3d ) | v29.4.3 | v2.3.2 | [See List](https://storage.googleapis.com/cos-tools/20085.0.0/lakitu/gpu_driver_versions.textproto) |

### Change

LTS Refresh from main-R133-cos-6.18 to release-R133-cos-6.18

### Change

Updated containerd and containerd-test to v2.2.7.

### Change

Updated cos-gpu-installer to v2.7.7.

### Change

Updated cos-gpu-installer to v2.7.7.

### Fixed

LTS Refresh from main-R129-cos-6.12 to release-R129-cos-6.12

### Change

Updated the Linux kernel to v6.18.46.

### Change

Updated the Linux kernel to v6.18.45.

### Fixed

Upgraded app-admin/fluent-bit to v4.2.8.

### Fixed

Added support for net-fs/lustre-client-drivers v2.14.0\_p259.

### Change

Updated the Linux kernel to v6.18.46.

### Fixed

Upgraded app-arch/unzip to v6.0\_p31.

### Fixed

Updated cos-gpu-installer to v2.7.6.

### Fixed

Added support for net-fs/lustre-client-drivers v2.14.0\_p259.

### Fixed

Upgraded app-shells/dash to v0.5.13.5.

### Fixed

Updated net-misc/openssh to version 10.4\_p1.

### Fixed

Updated cos-gpu-installer to v2.7.6.

### Fixed

Upgraded dev-libs/libverto to v0.3.2-r1.

### Fixed

Upgraded app-admin/google-guest-configs to v20260819.00.

### Fixed

Updated net-misc/openssh to version 10.4\_p1.

### Fixed

Upgraded dev-libs/popt to v1.19-r1.

### Fixed

Upgraded app-admin/oslogin to v20260814.00.

### Fixed

Upgraded app-admin/fluent-bit to v4.2.8.

### Fixed

Upgraded sys-apps/acl to v2.4.0-r2.

### Fixed

Upgraded app-arch/zstd to v1.5.7-r1.

### Fixed

Upgraded app-admin/google-guest-configs to v20260819.00.

### Fixed

Upgraded sys-auth/passwdqc to v2.0.3-r1.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.9.

### Fixed

Upgraded app-admin/node-problem-detector to v0.8.25.

### Security

Fixed CVE-2026-68293 in the Linux kernel.

### Fixed

Upgraded app-shells/dash to v0.5.13.5.

### Fixed

Upgraded app-admin/oslogin to v20260814.00.

### Security

Upgraded dev-libs/libxml2 to v2.15.3. This fixes CVE-2026-0989, CVE-2026-0990, and CVE-2026-0992.

### Fixed

Upgraded chromeos-base/chromeos-dbus-bindings to v0.0.1-r2802.

### Fixed

Upgraded app-admin/sosreport to v4.12.0.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250715 376068 -> 188034 250714 376068

### Fixed

Upgraded chromeos-base/power\_manager-client to v0.0.1-r2975.

### Fixed

Upgraded app-arch/unzip to v6.0\_p31.

### Fixed

Upgraded chromeos-base/session\_manager-client to v0.0.1-r2837.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.9.

### Fixed

Upgraded dev-db/sqlite to v3.53.4.

### Fixed

Upgraded app-containers/docker-registry-test to v2.8.3.

### Fixed

Upgraded dev-lang/luajit to v2.1.1780076327.

### Fixed

Upgraded app-shells/dash to v0.5.13.5.

### Fixed

Upgraded dev-libs/expat to v2.8.3.

### Fixed

Upgraded dev-db/sqlite to v3.53.4.

### Fixed

Upgraded dev-libs/gmp to v6.3.0-r2.

### Fixed

Upgraded sys-apps/acl to v2.4.0-r2.

### Fixed

Upgraded dev-libs/inih to v62.

### Fixed

Upgraded sys-apps/xemu to v0.0.10.

### Fixed

Upgraded dev-libs/libaio to v0.3.113\_p8.

### Fixed

Upgraded sys-auth/passwdqc to v2.0.3-r1.

### Fixed

Upgraded dev-libs/libgpg-error to v1.61.

### Fixed

Upgraded sys-fs/e2fsprogs to v1.47.4.

### Fixed

Upgraded dev-libs/libltdl to v2.5.4.

### Fixed

Upgraded sys-libs/libcap-ng to v0.9.5-r1.

### Fixed

Upgraded dev-libs/libpcre2 to v10.47.

### Fixed

Upgraded sys-process/lsof to v4.99.7.

### Fixed

Upgraded dev-libs/libverto to v0.3.2-r1.

### Security

Fixed CVE-2026-39827, CVE-2026-39828, CVE-2026-39829, CVE-2026-39830, CVE-2026-39831, CVE-2026-39832, CVE-2026-39833, CVE-2026-39834, CVE-2026-39835, CVE-2026-42508, CVE-2026-46595, CVE-2026-46597, and CVE-2026-46598 in dev-go/crypto.

### Fixed

Upgraded dev-libs/popt to v1.19-r1.

### Security

Upgraded dev-libs/libxml2 to v2.15.3. This fixes CVE-2026-0989, CVE-2026-0990, and CVE-2026-0992.

### Fixed

Upgraded dev-libs/userspace-rcu to v0.15.6.

### Fixed

Upgraded dev-python/oauthlib to v3.3.1.

### Fixed

Upgraded net-dns/c-ares to v1.34.8.

### Fixed

Upgraded net-libs/nghttp2 to v1.70.0.

### Fixed

Upgraded sys-apps/acl to v2.4.0-r2.

### Fixed

Upgraded sys-apps/ethtool to v7.0.

### Fixed

Upgraded sys-apps/pciutils to v3.15.0.

### Fixed

Upgraded sys-apps/xemu to v0.0.10.

### Fixed

Upgraded sys-auth/passwdqc to v2.1.0-r1.

### Fixed

Upgraded sys-libs/libcap-ng to v0.9.5-r1.

### Fixed

Upgraded sys-process/lsof to v4.99.7.

### Security

Upgraded dev-libs/libxml2 to v2.15.3. This fixes CVE-2026-0989, CVE-2026-0990, and CVE-2026-0992.

### Security

Upgraded vim & vim-core to version 9.2.0280. This fixes CVE-2026-35177.

### Change



### cos-125-19216-655-6

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.105](https://cos.googlesource.com/third_party/kernel/+/728af8e16745d2a2cef9323806e50619cc900208 ) | v27.5.1 | v2.2.7 | [See List](https://storage.googleapis.com/cos-tools/19216.655.6/lakitu/gpu_driver_versions.textproto) |

### Fixed

LTS Refresh from main-R125-cos-6.12 to release-R125-cos-6.12

### Fixed

Upgraded app-arch/zstd to v1.5.7-r1.

### Fixed

Upgraded app-containers/cni-plugins to v1.9.1.

### Fixed

Upgraded dev-libs/libverto to v0.3.2-r1.

### Fixed

Upgraded dev-libs/popt to v1.19-r1.

### Fixed

Upgraded dev-libs/xxhash to v0.8.3-r2.

### Fixed

Upgraded sys-auth/passwdqc to v2.0.3-r1.

### Security

Fixed CVE-2026-68293 in the Linux kernel.

### Security

Upgraded dev-libs/libxml2 to v2.15.3. This fixes CVE-2026-0989, CVE-2026-0990, and CVE-2026-0992.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250714 376068 -> 188034 250715 376068

### Change



### cos-121-18867-584-3

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.153](https://cos.googlesource.com/third_party/kernel/+/bce7645596996d31068d8b3c7ad0f24fc8848df3 ) | v27.5.1 | v2.0.10 | [See List](https://storage.googleapis.com/cos-tools/18867.584.3/lakitu/gpu_driver_versions.textproto) |

### Change

Updated cos-gpu-installer to v2.7.7.

### Fixed

LTS Refresh from main-R121-cos-6.6 to release-R121-cos-6.6

### Security

Fixed CVE-2026-64371 in the Linux kernel.

### Security

Fixed CVE-2026-68142 in the Linux kernel.

### Security

Fixed CVE-2026-68142 in the Linux kernel.

### Security

Fixed CVE-2026-68432 in the Linux kernel.

### Security

Upgraded dev-libs/libxml2 to v2.15.3. This fixes CVE-2026-0989, CVE-2026-0990, and CVE-2026-0992.

### Change



### cos-117-18613-731-2

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.153](https://cos.googlesource.com/third_party/kernel/+/3f9d5994b9233645cbedcc27ffb9885482af3d41 ) | v24.0.9 | v1.7.34 | [See List](https://storage.googleapis.com/cos-tools/18613.731.2/lakitu/gpu_driver_versions.textproto) |

### Fixed

LTS Refresh from main-R117-cos-6.6 to release-R117-cos-6.6

### Security

Fixed CVE-2026-59995, CVE-2026-59996, CVE-2026-59997, CVE-2026-59999, CVE-2026-60000, CVE-2026-60001, and
CVE-2026-60002 in openssh.

### Security

Fixed CVE-2026-68142 in the Linux kernel.

### Security

Fixed CVE-2026-68142 in the Linux kernel.

### Security

Fixed CVE-2026-68432 in the Linux kernel.

### Security

Upgraded dev-libs/libxml2 to v2.15.3. This fixes CVE-2026-0989, CVE-2026-0990, and CVE-2026-0992.

---
## 2026-08-24

### Change



### cos-121-18867-528-78

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.143](https://cos.googlesource.com/third_party/kernel/+/4cc0f9832ba76d734091636ce815239edde4911b ) | v27.5.1 | v2.0.10 | [See List](https://storage.googleapis.com/cos-tools/18867.528.78/lakitu/gpu_driver_versions.textproto) |

### Fixed

Added support for net-fs/lustre-client-drivers v2.14.0\_p259.

### Fixed

Upgraded app-admin/google-guest-configs to v20260804.00.

### Fixed

Upgraded app-arch/zstd to v1.5.7-r1.

### Fixed

Upgraded app-shells/dash to v0.5.13.5.

### Fixed

Upgraded dev-libs/expat to v2.8.3.

### Fixed

Upgraded dev-libs/libverto to v0.3.2-r1.

### Fixed

Upgraded dev-libs/popt to v1.19-r1.

### Fixed

Upgraded dev-libs/xxhash to v0.8.3-r2.

### Fixed

Upgraded sys-apps/acl to v2.4.0-r2.

### Fixed

Upgraded sys-apps/xemu to v0.0.10.

### Fixed

Upgraded sys-process/lsof to v4.99.7.

### Security

Fixed CVE-2026-68096 in the Linux kernel.

### Security

Fixed CVE-2026-68096 in the Linux kernel.

### Security

Fixed CVE-2026-68096 in the Linux kernel.

### Security

Fixed CVE-2026-68129 in the linux kernel

### Security

Fixed CVE-2026-68146 in the Linux kernel.

### Security

Fixed CVE-2026-68149 in the Linux kernel.

### Security

Fixed CVE-2026-68171 in the Linux kernel.

### Security

Fixed CVE-2026-68299 in the Linux kernel.

### Security

Fixed CVE-2026-68329 in the Linux kernel.

### Security

Fixed KCTF-0650f1c in the Linux Kernel.

### Change



### cos-117-18613-675-64

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.143](https://cos.googlesource.com/third_party/kernel/+/2c8ba6aac7a4075ebfccf6c1fdb39ab4dc46d806 ) | v24.0.9 | v1.7.34 | [See List](https://storage.googleapis.com/cos-tools/18613.675.64/lakitu/gpu_driver_versions.textproto) |

### Fixed

Added support for net-fs/lustre-client-drivers v2.14.0\_p259.

### Fixed

Upgraded sys-apps/xemu to v0.0.10.

### Security

Fixed CVE-2026-68096 in the Linux kernel.

### Security

Fixed CVE-2026-68096 in the Linux kernel.

### Security

Fixed CVE-2026-68096 in the Linux kernel.

### Security

Fixed CVE-2026-68116 in the Linux kernel.

### Security

Fixed CVE-2026-68129 in the linux kernel

### Security

Fixed CVE-2026-68146 in the Linux kernel.

### Security

Fixed CVE-2026-68147 in the Linux kernel.

### Security

Fixed CVE-2026-68149 in the Linux kernel.

### Security

Fixed CVE-2026-68171 in the Linux kernel.

### Security

Fixed CVE-2026-68325 in the Linux kernel.

### Security

Fixed CVE-2026-68386 in the Linux kernel.

### Security

Fixed CVE-2026-68428 in the Linux kernel.

### Security

Fixed KCTF-0650f1c in the Linux Kernel.

### Change



### cos-129-19506-299-161

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.94](https://cos.googlesource.com/third_party/kernel/+/b6c0270f579107bbe932382609e40146cb7e8ea6 ) | v27.5.1 | v2.2.6 | [See List](https://storage.googleapis.com/cos-tools/19506.299.161/lakitu/gpu_driver_versions.textproto) |

### Change

Updated cos-gpu-installer to v2.7.7.

### Fixed

Added support for net-fs/lustre-client-drivers v2.14.0\_p259.

### Fixed

Upgraded sys-apps/xemu to v0.0.10.

### Security

Fixed CVE-2026-68096 in the Linux kernel.

### Security

Fixed CVE-2026-68096 in the Linux kernel.

### Security

Fixed CVE-2026-68096 in the Linux kernel.

### Security

Fixed CVE-2026-68129 in the linux kernel

### Security

Fixed CVE-2026-68146 in the Linux kernel.

### Security

Fixed CVE-2026-68325 in the Linux kernel.

### Security

Fixed CVE-2026-68338 in the Linux kernel.

### Security

Fixed CVE-2026-68422 in the Linux kernel.

### Security

Fixed KCTF-0650f1c in the Linux Kernel.

### Change



### cos-125-19216-532-135

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.94](https://cos.googlesource.com/third_party/kernel/+/ee59a4a73fdc4a0b29499e5a8625446f6c566f1e ) | v27.5.1 | v2.2.7 | [See List](https://storage.googleapis.com/cos-tools/19216.532.135/lakitu/gpu_driver_versions.textproto) |

### Change

Updated cos-gpu-installer to v2.7.7.

### Fixed

Added support for net-fs/lustre-client-drivers v2.14.0\_p259.

### Fixed

Upgraded sys-apps/xemu to v0.0.10.

### Security

Fixed CVE-2026-68093 in the Linux kernel.

### Security

Fixed CVE-2026-68096 in the Linux kernel.

### Security

Fixed CVE-2026-68096 in the Linux kernel.

### Security

Fixed CVE-2026-68096 in the Linux kernel.

### Security

Fixed CVE-2026-68129 in the linux kernel

### Security

Fixed CVE-2026-68296 in the Linux kernel.

### Security

Fixed CVE-2026-68386 in the Linux kernel.

### Security

Fixed KCTF-0650f1c in the Linux Kernel.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250715 376068 -> 188034 250714 376068

---
## 2026-08-20

### Change



### cos-125-19216-532-123

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.94](https://cos.googlesource.com/third_party/kernel/+/1a752fac9475f0905bc7fd710d7f3d21e08f67ff ) | v27.5.1 | v2.2.7 | [See List](https://storage.googleapis.com/cos-tools/19216.532.123/lakitu/gpu_driver_versions.textproto) |

### Change

Updated containerd to v2.2.7.

### Security

Fixed CVE-2026-68329 in the Linux kernel.

---
## 2026-08-19

### Change



### cos-125-19216-532-121

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.94](https://cos.googlesource.com/third_party/kernel/+/641f6bd58e060e095b56c0307945430ee63ca12c ) | v27.5.1 | v2.1.9 | [See List](https://storage.googleapis.com/cos-tools/19216.532.121/lakitu/gpu_driver_versions.textproto) |

### Fixed

Updated cos-gpu-installer to v2.7.6.

### Security

Fixed CVE-2026-68116 in the Linux kernel.

### Security

Fixed CVE-2026-68139 in the Linux kernel.

### Security

Fixed CVE-2026-68171 in the Linux kernel.

### Security

Fixed CVE-2026-68325 in the Linux kernel.

### Security

Fixed CVE-2026-68336 in the Linux kernel.

### Security

Fixed CVE-2026-68343 in the Linux kernel.

### Change



### cos-129-19506-299-148

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.94](https://cos.googlesource.com/third_party/kernel/+/aff334becfdb3e9c96a3fe8628c553b0934b5b08 ) | v27.5.1 | v2.2.6 | [See List](https://storage.googleapis.com/cos-tools/19506.299.148/lakitu/gpu_driver_versions.textproto) |

### Fixed

Updated cos-gpu-installer to v2.7.6.

### Security

Fixed CVE-2026-68284 in the Linux kernel.

### Security

Fixed CVE-2026-68398 in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250714 376068 -> 188034 250715 376068

---
## 2026-08-17

### Change



### cos-beta-133-19999-0-46

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.39](https://cos.googlesource.com/third_party/kernel/+/597640a484f462d27f6bc35d247e63f0009a2fc0 ) | v29.4.3 | v2.3.2 | [See List](https://storage.googleapis.com/cos-tools/19999.0.46/lakitu/gpu_driver_versions.textproto) |

### Change



### cos-129-19506-299-137

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.94](https://cos.googlesource.com/third_party/kernel/+/f8942cf365df41f4179e94e9c9af498b8509984f ) | v27.5.1 | v2.2.6 | [See List](https://storage.googleapis.com/cos-tools/19506.299.137/lakitu/gpu_driver_versions.textproto) |

### Feature

Enabled CONFIG\_UDMABUF on x86\_64.

### Feature

Enabled CONFIG\_UDMABUF on x86\_64.

### Security

Fixed CVE-2026-68081 in the Linux kernel.

### Security

Fixed CVE-2026-64561 in the Linux kernel.

### Security

Fixed CVE-2026-64562 in the Linux kernel.

### Security

Fixed CVE-2026-64567 in the Linux kernel.

### Security

Fixed CVE-2026-64572 in the Linux kernel.

### Security

Fixed CVE-2026-64576 in the Linux kernel.

### Security

Fixed CVE-2026-64579 in the Linux kernel.

### Security

Fixed CVE-2026-64590 in the Linux kernel.

### Security

Fixed CVE-2026-64593 in the Linux kernel.

### Security

Fixed CVE-2026-64597 in the Linux kernel.

### Security

Fixed CVE-2026-64598 in the Linux kernel.

### Security

Fixed CVE-2026-64604 in the Linux kernel.

### Security

Fixed CVE-2026-68092 in the Linux kernel.

### Security

Fixed CVE-2026-68093 in the Linux kernel.

### Security

Fixed CVE-2026-68116 in the Linux kernel.

### Security

Fixed CVE-2026-68119 in the Linux kernel.

### Security

Fixed CVE-2026-68136 in the Linux kernel.

### Security

Fixed CVE-2026-68139 in the Linux kernel.

### Security

Fixed CVE-2026-68142 in the Linux kernel.

### Security

Fixed CVE-2026-68145 in the Linux kernel.

### Security

Fixed CVE-2026-68147 in the Linux kernel.

### Security

Fixed CVE-2026-68149 in the Linux kernel.

### Security

Fixed CVE-2026-68171 in the Linux kernel.

### Security

Fixed CVE-2026-68184 in the Linux kernel.

### Security

Fixed CVE-2026-68186 in the Linux kernel.

### Security

Fixed CVE-2026-68187 in the Linux kernel.

### Security

Fixed CVE-2026-68296 in the Linux kernel.

### Security

Fixed CVE-2026-68299 in the Linux kernel.

### Security

Fixed CVE-2026-68329 in the Linux kernel.

### Security

Fixed CVE-2026-68336 in the Linux kernel.

### Security

Fixed CVE-2026-68343 in the Linux kernel.

### Security

Fixed CVE-2026-68386 in the Linux kernel.

### Security

Fixed CVE-2026-68388 in the Linux kernel.

### Security

Fixed CVE-2026-68396 in the Linux kernel.

### Security

Fixed CVE-2026-68425 in the Linux kernel.

### Security

Fixed CVE-2026-68428 in the Linux kernel.

### Security

Fixed CVE-2026-68432 in the Linux kernel.

### Security

Fixed CVE-2026-68442 in the Linux kernel.

### Security

Fixed CVE-2026-68450 in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250715 376068 -> 188034 250714 376068

### Change



### cos-125-19216-532-108

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.94](https://cos.googlesource.com/third_party/kernel/+/0be1f7be3821f7cb9ad728d32f04610a53b8a3d6 ) | v27.5.1 | v2.1.9 | [See List](https://storage.googleapis.com/cos-tools/19216.532.108/lakitu/gpu_driver_versions.textproto) |

### Feature

Enabled CONFIG\_UDMABUF on x86\_64.

### Security

Fixed CVE-2026-64380 in the Linux kernel.

### Security

Fixed CVE-2026-64561 in the Linux kernel.

### Security

Fixed CVE-2026-64562 in the Linux kernel.

### Security

Fixed CVE-2026-64567 in the Linux kernel.

### Security

Fixed CVE-2026-64572 in the Linux kernel.

### Security

Fixed CVE-2026-64576 in the Linux kernel.

### Security

Fixed CVE-2026-64579 in the Linux kernel.

### Security

Fixed CVE-2026-64580 in the Linux kernel.

### Security

Fixed CVE-2026-64590 in the Linux kernel.

### Security

Fixed CVE-2026-64593 in the Linux kernel.

### Security

Fixed CVE-2026-64597 in the Linux kernel.

### Security

Fixed CVE-2026-64598 in the Linux kernel.

### Security

Fixed CVE-2026-64604 in the Linux kernel.

### Security

Fixed CVE-2026-68092 in the Linux kernel.

### Security

Fixed CVE-2026-68119 in the Linux kernel.

### Security

Fixed CVE-2026-68136 in the Linux kernel.

### Security

Fixed CVE-2026-68142 in the Linux kernel.

### Security

Fixed CVE-2026-68145 in the Linux kernel.

### Security

Fixed CVE-2026-68146 in the Linux kernel.

### Security

Fixed CVE-2026-68147 in the Linux kernel.

### Security

Fixed CVE-2026-68149 in the Linux kernel.

### Security

Fixed CVE-2026-68184 in the Linux kernel.

### Security

Fixed CVE-2026-68186 in the Linux kernel.

### Security

Fixed CVE-2026-68187 in the Linux kernel.

### Security

Fixed CVE-2026-68284 in the Linux kernel.

### Security

Fixed CVE-2026-68338 in the Linux kernel.

### Security

Fixed CVE-2026-68388 in the Linux kernel.

### Security

Fixed CVE-2026-68396 in the Linux kernel.

### Security

Fixed CVE-2026-68398 in the Linux kernel.

### Security

Fixed CVE-2026-68422 in the Linux kernel.

### Security

Fixed CVE-2026-68425 in the Linux kernel.

### Security

Fixed CVE-2026-68428 in the Linux kernel.

### Security

Fixed CVE-2026-68432 in the Linux kernel.

### Security

Fixed CVE-2026-68442 in the Linux kernel.

### Security

Fixed CVE-2026-68450 in the Linux kernel.

### Change



### cos-121-18867-528-65

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.143](https://cos.googlesource.com/third_party/kernel/+/fdc1aebadcf910bcaa07dbc287989e5b3ed46781 ) | v27.5.1 | v2.0.10 | [See List](https://storage.googleapis.com/cos-tools/18867.528.65/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-64561 in the Linux kernel.

### Security

Fixed CVE-2026-64562 in the Linux kernel.

### Security

Fixed CVE-2026-64572 in the Linux kernel.

### Security

Fixed CVE-2026-64576 in the Linux kernel.

### Security

Fixed CVE-2026-64579 in the Linux kernel.

### Security

Fixed CVE-2026-64580 in the Linux kernel.

### Security

Fixed CVE-2026-64597 in the Linux kernel.

### Security

Fixed CVE-2026-64598 in the Linux kernel.

### Security

Fixed CVE-2026-64604 in the Linux kernel.

### Security

Fixed CVE-2026-68093 in the Linux kernel.

### Security

Fixed CVE-2026-68116 in the Linux kernel.

### Security

Fixed CVE-2026-68147 in the Linux kernel.

### Security

Fixed CVE-2026-68184 in the Linux kernel.

### Security

Fixed CVE-2026-68186 in the Linux kernel.

### Security

Fixed CVE-2026-68187 in the Linux kernel.

### Security

Fixed CVE-2026-68284 in the Linux kernel.

### Security

Fixed CVE-2026-68325 in the Linux kernel.

### Security

Fixed CVE-2026-68336 in the Linux kernel.

### Security

Fixed CVE-2026-68338 in the Linux kernel.

### Security

Fixed CVE-2026-68343 in the Linux kernel.

### Security

Fixed CVE-2026-68386 in the Linux kernel.

### Security

Fixed CVE-2026-68398 in the Linux kernel.

### Security

Fixed CVE-2026-68425 in the Linux kernel.

### Security

Fixed CVE-2026-68428 in the Linux kernel.

### Change



### cos-117-18613-675-56

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.143](https://cos.googlesource.com/third_party/kernel/+/6c0a16f645a1b04d40574d8aa7fdd8710cf91309 ) | v24.0.9 | v1.7.34 | [See List](https://storage.googleapis.com/cos-tools/18613.675.56/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-64227 in the Linux kernel.

### Security

Fixed CVE-2026-64476 in the Linux kernel.

### Security

Fixed CVE-2026-64561 in the Linux kernel.

### Security

Fixed CVE-2026-64562 in the Linux kernel.

### Security

Fixed CVE-2026-64572 in the Linux kernel.

### Security

Fixed CVE-2026-64576 in the Linux kernel.

### Security

Fixed CVE-2026-64579 in the Linux kernel.

### Security

Fixed CVE-2026-64580 in the Linux kernel.

### Security

Fixed CVE-2026-64597 in the Linux kernel.

### Security

Fixed CVE-2026-64598 in the Linux kernel.

### Security

Fixed CVE-2026-64604 in the Linux kernel.

### Security

Fixed CVE-2026-68093 in the Linux kernel.

### Security

Fixed CVE-2026-68184 in the Linux kernel.

### Security

Fixed CVE-2026-68186 in the Linux kernel.

### Security

Fixed CVE-2026-68187 in the Linux kernel.

### Security

Fixed CVE-2026-68284 in the Linux kernel.

### Security

Fixed CVE-2026-68299 in the Linux kernel.

### Security

Fixed CVE-2026-68329 in the Linux kernel.

### Security

Fixed CVE-2026-68336 in the Linux kernel.

### Security

Fixed CVE-2026-68338 in the Linux kernel.

### Security

Fixed CVE-2026-68343 in the Linux kernel.

### Security

Fixed CVE-2026-68388 in the Linux kernel.

### Security

Fixed CVE-2026-68398 in the Linux kernel.

### Security

Fixed CVE-2026-68425 in the Linux kernel.

---
## 2026-08-11

### Change



### cos-beta-133-19999-0-28

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.39](https://cos.googlesource.com/third_party/kernel/+/a70f21557a81969b982fcfa58dc76478e5dd4cae ) | v29.4.3 | v2.3.2 | [See List](https://storage.googleapis.com/cos-tools/19999.0.28/lakitu/gpu_driver_versions.textproto) |

### Change



### cos-129-19506-299-116

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.94](https://cos.googlesource.com/third_party/kernel/+/e55e3beb430afda0e871fbacbc825fd78ca377e6 ) | v27.5.1 | v2.2.6 | [See List](https://storage.googleapis.com/cos-tools/19506.299.116/lakitu/gpu_driver_versions.textproto) |

### Change



### cos-dev-138-20035-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.41](https://cos.googlesource.com/third_party/kernel/+/292c022b57a02a84aa84cb97e809da06a7bbd8ac ) | v29.4.3 | v2.3.2 | [See List](https://storage.googleapis.com/cos-tools/20035.0.0/lakitu/gpu_driver_versions.textproto) |

### Feature

Added support for installing the Vast 4.5.8 NFS client drivers with cos-dkms.

### Fixed

Added kernel patch to reduce bcache garbage collection sleep
interval to prevent I/O stalls.

### Feature

Added support for installing the Vast 4.5.8 NFS client drivers with cos-dkms.

### Fixed

Added kernel patch to reduce bcache garbage collection sleep
interval to prevent I/O stalls.

### Fixed

Fixed CVE-2026-33186 in google-guest-agent.

### Fixed

Added kernel patch to reduce bcache garbage collection sleep
interval to prevent I/O stalls.

### Fixed

Mask nfttables-restore.service to address time to ssh regression.

### Security

Fixed CVE-2026-64227 in the Linux kernel.

### Fixed

Mask nfttables-restore.service to address time to ssh regression.

### Security

Fixed KCTF-8173f7e in the Linux Kernel.

### Security

Fixed CVE-2026-64279 in the Linux kernel.

### Fixed

Updated app-admin/node-problem-detector to v0.8.25.

### Security

Fixed CVE-2026-64286 in the Linux kernel.

### Security

Fixed KCTF-8173f7e in the Linux Kernel.

### Security

Fixed CVE-2026-64287 in the Linux kernel.

### Security

Upgraded net-libs/nghttp2 to 1.69.0 and fixed CVE-2026-58055.

### Security

Fixed CVE-2026-64352 in the Linux kernel.

### Security

Fixed CVE-2026-64375 in the Linux kernel.

### Security

Fixed CVE-2026-64401 in the Linux kernel.

### Security

Fixed CVE-2026-64413 in the Linux kernel.

### Security

Fixed CVE-2026-64416 in the Linux kernel.

### Security

Fixed CVE-2026-64476 in the Linux kernel.

### Security

Fixed CVE-2026-64508 in the Linux kernel.

### Security

Fixed CVE-2026-64530 in the Linux kernel.

### Security

Fixed CVE-2026-64532 in the Linux kernel.

### Security

Fixed CVE-2026-64533 in the Linux kernel.

### Security

Fixed CVE-2026-64534 in the Linux kernel.

### Security

Fixed CVE-2026-64535 in the Linux kernel.

### Security

Fixed CVE-2026-64538 in the Linux kernel.

### Security

Fixed CVE-2026-64542 in the Linux kernel.

### Security

Fixed CVE-2026-64545 in the Linux kernel.

### Security

Fixed CVE-2026-64546 in the Linux kernel.

### Security

Fixed CVE-2026-64548 in the Linux kernel.

### Security

Fixed CVE-2026-64552 in the Linux kernel.

### Security

Fixed CVE-2026-64554 in the Linux kernel.

### Security

Fixed CVE-2026-64555 in the Linux kernel.

### Security

Fixed KCTF-8173f7e in the Linux Kernel.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250714 376068 -> 188034 250715 376068

### Change



### cos-121-18867-528-58

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.143](https://cos.googlesource.com/third_party/kernel/+/39754e5eb6a303ec0db05e7cefac442983d8b50d ) | v27.5.1 | v2.0.10 | [See List](https://storage.googleapis.com/cos-tools/18867.528.58/lakitu/gpu_driver_versions.textproto) |

### Fixed

Update dev-lang/go to 1.25.12.

### Security

Fixed CVE-2026-64279 in the Linux kernel.

### Security

Fixed CVE-2026-64319 in the Linux kernel.

### Security

Fixed CVE-2026-64352 in the Linux kernel.

### Security

Fixed CVE-2026-64375 in the Linux kernel.

### Security

Fixed CVE-2026-64401 in the Linux kernel.

### Security

Fixed CVE-2026-64413 in the Linux kernel.

### Security

Fixed CVE-2026-64474 in the Linux kernel.

### Security

Fixed CVE-2026-64476 in the Linux kernel.

### Security

Fixed CVE-2026-64535 in the Linux kernel.

### Security

Fixed KCTF-8173f7e in the Linux Kernel.

### Change



### cos-117-18613-675-48

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.143](https://cos.googlesource.com/third_party/kernel/+/8e2178b6ff2c1c86c3ea021ca7b3a8427b8384bf ) | v24.0.9 | v1.7.34 | [See List](https://storage.googleapis.com/cos-tools/18613.675.48/lakitu/gpu_driver_versions.textproto) |

### Fixed

Update dev-lang/go to 1.25.12.

### Security

Fixed CVE-2026-64279 in the Linux kernel.

### Security

Fixed CVE-2026-64319 in the Linux kernel.

### Security

Fixed CVE-2026-64352 in the Linux kernel.

### Security

Fixed CVE-2026-64375 in the Linux kernel.

### Security

Fixed CVE-2026-64401 in the Linux kernel.

### Security

Fixed CVE-2026-64413 in the Linux kernel.

### Security

Fixed CVE-2026-64535 in the Linux kernel.

### Security

Fixed CVE-2026-64548 in the Linux kernel.

### Security

Fixed CVE-2026-64556 in the Linux kernel.

### Security

Fixed KCTF-8173f7e in the Linux Kernel.

---
## 2026-08-04

### Change



### cos-beta-133-19999-0-7

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.39](https://cos.googlesource.com/third_party/kernel/+/55c4e0cbe04e12976e7f6b62068b5f1da6b3014a ) | v29.4.3 | v2.3.2 | [See List](https://storage.googleapis.com/cos-tools/19999.0.7/lakitu/gpu_driver_versions.textproto) |

### Change



### cos-129-19506-299-82

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.94](https://cos.googlesource.com/third_party/kernel/+/2e631b5a74208db4d7798eed9351c3ca07662e37 ) | v27.5.1 | v2.2.6 | [See List](https://storage.googleapis.com/cos-tools/19506.299.82/lakitu/gpu_driver_versions.textproto) |

### Change



### cos-dev-138-20012-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.41](https://cos.googlesource.com/third_party/kernel/+/dc109a28deac5c57e1cbbd842102228283ea7cd0 ) | v29.4.3 | v2.3.2 | [See List](https://storage.googleapis.com/cos-tools/20012.0.0/lakitu/gpu_driver_versions.textproto) |

### Breaking

`/dev/hugepages` is now mounted with the `noexec` option.

### Change

Updated containerd to v2.2.6.

### Change

Added a splash screen which is displayed at login.

### Change

Added a splash screen which is displayed at login.

### Change

cchost: Add bpf-lsm-policy for VM restrictions.

### Change

Added support for net-fs/lustre-client-drivers v2.14.0\_p256.

### Change

Added support for net-fs/lustre-client-drivers v2.14.0\_p256.

### Security

Fixed CVE-2026-39827, CVE-2026-39828, CVE-2026-39829, CVE-2026-39830, CVE-2026-39831, CVE-2026-39832, CVE-2026-39833, CVE-2026-39834, CVE-2026-39835, CVE-2026-42508, CVE-2026-46595, CVE-2026-46597, and CVE-2026-46598 in dev-go/crypto.

### Change

Added support for the `swiotlb=any` kernel command line parameter.

### Change

Added support for the Lustre 2.14.0\_p246 drivers.

### Security

Fixed CVE-2026-58470 in net-misc/wget.

### Change

Updated google-guest-configs to v20260121.00.

### Change

Added support for the Lustre 2.14.0\_p249 drivers.

### Security

Fixed CVE-2026-59890 in dev-python/setuptools.

### Change

Added support for the R595 Nvidia driver production branch.

### Security

Fixed CVE-2026-64244 in the Linux kernel.

### Change

Updated the Linux kernel to v6.18.41.

### Change

Added support for the `swiotlb=any` kernel command line parameter.

### Security

Fixed CVE-2026-64247 in the Linux kernel.

### Change

cchost: Add bpf-lsm-policy for VM restrictions.

### Change

Allow overriding IMA policy from oem partition.

### Security

Fixed CVE-2026-64253 in the Linux kernel.

### Change

cchost: Increased the size of the kernel partitions from 16 MiB to 32 MiB.

### Change

Apply hardening sysctls on cchost boards.

### Security

Fixed CVE-2026-64265 in the Linux kernel.

### Change

Dropped support for the NVIDIA 535 drivers.

### Security

Fixed CVE-2026-64266 in the Linux kernel.

### Feature

Added TPUDirect support.

### Change

Enabled mm hardening kernel cmdlines on cchost.

### Security

Fixed CVE-2026-64284 in the Linux kernel.

### Feature

Added support for zswap in the Linux kernel.

### Change

Fixed the "CrackArmor" vulnerability in the Linux kernel.

### Security

Fixed CVE-2026-64289 in the Linux kernel.

### Feature

Enabled CONFIG\_MEMORY\_FAILURE in the Linux kernel for ARM64. This should improve memory errors handling when running CUDA workloads.

### Change

Fixes a kernel panic in virtio\_pci teardown when virtually queues are conditionally skipped.

### Security

Fixed CVE-2026-64294 in the Linux kernel.

### Fixed

Added support for NVIDIA GRID driver version 580.159.03.

### Change

Increased the size of the EFI partition from 32 MiB to 64 MiB and increased the sizes of both kernel partitions from 16 MiB to 32 MiB on x86.

### Security

Fixed CVE-2026-64298 in the Linux kernel.

### Fixed

Changed google-guest-agent's plugin installation path to /var/lib/google/guest-agent.

### Change

Made it so that /etc/machine-id is mounted with noexec, nosuid, and nodev.

### Security

Fixed CVE-2026-64299 in the Linux kernel.

### Fixed

Update udev rule for protected\_stateful\_partition

### Change

Made it so that /run is mounted as noexec.

### Security

Fixed CVE-2026-64306 in the Linux kernel.

### Security

Updated containerd to v2.3.2., containerd-test to v2.3.2.. This resolves CVE-2026-46680, CVE-2026-50195, CVE-2026-53488, CVE-2026-53492.

### Change

On cchost boards, autoload IMA policy on boot.

### Security

Fixed CVE-2026-64313 in the Linux kernel.

### Fixed

Updated dev-cpp/abseil-cpp
to v20230802.0; dev-libs/flatbuffersto v24.3.25; sys-devel/autofdo to
v0.30-r12; media-libs/cros-camera-hal-fake to v0.0.1-r616;
chromeos-base/chromeos-dbus-bindings to v0.0.1-r2800;
chromeos-base/chromeos-installer to v0.1.0-r4432;
chromeos-base/hardware\_verifier\_proto to v0.0.1-r819;
chromeos-base/imageloader to v0.0.1-r2064; chromeos-base/libbrillo to
v0.0.1-r2547; chromeos-base/libchrome to v0.0.1-r1242;
chromeos-base/libhwsec-foundation to v0.0.1-r826;
chromeos-base/libstorage to v0.0.1-r162; chromeos-base/metrics to
v0.0.2-r3890; chromeos-base/perfetto to v48.1-r69; chromeos-base/quipper
to v0.0.1-r3050; chromeos-base/system\_api to v0.0.1-r5972;
chromeos-base/update\_engine to v0.0.3-r5184;
chromeos-base/vboot\_reference to v1.0-r2986;dev-rust/vboot\_reference-sys
to v1.0.0-r36; chromeos-base/verity to v0.0.1-r583; chromeos-base/vpd to
v0.0.1-r339; Removed packages dev-util/bazel,dev-util/iwyu, and
dev-util/cvise; Removed chromeos-base/crash-reporter.

### Change

Set static UUID for the stateful partition.

### Security

Fixed CVE-2026-64317 in the Linux kernel.

### Fixed

Updated dev-lang/rust, dev-lang/rust-host, dev-lang/rust-bootstrap to v1.84.1; dev-rust/protobuf-codegen to v2.28.0; dev-rust/system\_api to v0.24.53-r1596; dev-rust/third-party-crates-src to v0.0.1-r288.

### Change

Switch cchost-\* boards to legacy iptables.

### Security

Fixed CVE-2026-64319 in the Linux kernel.

### Fixed

Updated dev-libs/isa-l to v2.32.1.

### Change

Update sys-process/audit to v3.0.9.

### Security

Fixed CVE-2026-64320 in the Linux kernel.

### Fixed

Updated sys-devel/gdb to v15.1; sys-apps/flashrom to v0.9.9-r1758; dev-python/cryptography to v43.0.3; Update dev-python/pyopenssl to v24.2.1.

### Security

Updated app-arch/gzip to v1.14\_p20260502, app-arch/xz-utils to v5.4.7, app-arch/zstd to v1.5.7, app-crypt/mit-krb5 to v1.22.2, app-editors/vim to v9.1.2148, app-editors/vim-core to v9.1.2148, dev-libs/libaio to v0.3.113-r2, dev-libs/xxhash to v0.8.3, dev-python/PySocks to v1.6.8, dev-python/markupsafe to v2.1.5, dev-python/pyrsistent to v0.14.11, dev-python/python-magic to v0.4.27, dev-python/pyyaml to v6.0.3, dev-python/rfc3339-validator to v0.1.4-r1, net-misc/rsync to v3.4.4, sys-apps/mawk to v1.3.4\_p20260302, sys-libs/libxcrypt to v4.4.38, sys-libs/talloc to v2.4.4, sys-fs/lvm2 to v2.03.39, sys-libs/binutils-libs to v2.46.1.. This resolves CVE-2025-69644.

### Security

Fixed CVE-2026-64322 in the Linux kernel.

### Fixed

Updated sys-devel/llvm to v20.0\_pre547379; sys-libs/compiler-rt to v20.0\_pre547379; sys-libs/libcxx to v20.0\_pre547379; sys-libs/llvm-libunwind to v20.0\_pre547379.

### Change

Updated app-containers/cloud-provider-gcp to v35.0.8, app-containers/docker-credential-gcr to v2.1.32, app-containers/nvidia-container-toolkit to v1.17.9, dev-python/oauthlib to v3.0.2, net-fs/nfs-utils to v2.6.4, sys-libs/libapparmor to v3.1.7..

### Security

Fixed CVE-2026-64323 in the Linux kernel.

### Fixed

Upgrade Kubernetes to 1.36.1

### Security

Fixed CVE-2026-64324 in the Linux kernel.

### Fixed

Upgraded app-admin/oslogin to v20260626.00.

### Change

Updated dev-libs/libtraceevent to v1.7.3, dev-libs/libtracefs to v1.6.4, net-firewall/conntrack-tools to v1.4.9, sys-fs/fuse to v2.9.9, sys-fs/fuse-common to v3.10.5.

### Security

Fixed CVE-2026-64326 in the Linux kernel.

### Fixed

Upgraded app-crypt/sbsigntools to v0.42.0, and
net-misc/m2crypto to v0.42.0.

### Security

Fixed CVE-2026-64354 in the Linux kernel.

### Fixed

Upgraded chromeos-base/debugd-client to v0.0.1-r2739.

### Change

Updated google-guest-configs to v20260121.00.

### Security

Fixed CVE-2026-64355 in the Linux kernel.

### Fixed

Upgraded dev-db/sqlite to v3.53.3.

### Change

Updated sys-apps/casfs to v0.1.14.

### Security

Fixed CVE-2026-64357 in the Linux kernel.

### Fixed

Upgraded dev-libs/expat to v2.8.2.

### Change

Updated sys-libs/pam to v1.5.3.

### Security

Fixed CVE-2026-64368 in the Linux kernel.

### Fixed

Upgraded dev-libs/openssl from v3.5.6 to v4.0.0.

### Security

Fixed CVE-2026-64370 in the Linux kernel.

### Fixed

Upgraded net-misc/chrony to v4.8-r2.

### Security

Fixed CVE-2026-64373 in the Linux kernel.

### Fixed

Upgraded net-misc/curl to 8.21.0.

### Security

Fixed CVE-2026-64378 in the Linux kernel.

### Fixed

Upgraded net-misc/socat to v1.8.1.3.

### Security

Fixed CVE-2026-64379 in the Linux kernel.

### Fixed

Upgraded sys-apps/acl to v2.4.0.

### Security

Fixed CVE-2026-64380 in the Linux kernel.

### Fixed

Upgraded sys-apps/attr to v2.6.0.

### Security

Fixed CVE-2026-64381 in the Linux kernel.

### Change

Updated the Linux kernel to v6.18.39.

### Security

Fixed CVE-2026-64382 in the Linux kernel.

### Security

Fixed CVE-2026-29111 in sys-apps/systemd

### Change

Updated uhaul to v6.18-0.

### Security

Fixed CVE-2026-64383 in the Linux kernel.

### Security

Fixed CVE-2026-39827, CVE-2026-39828, CVE-2026-39829, CVE-2026-39830, CVE-2026-39831, CVE-2026-39832, CVE-2026-39833, CVE-2026-39834, CVE-2026-39835, CVE-2026-42508, CVE-2026-46595, CVE-2026-46597, and CVE-2026-46598 in dev-go/crypto.

### Security

Fixed CVE-2026-64384 in the Linux kernel.

### Security

Fixed CVE-2026-40225 in sys-apps/systemd.

### Security

Fixed CVE-2026-64385 in the Linux kernel.

### Security

Fixed CVE-2026-40355 and CVE-2026-40356 in
app-crypt/mit-krb5.

### Security

Fixed CVE-2026-64386 in the Linux kernel.

### Security

Fixed CVE-2026-58469, CVE-2026-58471, CVE-2026-58472 in net-misc/wget.

### Security

Fixed CVE-2026-64387 in the Linux kernel.

### Security

Fixed CVE-2026-58470 in net-misc/wget.

### Change

Upgraded sys-apps/ek-cpu-balloon to v1.2.3.

### Security

Fixed CVE-2026-64411 in the Linux kernel.

### Security

Fixed CVE-2026-59890 in dev-python/setuptools.

### Change

Upgraded sys-apps/iproute2 to version 6.18.0.

### Security

Fixed CVE-2026-64412 in the Linux kernel.

### Change

Upgraded sys-apps/xemu to v0.0.9.

### Security

Fixed CVE-2026-64414 in the Linux kernel.

### Security

Updated glib and gdbus-codegen to v2.89.1. This resolves
CVE-2026-58013,CVE-2026-58014,CVE-2026-58015,CVE-2026-58016.

### Change

Upgraded sys-fs/cryptsetup to v2.8.6.

### Security

Fixed CVE-2026-64415 in the Linux kernel.

### Security

Upgraded net-misc/openssh to version 10.3\_p1. This resolves
CVE-2026-35387 and CVE-2026-35388.

### Change

Upgraded sysram to v6.18-0.

### Security

Fixed CVE-2026-64418 in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: fs.epoll.max\_user\_watches: 1808094 -> 1807627
* Changed: fs.fanotify.max\_user\_marks: 68395 -> 68378
* Changed: fs.inotify.max\_user\_watches: 64173 -> 64158
* Changed: kernel.threads-max: 63460 -> 63443
* Changed: net.ipv4.tcp\_mem: 93993 125327 187986 -> 93969 125295 187938
* Changed: net.ipv4.udp\_mem: 187989 250655 375978 -> 187941 250590 375882
* Changed: user.max\_cgroup\_namespaces: 31730 -> 31721
* Changed: user.max\_fanotify\_marks: 68395 -> 68378
* Changed: user.max\_inotify\_watches: 64173 -> 64158
* Changed: user.max\_ipc\_namespaces: 31730 -> 31721
* Changed: user.max\_mnt\_namespaces: 31730 -> 31721
* Changed: user.max\_net\_namespaces: 31730 -> 31721
* Changed: user.max\_pid\_namespaces: 31730 -> 31721
* Changed: user.max\_time\_namespaces: 31730 -> 31721
* Changed: user.max\_user\_namespaces: 31730 -> 31721
* Changed: user.max\_uts\_namespaces: 31730 -> 31721
* Changed: vm.lowmem\_reserve\_ratio: 256 256 32 0 -> 256 256 32 0 0

### Change

cchost: Add bpf-lsm-policy for VM restrictions.

### Security

Fixed CVE-2026-64422 in the Linux kernel.

### Change

cchost: Increased the size of the kernel partitions from 16 MiB to 32 MiB.

### Security

Fixed CVE-2026-64423 in the Linux kernel.

### Security

Fixed CVE-2026-64425 in the Linux kernel.

### Feature

Added TPUDirect support.

### Security

Fixed CVE-2026-64432 in the Linux kernel.

### Feature

Added nvidia-fs support to the COS GPU installer.

### Security

Fixed CVE-2026-64435 in the Linux kernel.

### Feature

Added support for 590.44.01 and 590.48.01 NVIDIA driver for NVIDIA\_RTX\_PRO\_6000

### Security

Fixed CVE-2026-64436 in the Linux kernel.

### Feature

Added support for 8th generation TPU devices.

### Security

Fixed CVE-2026-64448 in the Linux kernel.

### Feature

Added support for NVIDIA driver v535.288.01, v570.211.01 and v580.126.09.

### Security

Fixed CVE-2026-64456 in the Linux kernel.

### Feature

Added support for larger ring sizes for the GVNIC driver in DQO-QPL mode.

### Security

Fixed CVE-2026-64473 in the Linux kernel.

### Feature

Added support for loading the ublk kernel module.

### Security

Fixed CVE-2026-64474 in the Linux kernel.

### Feature

Added support for zswap in the Linux kernel.

### Security

Fixed CVE-2026-64475 in the Linux kernel.

### Feature

Added the cos\_kernel\_args tool that allows manipulating kernel command line arguments of a COS image.

### Security

Fixed CVE-2026-64512 in the Linux kernel.

### Feature

Changed default sysctl networking values on A4x-max machine type only.

### Security

Fixed CVE-2026-64514 in the Linux kernel.

### Feature

Enabled CONFIG\_MEMORY\_FAILURE in the Linux kernel for ARM64. This should improve memory errors handling when running CUDA workloads.

### Security

Fixed CVE-2026-64556 in the Linux kernel.

### Feature

Enabled dynamic configuration of FUSE max pages limit.

### Security

Upgraded net-libs/nghttp2 to 1.69.0 and fixed CVE-2026-58055.

### Feature

Enabled dynamic debug in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250715 376068 -> 188034 250714 376068

### Feature

Reverted iproute2 to v5.16.0.

### Feature

Switched to using systemd-resolved stub resolver by default, which fixes DNS caching issues.

### Fixed

Added support for NVIDIA GRID driver version 580.159.03.

### Fixed

Added support for NVIDIA driver v580.126.09-grid for NVIDIA\_RTX\_PRO\_6000 GPU type.

### Fixed

Added support for NVIDIA driver v580.159.03.

### Fixed

Added support for NVIDIA driver v580.159.04.

### Fixed

Added support for NVIDIA driver v595.71.05.

### Fixed

Added support for NVIDIA drivers v580.126.16 and v580.126.20.

### Fixed

Changed google-guest-agent's plugin installation path to /var/lib/google/guest-agent.

### Fixed

Dropped support for NVIDIA MFT Tools v4.32.0.

### Fixed

Enabled buffer overflow detection for kernel str/mem functions.

### Fixed

Fixed a crash that occurs when using the `configfile` or
`source` GRUB2 commands when Secure Boot is enabled.

### Fixed

Fixed a kernel bug which could cause traffic drops after NIC resets.

### Fixed

Fixed an ek-cpu-balloon bug which would result in CPUs being underreported on ek machines with SMT enabled.

### Fixed

Update udev rule for protected\_stateful\_partition

### Security

Updated containerd to v2.3.2., containerd-test to v2.3.2.. This resolves CVE-2026-35469, CVE-2026-46680, CVE-2026-50195, CVE-2026-53488, CVE-2026-53492.

### Fixed

Updated dev-cpp/abseil-cpp
to v20230802.0; dev-libs/flatbuffersto v24.3.25; sys-devel/autofdo to
v0.30-r12; media-libs/cros-camera-hal-fake to v0.0.1-r616;
chromeos-base/chromeos-dbus-bindings to v0.0.1-r2800;
chromeos-base/chromeos-installer to v0.1.0-r4432;
chromeos-base/hardware\_verifier\_proto to v0.0.1-r819;
chromeos-base/imageloader to v0.0.1-r2064; chromeos-base/libbrillo to
v0.0.1-r2547; chromeos-base/libchrome to v0.0.1-r1242;
chromeos-base/libhwsec-foundation to v0.0.1-r826;
chromeos-base/libstorage to v0.0.1-r162; chromeos-base/metrics to
v0.0.2-r3890; chromeos-base/perfetto to v48.1-r69; chromeos-base/quipper
to v0.0.1-r3050; chromeos-base/system\_api to v0.0.1-r5972;
chromeos-base/update\_engine to v0.0.3-r5184;
chromeos-base/vboot\_reference to v1.0-r2986;dev-rust/vboot\_reference-sys
to v1.0.0-r36; chromeos-base/verity to v0.0.1-r583; chromeos-base/vpd to
v0.0.1-r339; Removed packages dev-util/bazel,dev-util/iwyu, and
dev-util/cvise; Removed chromeos-base/crash-reporter.

### Fixed

Updated dev-lang/rust, dev-lang/rust-host, dev-lang/rust-bootstrap to v1.84.1; dev-rust/protobuf-codegen to v2.28.0; dev-rust/system\_api to v0.24.53-r1596; dev-rust/third-party-crates-src to v0.0.1-r288.

### Fixed

Updated dev-libs/isa-l to v2.32.1.

### Fixed

Updated sys-devel/gdb to v15.1; sys-apps/flashrom to v0.9.9-r1758; dev-python/cryptography to v43.0.3; Update dev-python/pyopenssl to v24.2.1.

### Fixed

Updated sys-devel/llvm to v20.0\_pre547379; sys-libs/compiler-rt to v20.0\_pre547379; sys-libs/libcxx to v20.0\_pre547379; sys-libs/llvm-libunwind to v20.0\_pre547379.

### Fixed

Upgrade Kubernetes to 1.36.1

### Fixed

Upgraded CASFS to v0.1.3.

### Fixed

Upgraded app-admin/google-guest-agent to v20260121.00.

### Fixed

Upgraded app-admin/google-osconfig-agent to v20260119.00.

### Fixed

Upgraded app-admin/logrotate to v3.22.0-r1.

### Fixed

Upgraded app-admin/oslogin to v20260626.00.

### Fixed

Upgraded app-admin/sosreport to v4.11.2.

### Fixed

Upgraded app-arch/unzip to v6.0\_p29-r2.

### Fixed

Upgraded app-containers/cni-plugins to v1.9.1.

### Fixed

Upgraded app-containers/docker to v29.4.3, Upgraded app-containers/docker-test to v29.4.3, Upgraded app-containers/docker-cli to v29.4.3.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.8.

### Fixed

Upgraded app-crypt/sbsigntools to v0.42.0, and
net-misc/m2crypto to v0.42.0.

### Fixed

Upgraded app-emulation/cloud-init to v26.1.

### Fixed

Upgraded app-shells/dash to v0.5.13.4-r2.

### Fixed

Upgraded chromeos-base/chromeos-common-script to v0.0.1-r672.

### Fixed

Upgraded chromeos-base/debugd-client to v0.0.1-r2739.

### Fixed

Upgraded chromeos-base/google-breakpad to v2026.06.22.165940-r278.

### Fixed

Upgraded chromeos-base/power\_manager-client to v0.0.1-r2973.

### Fixed

Upgraded chromeos-base/session\_manager-client to v0.0.1-r2834.

### Fixed

Upgraded cos-gpu-installer to v2.7.4.

### Fixed

Upgraded dev-db/sqlite to v3.53.3.

### Fixed

Upgraded dev-libs/expat to v2.8.2.

### Fixed

Upgraded dev-libs/openssl from v3.5.6 to v4.0.0.

### Fixed

Upgraded dev-util/gn to v2331.

### Fixed

Upgraded dev-utils/gdbus-codegen to v2.86.3.

### Fixed

Upgraded net-firewall/iptables to v1.8.13.

### Fixed

Upgraded net-libs/libnetfilter\_conntrack to v1.1.1.

### Fixed

Upgraded net-libs/libnetfilter\_queue to v1.0.5-r1.

### Fixed

Upgraded net-misc/chrony to v4.8-r2.

### Security

Upgraded net-misc/curl to 8.21.0. to fix CVE-2025-13034, CVE-2025-14017, CVE-2025-14524, CVE-2025-14819, CVE-2025-15079, CVE-2025-15224, CVE-2026-1965, CVE-2026-3783, CVE-2026-4873, CVE-2026-5545, CVE-2026-5773, CVE-2026-6253, CVE-2026-6276, CVE-2026-6429, CVE-2026-7009, CVE-2026-7168.

### Fixed

Upgraded net-misc/socat to v1.8.1.3.

### Fixed

Upgraded sys-apps/acl to v2.4.0.

### Fixed

Upgraded sys-apps/attr to v2.6.0.

### Fixed

Upgraded sys-apps/file to v5.47-r1.

### Fixed

Upgraded sys-apps/gentoo-functions to v1.7.7.

### Fixed

Upgraded sys-apps/hwdata to v0.401.

### Fixed

Upgraded sys-apps/less to v704.

### Fixed

Upgraded sys-apps/makedumpfile to v1.7.9.

### Fixed

Upgraded sys-apps/pv to v1.10.4.

### Fixed

Upgraded sys-libs/libcap to v2.78.

### Fixed

Upgraded sys-libs/libcap-ng to v0.9.3.

### Fixed

Upgraded sys-libs/zlib to v1.3.2-r1.

### Fixed

Upgraded sys-process/lsof to v4.99.6.

### Fixed

Upgraded sys-process/procps to v4.0.6.

### Fixed

Upgraded the dump capture kernel to Linux v6.18.

### Fixed

Upgraded the galog version to v0.0.0-20250924170816-9dbf105986f4 in google-guest-agent to fix an issue with high CPU consumption.

### Fixed

Upgraded virtual/logger to v0-r3.

### Security

Fixed CVE-2025-15281 and CVE-2026-0861 in sys-libs/glibc.

### Security

Fixed CVE-2025-40147 in the Linux kernel.

### Security

Fixed CVE-2026-0915 in sys-apps/glibc.

### Security

Fixed CVE-2026-0994 in dev-libs/protobuf.

### Security

Fixed CVE-2026-27135 in net-libs/nghttp2.

### Security

Fixed CVE-2026-29111 in sys-apps/systemd

### Security

Fixed CVE-2026-32597 with pyjwt package upgrade to v2.12.1.

### Security

Fixed CVE-2026-33997 and CVE-2026-34040 in Docker.

### Security

Fixed CVE-2026-34743 in app-arch/xz-utils.

### Security

Fixed CVE-2026-35385 and CVE-2026-35386 in net-misc/openssh.

### Security

Fixed CVE-2026-35414 in net-misc/openssh.

### Security

Fixed CVE-2026-40225 in sys-apps/systemd.

### Security

Fixed CVE-2026-40226 in sys-apps/systemd.

### Security

Fixed CVE-2026-40355 and CVE-2026-40356 in
app-crypt/mit-krb5.

### Security

Fixed CVE-2026-4046 in sys-libs/glibc.

### Security

Fixed CVE-2026-4437,CVE-2026-4438 in sys-libs/glibc.

### Security

Fixed CVE-2026-44431 in dev-python/urllib3.

### Security

Fixed CVE-2026-50195, CVE-2026-53488, CVE-2026-53492, CVE-2026-53489, and CVE-2026-47262 in app-containers/containerd.

### Security

Fixed CVE-2026-58469, CVE-2026-58471, CVE-2026-58472 in net-misc/wget.

### Security

Fixed CVE-2026-5928 in sys-libs/glibc.

### Security

Fixed CVE-2026-6238 in sys-libs/glibc.

### Security

Fixed CVE-2026-6732 in dev-libs/libxml2.

### Security

Fixed CVE-2026-7210 in dev-lang/python.

### Security

Fixed EFI variable OOB read in grub config parsing.

### Security

Fixed KCTF-329f0b9 in the Linux kernel.

### Security

Fixed KCTF-7cb9a23 in the Linux kernel.

### Security

Fixed KCTF-c9bc175 in the Linux kernel.

### Security

Fixed KCTF-e3f000f in the Linux kernel.

### Security

Fixed KCTF-f8db647 in the Linux kernel.

### Security

Fixed argument injection in toolbox.

### Security

Updated dev-lang/go to 1.25.10. This fixes CVE-2026-33814,CVE-2026-39819,CVE-2026-39823,CVE-2026-39825,CVE-2026-42499,CVE-2026-39817,CVE-2026-39820,CVE-2026-39826,CVE-2026-39836.

### Security

Updated dev-libs/libxml2 to version 2.14.6. This resolves CVE-2025-6021.

### Security

Updated dev-python/pyjwt to v2.13.0. This fixes
CVE-2026-48522, CVE-2026-48524, CVE-2026-48525, CVE-2026-485256.

### Security

Updated glib to v2.89.1., gdbus-codegen to v2.89.1.. This resolves CVE-2026-58013, CVE-2026-58014, CVE-2026-58015, CVE-2026-58016.

### Security

Updated go to v1.25.9. This resolves CVE-2026-32280, CVE-2026-32281, CVE-2026-32283, CVE-2026-27140, CVE-2026-27144.

### Security

Upgraded dev-libs/glib to v2.86.3. This fixes CVE-2025-14087, CVE-2025-14512 and CVE-2025-13601.

### Security

Upgraded dev-libs/libgcrypt to v1.10.4 to fix CVE-2026-41989.

### Security

Upgraded dev-libs/openssl to v3.5.7 to fix CVE-2025-15467, CVE-2026-28387, CVE-2026-28388, CVE-2026-28389, CVE-2026-28390, CVE-2026-31790, CVE-2026-34180, CVE-2026-34181, CVE-2026-34182, CVE-2026-34183, CVE-2026-42764, CVE-2026-45445, CVE-2026-45447, CVE-2026-7383, CVE-2026-9076.

### Security

Upgraded net-misc/openssh to 10.3\_p1. to fix CVE-2026-35387, CVE-2026-35388.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250715 376068 -> 188034 250714 376068

### Change



### cos-125-19216-532-62

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.94](https://cos.googlesource.com/third_party/kernel/+/b55274a679ceb2601d9a03609106e985b577cb38 ) | v27.5.1 | v2.1.9 | [See List](https://storage.googleapis.com/cos-tools/19216.532.62/lakitu/gpu_driver_versions.textproto) |

### Change

cchost: Add bpf-lsm-policy for VM restrictions.

### Fixed

Added kernel patch to reduce bcache garbage collection sleep
interval to prevent I/O stalls.

### Security

Fixed CVE-2026-35177 in app-editors/vim and app-editors/vim-core.

### Security

Fixed CVE-2026-39827, CVE-2026-39828, CVE-2026-39829, CVE-2026-39830, CVE-2026-39831, CVE-2026-39832, CVE-2026-39833, CVE-2026-39834, CVE-2026-39835, CVE-2026-42508, CVE-2026-46595, CVE-2026-46597, and CVE-2026-46598 in dev-go/crypto.

### Security

Fixed CVE-2026-58470 in net-misc/wget.

### Security

Fixed CVE-2026-59890 in dev-python/setuptools.

### Security

Fixed CVE-2026-64227 in the Linux kernel.

### Security

Fixed CVE-2026-64244 in the Linux kernel.

### Security

Fixed CVE-2026-64247 in the Linux kernel.

### Security

Fixed CVE-2026-64265 in the Linux kernel.

### Security

Fixed CVE-2026-64266 in the Linux kernel.

### Security

Fixed CVE-2026-64284 in the Linux kernel.

### Security

Fixed CVE-2026-64289 in the Linux kernel.

### Security

Fixed CVE-2026-64294 in the Linux kernel.

### Security

Fixed CVE-2026-64298 in the Linux kernel.

### Security

Fixed CVE-2026-64299 in the Linux kernel.

### Security

Fixed CVE-2026-64306 in the Linux kernel.

### Security

Fixed CVE-2026-64313 in the Linux kernel.

### Security

Fixed CVE-2026-64317 in the Linux kernel.

### Security

Fixed CVE-2026-64319 in the Linux kernel.

### Security

Fixed CVE-2026-64322 in the Linux kernel.

### Security

Fixed CVE-2026-64323 in the Linux kernel.

### Security

Fixed CVE-2026-64324 in the Linux kernel.

### Security

Fixed CVE-2026-64326 in the Linux kernel.

### Security

Fixed CVE-2026-64354 in the Linux kernel.

### Security

Fixed CVE-2026-64357 in the Linux kernel.

### Security

Fixed CVE-2026-64368 in the Linux kernel.

### Security

Fixed CVE-2026-64370 in the Linux kernel.

### Security

Fixed CVE-2026-64373 in the Linux kernel.

### Security

Fixed CVE-2026-64378 in the Linux kernel.

### Security

Fixed CVE-2026-64379 in the Linux kernel.

### Security

Fixed CVE-2026-64381 in the Linux kernel.

### Security

Fixed CVE-2026-64382 in the Linux kernel.

### Security

Fixed CVE-2026-64383 in the Linux kernel.

### Security

Fixed CVE-2026-64384 in the Linux kernel.

### Security

Fixed CVE-2026-64385 in the Linux kernel.

### Security

Fixed CVE-2026-64386 in the Linux kernel.

### Security

Fixed CVE-2026-64387 in the Linux kernel.

### Security

Fixed CVE-2026-64411 in the Linux kernel.

### Security

Fixed CVE-2026-64412 in the Linux kernel.

### Security

Fixed CVE-2026-64414 in the Linux kernel.

### Security

Fixed CVE-2026-64415 in the Linux kernel.

### Security

Fixed CVE-2026-64418 in the Linux kernel.

### Security

Fixed CVE-2026-64422 in the Linux kernel.

### Security

Fixed CVE-2026-64423 in the Linux kernel.

### Security

Fixed CVE-2026-64425 in the Linux kernel.

### Security

Fixed CVE-2026-64432 in the Linux kernel.

### Security

Fixed CVE-2026-64435 in the Linux kernel.

### Security

Fixed CVE-2026-64436 in the Linux kernel.

### Security

Fixed CVE-2026-64448 in the Linux kernel.

### Security

Fixed CVE-2026-64456 in the Linux kernel.

### Security

Fixed CVE-2026-64473 in the Linux kernel.

### Security

Fixed CVE-2026-64474 in the Linux kernel.

### Security

Fixed CVE-2026-64475 in the Linux kernel.

### Security

Fixed CVE-2026-64512 in the Linux kernel.

### Security

Fixed CVE-2026-64514 in the Linux kernel.

### Security

Upgraded net-libs/nghttp2 to 1.69.0 and fixed CVE-2026-58055.

### Change



### cos-121-18867-528-43

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.143](https://cos.googlesource.com/third_party/kernel/+/e8e66bd1d91bd654ea9b0f91452b6dbc02413296 ) | v27.5.1 | v2.0.10 | [See List](https://storage.googleapis.com/cos-tools/18867.528.43/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-39827, CVE-2026-39828, CVE-2026-39829, CVE-2026-39830, CVE-2026-39831, CVE-2026-39832, CVE-2026-39833, CVE-2026-39834, CVE-2026-39835, CVE-2026-42508, CVE-2026-46595, CVE-2026-46597, and CVE-2026-46598 in dev-go/crypto.

### Security

Fixed CVE-2026-58470 in net-misc/wget.

### Security

Fixed CVE-2026-59890 in dev-python/setuptools.

### Security

Fixed CVE-2026-64227 in the Linux kernel.

### Security

Fixed CVE-2026-64266 in the Linux kernel.

### Security

Fixed CVE-2026-64286 in the Linux kernel.

### Security

Fixed CVE-2026-64287 in the Linux kernel.

### Security

Fixed CVE-2026-64294 in the Linux kernel.

### Security

Fixed CVE-2026-64298 in the Linux kernel.

### Security

Fixed CVE-2026-64299 in the Linux kernel.

### Security

Fixed CVE-2026-64306 in the Linux kernel.

### Security

Fixed CVE-2026-64313 in the Linux kernel.

### Security

Fixed CVE-2026-64317 in the Linux kernel.

### Security

Fixed CVE-2026-64322 in the Linux kernel.

### Security

Fixed CVE-2026-64323 in the Linux kernel.

### Security

Fixed CVE-2026-64324 in the Linux kernel.

### Security

Fixed CVE-2026-64326 in the Linux kernel.

### Security

Fixed CVE-2026-64355 in the Linux kernel.

### Security

Fixed CVE-2026-64368 in the Linux kernel.

### Security

Fixed CVE-2026-64370 in the Linux kernel.

### Security

Fixed CVE-2026-64373 in the Linux kernel.

### Security

Fixed CVE-2026-64379 in the Linux kernel.

### Security

Fixed CVE-2026-64380 in the Linux kernel.

### Security

Fixed CVE-2026-64381 in the Linux kernel.

### Security

Fixed CVE-2026-64382 in the Linux kernel.

### Security

Fixed CVE-2026-64383 in the Linux kernel.

### Security

Fixed CVE-2026-64384 in the Linux kernel.

### Security

Fixed CVE-2026-64385 in the Linux kernel.

### Security

Fixed CVE-2026-64386 in the Linux kernel.

### Security

Fixed CVE-2026-64387 in the Linux kernel.

### Security

Fixed CVE-2026-64411 in the Linux kernel.

### Security

Fixed CVE-2026-64412 in the Linux kernel.

### Security

Fixed CVE-2026-64422 in the Linux kernel.

### Security

Fixed CVE-2026-64423 in the Linux kernel.

### Security

Fixed CVE-2026-64425 in the Linux kernel.

### Security

Fixed CVE-2026-64435 in the Linux kernel.

### Security

Fixed CVE-2026-64436 in the Linux kernel.

### Security

Fixed CVE-2026-64448 in the Linux kernel.

### Security

Fixed CVE-2026-64456 in the Linux kernel.

### Security

Fixed CVE-2026-64475 in the Linux kernel.

### Security

Fixed CVE-2026-64507 in the Linux kernel.

### Security

Fixed CVE-2026-64508 in the Linux kernel.

### Security

Fixed CVE-2026-64512 in the Linux kernel.

### Security

Fixed CVE-2026-64514 in the Linux kernel.

### Security

Fixed CVE-2026-64530 in the Linux kernel.

### Security

Fixed CVE-2026-64534 in the Linux kernel.

### Security

Fixed CVE-2026-64538 in the Linux kernel.

### Security

Fixed CVE-2026-64545 in the Linux kernel.

### Security

Fixed CVE-2026-64546 in the Linux kernel.

### Security

Fixed CVE-2026-64548 in the Linux kernel.

### Security

Fixed CVE-2026-64552 in the Linux kernel.

### Security

Fixed CVE-2026-64554 in the Linux kernel.

### Security

Fixed CVE-2026-64556 in the Linux kernel.

### Change



### cos-117-18613-675-37

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.143](https://cos.googlesource.com/third_party/kernel/+/b0b83196d5c4f472105d9376928cc3c513c17e23 ) | v24.0.9 | v1.7.34 | [See List](https://storage.googleapis.com/cos-tools/18613.675.37/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-35177 in app-editors/vim and app-editors/vim-core.

### Security

Fixed CVE-2026-39827, CVE-2026-39828, CVE-2026-39829, CVE-2026-39830, CVE-2026-39831, CVE-2026-39832, CVE-2026-39833, CVE-2026-39834, CVE-2026-39835, CVE-2026-42508, CVE-2026-46595, CVE-2026-46597, and CVE-2026-46598 in dev-go/crypto.

### Security

Fixed CVE-2026-58470 in net-misc/wget.

### Security

Fixed CVE-2026-59890 in dev-python/setuptools.

### Security

Fixed CVE-2026-64244 in the Linux kernel.

### Security

Fixed CVE-2026-64247 in the Linux kernel.

### Security

Fixed CVE-2026-64266 in the Linux kernel.

### Security

Fixed CVE-2026-64294 in the Linux kernel.

### Security

Fixed CVE-2026-64298 in the Linux kernel.

### Security

Fixed CVE-2026-64299 in the Linux kernel.

### Security

Fixed CVE-2026-64306 in the Linux kernel.

### Security

Fixed CVE-2026-64313 in the Linux kernel.

### Security

Fixed CVE-2026-64317 in the Linux kernel.

### Security

Fixed CVE-2026-64322 in the Linux kernel.

### Security

Fixed CVE-2026-64323 in the Linux kernel.

### Security

Fixed CVE-2026-64324 in the Linux kernel.

### Security

Fixed CVE-2026-64326 in the Linux kernel.

### Security

Fixed CVE-2026-64355 in the Linux kernel.

### Security

Fixed CVE-2026-64368 in the Linux kernel.

### Security

Fixed CVE-2026-64370 in the Linux kernel.

### Security

Fixed CVE-2026-64373 in the Linux kernel.

### Security

Fixed CVE-2026-64379 in the Linux kernel.

### Security

Fixed CVE-2026-64380 in the Linux kernel.

### Security

Fixed CVE-2026-64381 in the Linux kernel.

### Security

Fixed CVE-2026-64382 in the Linux kernel.

### Security

Fixed CVE-2026-64383 in the Linux kernel.

### Security

Fixed CVE-2026-64384 in the Linux kernel.

### Security

Fixed CVE-2026-64385 in the Linux kernel.

### Security

Fixed CVE-2026-64386 in the Linux kernel.

### Security

Fixed CVE-2026-64387 in the Linux kernel.

### Security

Fixed CVE-2026-64411 in the Linux kernel.

### Security

Fixed CVE-2026-64412 in the Linux kernel.

### Security

Fixed CVE-2026-64422 in the Linux kernel.

### Security

Fixed CVE-2026-64423 in the Linux kernel.

### Security

Fixed CVE-2026-64425 in the Linux kernel.

### Security

Fixed CVE-2026-64435 in the Linux kernel.

### Security

Fixed CVE-2026-64436 in the Linux kernel.

### Security

Fixed CVE-2026-64448 in the Linux kernel.

### Security

Fixed CVE-2026-64456 in the Linux kernel.

### Security

Fixed CVE-2026-64474 in the Linux kernel.

### Security

Fixed CVE-2026-64475 in the Linux kernel.

### Security

Fixed CVE-2026-64507 in the Linux kernel.

### Security

Fixed CVE-2026-64508 in the Linux kernel.

### Security

Fixed CVE-2026-64512 in the Linux kernel.

### Security

Fixed CVE-2026-64514 in the Linux kernel.

### Security

Fixed CVE-2026-64530 in the Linux kernel.

### Security

Fixed CVE-2026-64534 in the Linux kernel.

### Security

Fixed CVE-2026-64538 in the Linux kernel.

### Security

Fixed CVE-2026-64545 in the Linux kernel.

### Security

Fixed CVE-2026-64546 in the Linux kernel.

### Security

Fixed CVE-2026-64552 in the Linux kernel.

### Security

Fixed CVE-2026-64554 in the Linux kernel.

### Security

Upgraded net-libs/nghttp2 to 1.69.0 and fixed CVE-2026-58055.

---
## 2026-07-30

### Change



### cos-121-18867-528-36

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.143](https://cos.googlesource.com/third_party/kernel/+/400af8cd3f9a397a9d99e1ee065650e6f0d9a8ec ) | v27.5.1 | v2.0.10 | [See List](https://storage.googleapis.com/cos-tools/18867.528.36/lakitu/gpu_driver_versions.textproto) |

### Change

Added opt-in support for the guest
agent extensions manager, MWLID, and Telemetry extensions.

### Security

Fixed CVE-2026-29111 in sys-apps/systemd

### Security

Fixed CVE-2026-35177 in app-editors/vim and app-editors/vim-core.

### Security

Fixed CVE-2026-3644 in dev-lang/python

### Security

Fixed CVE-2026-40355 and CVE-2026-40356 in app-crypt/mit-krb5.

### Security

Fixed CVE-2026-53381 in the Linux kernel.

### Security

Fixed CVE-2026-53385 in the Linux kernel.

### Security

Fixed CVE-2026-53388 in the Linux kernel.

### Security

Fixed CVE-2026-53391 in the Linux kernel.

### Security

Fixed CVE-2026-53397 in the Linux kernel.

### Security

Fixed CVE-2026-53398 in the Linux kernel.

### Security

Fixed CVE-2026-59995, CVE-2026-59996, CVE-2026-59997, CVE-2026-59999, CVE-2026-60000, CVE-2026-60001, and
CVE-2026-60002 in openssh.

### Security

Fixed CVE-2026-6019 in dev-lang/python

### Security

Fixed CVE-2026-63794 in the Linux kernel.

### Security

Fixed CVE-2026-63795 in the Linux kernel.

### Security

Fixed CVE-2026-63800 in the Linux kernel.

### Security

Fixed CVE-2026-63802 in the Linux kernel.

### Security

Fixed CVE-2026-63807 in the Linux kernel.

### Security

Fixed CVE-2026-63809 in the Linux kernel.

### Security

Fixed CVE-2026-63823 in the Linux kernel.

### Security

Fixed CVE-2026-63824 in the Linux kernel.

### Security

Fixed CVE-2026-63827 in the Linux kernel.

### Security

Fixed CVE-2026-63828 in the Linux kernel.

### Security

Fixed CVE-2026-63830 in the Linux kernel.

### Security

Fixed CVE-2026-64244 in the Linux kernel.

### Security

Fixed CVE-2026-64247 in the Linux kernel.

### Security

Upgraded net-libs/nghttp2 to 1.69.0 and fixed CVE-2026-58055.

---
## 2026-07-28

### Change



### cos-129-19506-299-60

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.94](https://cos.googlesource.com/third_party/kernel/+/1028c7249687e9528c5a2ec2ac154416ad9d8c50 ) | v27.5.1 | v2.2.5 | [See List](https://storage.googleapis.com/cos-tools/19506.299.60/lakitu/gpu_driver_versions.textproto) |

### Fixed

Updated udev rule for protected\_stateful\_partition

### Fixed

Upgraded app-admin/fluent-bit to v4.2.7.

### Security

Fixed CVE-2026-29111 in sys-apps/systemd

### Security

Fixed CVE-2026-3644 in dev-lang/python

### Security

Fixed CVE-2026-40355 and CVE-2026-40356 in
app-crypt/mit-krb5.

### Security

Fixed CVE-2026-53381 in the Linux kernel.

### Security

Fixed CVE-2026-53385 in the Linux kernel.

### Security

Fixed CVE-2026-53388 in the Linux kernel.

### Security

Fixed CVE-2026-53391 in the Linux kernel.

### Security

Fixed CVE-2026-53392 in the Linux kernel.

### Security

Fixed CVE-2026-53393 in the Linux kernel.

### Security

Fixed CVE-2026-53394 in the Linux kernel.

### Security

Fixed CVE-2026-53397 in the Linux kernel.

### Security

Fixed CVE-2026-53398 in the Linux kernel.

### Security

Fixed CVE-2026-53400 in the Linux kernel.

### Security

Fixed CVE-2026-59995, CVE-2026-59996, CVE-2026-59997, CVE-2026-59999, CVE-2026-60000, CVE-2026-60001, and
CVE-2026-60002 in openssh.

### Security

Fixed CVE-2026-6019 in dev-lang/python

### Security

Fixed CVE-2026-63795 in the Linux kernel.

### Security

Fixed CVE-2026-63800 in the Linux kernel.

### Security

Fixed CVE-2026-63802 in the Linux kernel.

### Security

Fixed CVE-2026-63806 in the Linux kernel.

### Security

Fixed CVE-2026-63807 in the Linux kernel.

### Security

Fixed CVE-2026-63809 in the Linux kernel.

### Security

Fixed CVE-2026-63810 in the Linux kernel.

### Security

Fixed CVE-2026-63823 in the Linux kernel.

### Security

Fixed CVE-2026-63824 in the Linux kernel.

### Security

Fixed CVE-2026-63827 in the Linux kernel.

### Security

Fixed CVE-2026-63828 in the Linux kernel.

### Security

Fixed CVE-2026-63829 in the Linux kernel.

### Security

Fixed CVE-2026-63830 in the Linux kernel.

### Security

Fixed CVE-2026-63833 in the Linux kernel.

### Security

Fixed CVE-2026-64187 in the Linux kernel.

### Security

Fixed CVE-2026-64189 in the Linux kernel.

### Change



### cos-125-19216-532-42

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.94](https://cos.googlesource.com/third_party/kernel/+/9afaeb55aac96322f3e70cd0cf09eb12fcd168f1 ) | v27.5.1 | v2.1.9 | [See List](https://storage.googleapis.com/cos-tools/19216.532.42/lakitu/gpu_driver_versions.textproto) |

### Fixed

Fixed an important bug for xfs file system users.

### Fixed

Updated udev rule for protected\_stateful\_partition

### Security

Fixed CVE-2026-29111 in sys-apps/systemd

### Security

Fixed CVE-2026-3644 in dev-lang/python

### Security

Fixed CVE-2026-40355 and CVE-2026-40356 in
app-crypt/mit-krb5.

### Security

Fixed CVE-2026-53381 in the Linux kernel.

### Security

Fixed CVE-2026-53385 in the Linux kernel.

### Security

Fixed CVE-2026-53388 in the Linux kernel.

### Security

Fixed CVE-2026-53391 in the Linux kernel.

### Security

Fixed CVE-2026-53392 in the Linux kernel.

### Security

Fixed CVE-2026-53393 in the Linux kernel.

### Security

Fixed CVE-2026-53394 in the Linux kernel.

### Security

Fixed CVE-2026-53397 in the Linux kernel.

### Security

Fixed CVE-2026-53398 in the Linux kernel.

### Security

Fixed CVE-2026-53400 in the Linux kernel.

### Security

Fixed CVE-2026-59995, CVE-2026-59996, CVE-2026-59997, CVE-2026-59999, CVE-2026-60000, CVE-2026-60001, and
CVE-2026-60002 in openssh.

### Security

Fixed CVE-2026-6019 in dev-lang/python

### Security

Fixed CVE-2026-63795 in the Linux kernel.

### Security

Fixed CVE-2026-63800 in the Linux kernel.

### Security

Fixed CVE-2026-63802 in the Linux kernel.

### Security

Fixed CVE-2026-63806 in the Linux kernel.

### Security

Fixed CVE-2026-63807 in the Linux kernel.

### Security

Fixed CVE-2026-63809 in the Linux kernel.

### Security

Fixed CVE-2026-63810 in the Linux kernel.

### Security

Fixed CVE-2026-63823 in the Linux kernel.

### Security

Fixed CVE-2026-63824 in the Linux kernel.

### Security

Fixed CVE-2026-63827 in the Linux kernel.

### Security

Fixed CVE-2026-63828 in the Linux kernel.

### Security

Fixed CVE-2026-63829 in the Linux kernel.

### Security

Fixed CVE-2026-63830 in the Linux kernel.

### Security

Fixed CVE-2026-63833 in the Linux kernel.

### Security

Fixed CVE-2026-64187 in the Linux kernel.

### Security

Fixed CVE-2026-64189 in the Linux kernel.

### Change



### cos-117-18613-675-28

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.143](https://cos.googlesource.com/third_party/kernel/+/f4a21a19d7b0db90cb357d9082c589fbede7f6fd ) | v24.0.9 | v1.7.34 | [See List](https://storage.googleapis.com/cos-tools/18613.675.28/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded net-fs/cifs-utils to v7.7, Upgraded sys-libs/talloc to v2.4.4-r1.

### Security

Fixed CVE-2026-29111 in sys-apps/systemd

### Security

Fixed CVE-2026-40355 and CVE-2026-40356 in
app-crypt/mit-krb5.

### Security

Fixed CVE-2026-53381 in the Linux kernel.

### Security

Fixed CVE-2026-53385 in the Linux kernel.

### Security

Fixed CVE-2026-53388 in the Linux kernel.

### Security

Fixed CVE-2026-53391 in the Linux kernel.

### Security

Fixed CVE-2026-53397 in the Linux kernel.

### Security

Fixed CVE-2026-53398 in the Linux kernel.

### Security

Fixed CVE-2026-6019 in dev-lang/python

### Security

Fixed CVE-2026-63794 in the Linux kernel.

### Security

Fixed CVE-2026-63795 in the Linux kernel.

### Security

Fixed CVE-2026-63800 in the Linux kernel.

### Security

Fixed CVE-2026-63802 in the Linux kernel.

### Security

Fixed CVE-2026-63807 in the Linux kernel.

### Security

Fixed CVE-2026-63809 in the Linux kernel.

### Security

Fixed CVE-2026-63823 in the Linux kernel.

### Security

Fixed CVE-2026-63824 in the Linux kernel.

### Security

Fixed CVE-2026-63827 in the Linux kernel.

### Security

Fixed CVE-2026-63828 in the Linux kernel.

### Security

Fixed CVE-2026-63830 in the Linux kernel.

---
## 2026-07-20

### Change



### cos-117-18613-675-20

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.143](https://cos.googlesource.com/third_party/kernel/+/045443ea52af5948575258b1df0f85d66a77fd7a ) | v24.0.9 | v1.7.34 | [See List](https://storage.googleapis.com/cos-tools/18613.675.20/lakitu/gpu_driver_versions.textproto) |

### Fixed

Fixed a bug in the XFS file system where direct I/O writes could use
outdated block mappings during Copy-on-Write operations.

### Fixed

Upgraded net-misc/curl to 8.21.0.

### Security

Fixed CVE-2026-58013,CVE-2026-58014,CVE-2026-58015,CVE-2026-58016 in glib.

### Security

Fixed CVE-2025-13462 in dev-lang/python

### Security

Fixed CVE-2026-3644 in dev-lang/python

### Security

Fixed CVE-2026-4224 in dev-lang/python

### Security

Fixed CVE-2026-43010 in the Linux kernel.

### Security

Fixed CVE-2026-46135 in the Linux kernel.

### Security

Fixed CVE-2026-46331 in the Linux kernel.

### Security

Fixed CVE-2026-53163 in the Linux kernel.

### Security

Fixed CVE-2026-53167 in the Linux kernel.

### Security

Fixed CVE-2026-58469, CVE-2026-58471, CVE-2026-58472 in net-misc/wget.

### Security

Updated containerd to v1.7.34. This resolves CVE-2026-46680
and CVE-2026-53488.

### Change



### cos-121-18867-528-21

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.143](https://cos.googlesource.com/third_party/kernel/+/c4fcdba2d32933938b008b72e53252ddc6286367 ) | v27.5.1 | v2.0.10 | [See List](https://storage.googleapis.com/cos-tools/18867.528.21/lakitu/gpu_driver_versions.textproto) |

### Fixed

Updated containerd to v2.0.10. This resolves CVE-2026-46680.

### Fixed

Fixed a bug in the XFS file system where direct I/O writes could use
outdated block mappings during Copy-on-Write operations.

### Fixed

Upgraded net-misc/curl to 8.21.0.

### Security

Fixed CVE-2026-58013,CVE-2026-58014,CVE-2026-58015,CVE-2026-58016 in glib.

### Security

Fixed CVE-2026-23278 in the Linux kernel.

### Security

Fixed CVE-2026-43010 in the Linux kernel.

### Security

Fixed CVE-2026-46135 in the Linux kernel.

### Security

Fixed CVE-2026-46331 in the Linux kernel.

### Security

Fixed CVE-2026-53163 in the Linux kernel.

### Security

Fixed CVE-2026-53167 in the Linux kernel.

### Security

Fixed CVE-2026-58469, CVE-2026-58471, CVE-2026-58472 in net-misc/wget.

### Change



### cos-129-19506-299-36

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.94](https://cos.googlesource.com/third_party/kernel/+/2d3868d9c2a54dbfe692ca8ea26defa8889e6433 ) | v27.5.1 | v2.2.5 | [See List](https://storage.googleapis.com/cos-tools/19506.299.36/lakitu/gpu_driver_versions.textproto) |

### Fixed

Fixed a bug in the XFS file system where direct I/O writes could use
outdated block mappings during Copy-on-Write operations.

### Fixed

Upgraded net-misc/curl to 8.21.0.

### Security

Fixed CVE-2026-58013,CVE-2026-58014,CVE-2026-58015,CVE-2026-58016 in glib.

### Security

Fixed CVE-2026-43216 in the Linux kernel.

### Security

Fixed CVE-2026-58469, CVE-2026-58471, CVE-2026-58472 in net-misc/wget.

### Security

Updated containerd to v2.2.5. This resolves
CVE-2026-46680,CVE-2026-50195,CVE-2026-53492,CVE-2026-53488.

### Change



### cos-125-19216-532-25

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.94](https://cos.googlesource.com/third_party/kernel/+/2049bd2bd5fb77d15efcbc7409707051cd3205c8 ) | v27.5.1 | v2.1.9 | [See List](https://storage.googleapis.com/cos-tools/19216.532.25/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded net-misc/curl to 8.21.0.

### Security

Fixed
CVE-2026-58013,CVE-2026-58014,CVE-2026-58015,CVE-2026-58016 in glib.

### Security

Fixed CVE-2026-43010 in the Linux kernel.

### Security

Fixed CVE-2026-43216 in the Linux kernel.

### Security

Fixed CVE-2026-58469, CVE-2026-58471, CVE-2026-58472 in net-misc/wget.

### Security

Updated containerd to v2.1.9. This resolves CVE-2026-46680,CVE-2026-50195,
CVE-2026-53492,CVE-2026-53488.

---
## 2026-07-13

### Change



### cos-129-19506-299-20

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.94](https://cos.googlesource.com/third_party/kernel/+/bc1d3c4eb1b1c9af6d66b58a41aa4f5c4ffe0a57 ) | v27.5.1 | v2.2.3 | [See List](https://storage.googleapis.com/cos-tools/19506.299.20/lakitu/gpu_driver_versions.textproto) |

### Feature

Enabled CONFIG\_MEMORY\_FAILURE in the Linux kernel for ARM64. This should improve memory errors handling when running CUDA workloads.

### Fixed

Changed google-guest-agent's plugin installation path to /var/lib/google/guest-agent.

### Fixed

Upgraded app-admin/fluent-bit to v4.2.6.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.8.

### Security

Fixed CVE-2026-40225 in sys-apps/systemd.

### Security

Fixed CVE-2026-43010 in the Linux kernel.

### Security

Fixed CVE-2026-53167 in the Linux kernel.

### Security

Fixed CVE-2026-53341 in the Linux kernel.

### Security

Fixed KCTF-736b380 in the Linux kernel.

### Change



### cos-125-19216-532-14

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.94](https://cos.googlesource.com/third_party/kernel/+/847eb2fe7a011d36889f243da604899209354057 ) | v27.5.1 | v2.1.7 | [See List](https://storage.googleapis.com/cos-tools/19216.532.14/lakitu/gpu_driver_versions.textproto) |

### Feature

Enabled CONFIG\_MEMORY\_FAILURE in the Linux kernel for ARM64. This should improve memory errors handling when running CUDA workloads.

### Fixed

Changed google-guest-agent's plugin installation path to /var/lib/google/guest-agent.

### Security

Fixed CVE-2026-53341 in the Linux kernel.

### Security

Fixed KCTF-736b380 in the Linux kernel.

### Change



### cos-117-18613-675-11

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.143](https://cos.googlesource.com/third_party/kernel/+/1a837eaf8fd49bfc926b94a27eeff3d7a266a6cc ) | v24.0.9 | v1.7.31 | [See List](https://storage.googleapis.com/cos-tools/18613.675.11/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-40225 in sys-apps/systemd.

### Security

Fixed CVE-2026-53362 in the Linux kernel.

### Security

Fixed KCTF-7cb9a23 in the Linux kernel.

### Change



### cos-121-18867-528-10

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.143](https://cos.googlesource.com/third_party/kernel/+/98a225b277dfcfe3429160042cb7cb70cfefe3ca ) | v27.5.1 | v2.0.8 | [See List](https://storage.googleapis.com/cos-tools/18867.528.10/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-40225 in sys-apps/systemd.

### Security

Fixed CVE-2026-53362 in the Linux kernel.

---
## 2026-07-09

### Change



### cos-117-18613-675-7

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.143](https://cos.googlesource.com/third_party/kernel/+/5aec657e051de42c4e591b15fcf30c82947bd22a ) | v24.0.9 | v1.7.31 | [See List](https://storage.googleapis.com/cos-tools/18613.675.7/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded app-admin/oslogin to v20260626.00.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.8.

### Fixed

Upgraded dev-db/sqlite to v3.53.3.

### Fixed

Upgraded dev-libs/expat to v2.8.2.

### Fixed

Upgraded sys-apps/acl to v2.4.0.

### Security

Fixed CVE-2026-53359 in the Linux kernel.

### Security

Fixed KCTF-d82ba05 in the Linux kernel.

### Change



### cos-125-19216-532-9

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.94](https://cos.googlesource.com/third_party/kernel/+/5576e06b230afb3a4f89d660421d5400b443d9bc ) | v27.5.1 | v2.1.7 | [See List](https://storage.googleapis.com/cos-tools/19216.532.9/lakitu/gpu_driver_versions.textproto) |

### Fixed

Added support for NVIDIA GRID driver version 580.159.03.

### Security

Fixed CVE-2026-40225 in sys-apps/systemd.

### Security

Fixed CVE-2026-53167 in the Linux kernel.

### Security

Fixed CVE-2026-53359 in the Linux kernel.

### Security

Fixed KCTF-d82ba05 in the Linux kernel.

### Change



### cos-129-19506-299-8

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.94](https://cos.googlesource.com/third_party/kernel/+/528543b74575bd46e7fc7ccc61eabc1868789e84 ) | v27.5.1 | v2.2.3 | [See List](https://storage.googleapis.com/cos-tools/19506.299.8/lakitu/gpu_driver_versions.textproto) |

### Fixed

Added support for NVIDIA GRID driver version 580.159.03.

### Security

Fixed CVE-2026-53359 in the Linux kernel.

### Change



### cos-121-18867-528-7

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.143](https://cos.googlesource.com/third_party/kernel/+/973fc67ab8454c85a6f165680dbe1459a1520353 ) | v27.5.1 | v2.0.8 | [See List](https://storage.googleapis.com/cos-tools/18867.528.7/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-53359 in the Linux kernel.

### Security

Fixed KCTF-d82ba05 in the Linux kernel.

---
## 2026-07-06

### Change



### cos-125-19216-532-3

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.94](https://cos.googlesource.com/third_party/kernel/+/68df3c124b6c1b28325aae6b20030bd6d4e87f2c ) | v27.5.1 | v2.1.7 | [See List](https://storage.googleapis.com/cos-tools/19216.532.3/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded app-admin/oslogin to v20260626.00.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.8.

### Fixed

Upgraded dev-db/sqlite to v3.53.3.

### Fixed

Upgraded dev-libs/expat to v2.8.2.

### Fixed

Upgraded net-misc/socat to v1.8.1.3.

### Security

Fixed CVE-2026-35388 in net-misc/openssh.

### Security

Fixed CVE-2026-40226 in sys-apps/systemd.

### Security

Fixed CVE-2026-52921 in the Linux kernel.

### Security

Fixed CVE-2026-52927 in the Linux kernel.

### Security

Fixed CVE-2026-52930 in the Linux kernel.

### Security

Fixed CVE-2026-52942 in the Linux kernel.

### Security

Fixed CVE-2026-53033 in the Linux kernel.

### Security

Fixed CVE-2026-53122 in the Linux kernel.

### Security

Fixed CVE-2026-53131 in the Linux kernel.

### Security

Fixed CVE-2026-53134 in the Linux kernel.

### Security

Fixed CVE-2026-53154 in the Linux kernel.

### Security

Fixed CVE-2026-53156 in the Linux kernel.

### Security

Fixed CVE-2026-53168 in the Linux kernel.

### Security

Fixed CVE-2026-53180 in the Linux kernel.

### Security

Fixed CVE-2026-53181 in the Linux kernel.

### Security

Fixed CVE-2026-53184 in the Linux kernel.

### Security

Fixed CVE-2026-53185 in the Linux kernel.

### Security

Fixed CVE-2026-53189 in the Linux kernel.

### Security

Fixed CVE-2026-53191 in the Linux kernel.

### Security

Fixed CVE-2026-53199 in the Linux kernel.

### Security

Fixed CVE-2026-53207 in the Linux kernel.

### Security

Fixed CVE-2026-53212 in the Linux kernel.

### Security

Fixed CVE-2026-53214 in the Linux kernel.

### Security

Fixed CVE-2026-53218 in the Linux kernel.

### Security

Fixed CVE-2026-53219 in the Linux kernel.

### Security

Fixed CVE-2026-53220 in the Linux kernel.

### Security

Fixed CVE-2026-53223 in the Linux kernel.

### Security

Fixed CVE-2026-53229 in the Linux kernel.

### Security

Fixed CVE-2026-53230 in the Linux kernel.

### Security

Fixed CVE-2026-53232 in the Linux kernel.

### Security

Fixed CVE-2026-53233 in the Linux kernel.

### Security

Fixed CVE-2026-53236 in the Linux kernel.

### Security

Fixed CVE-2026-53239 in the Linux kernel.

### Security

Fixed CVE-2026-53249 in the Linux kernel.

### Security

Fixed CVE-2026-53264 in the Linux kernel.

### Security

Fixed CVE-2026-53265 in the Linux kernel.

### Security

Fixed CVE-2026-53266 in the Linux kernel.

### Security

Fixed CVE-2026-53267 in the Linux kernel.

### Security

Fixed CVE-2026-53268 in the Linux kernel.

### Security

Fixed CVE-2026-53269 in the Linux kernel.

### Security

Fixed CVE-2026-53270 in the Linux kernel.

### Security

Fixed CVE-2026-53275 in the Linux kernel.

### Change



### cos-129-19506-299-3

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.94](https://cos.googlesource.com/third_party/kernel/+/a9a6e2d52bec1f807503b02b401205a67f642d04 ) | v27.5.1 | v2.2.3 | [See List](https://storage.googleapis.com/cos-tools/19506.299.3/lakitu/gpu_driver_versions.textproto) |

### Change

Updated the Linux kernel to v6.12.94. It resolves CVE-2026-52908,CVE-2026-52910, CVE-2026-52912,CVE-2026-52920, CVE-2026-52921,CVE-2026-52923, CVE-2026-52925,CVE-2026-52927,CVE-2026-52928,CVE-2026-52930, CVE-2026-52933,CVE-2026-52936, CVE-2026-52942,CVE-2026-52943, CVE-2026-52946,CVE-2026-52967, CVE-2026-52969,CVE-2026-52970, CVE-2026-52972,CVE-2026-52974, CVE-2026-52977,CVE-2026-52980, CVE-2026-52981,CVE-2026-52984, CVE-2026-52986,CVE-2026-52989, CVE-2026-52990,CVE-2026-52998, CVE-2026-52999,CVE-2026-53001, CVE-2026-53002,CVE-2026-53003, CVE-2026-53006,CVE-2026-53012, CVE-2026-53013,CVE-2026-53014, CVE-2026-53021,CVE-2026-53023, CVE-2026-53031,CVE-2026-53032, CVE-2026-53033,CVE-2026-53034, CVE-2026-53035,CVE-2026-53036, CVE-2026-53038,CVE-2026-53050, CVE-2026-53053,CVE-2026-53060, CVE-2026-53061,CVE-2026-53062, CVE-2026-53063,CVE-2026-53064, CVE-2026-53069,CVE-2026-53074, CVE-2026-53075,CVE-2026-53076, CVE-2026-53080,CVE-2026-53081, CVE-2026-53083,CVE-2026-53084, CVE-2026-53085,CVE-2026-53094, CVE-2026-53096,CVE-2026-53111, CVE-2026-53115,CVE-2026-53120, CVE-2026-53122,CVE-2026-53123, CVE-2026-53126,CVE-2026-53129, CVE-2026-53132.

### Change

Updated the Linux kernel to v6.12.94. It resolves CVE-2026-52908,CVE-2026-52910, CVE-2026-52912,CVE-2026-52920, CVE-2026-52921,CVE-2026-52923, CVE-2026-52925,CVE-2026-52927, CVE-2026-52928,CVE-2026-52930, CVE-2026-52933,CVE-2026-52936, CVE-2026-52942,CVE-2026-52943, CVE-2026-52945,CVE-2026-52946, CVE-2026-52967,CVE-2026-52969, CVE-2026-52970,CVE-2026-52972, CVE-2026-52974,CVE-2026-52977, CVE-2026-52980,CVE-2026-52981, CVE-2026-52984,CVE-2026-52986, CVE-2026-52989,CVE-2026-52990, CVE-2026-52998,CVE-2026-52999, CVE-2026-53001,CVE-2026-53002, CVE-2026-53003,CVE-2026-53006, CVE-2026-53012,CVE-2026-53013, CVE-2026-53014,CVE-2026-53021, CVE-2026-53023,CVE-2026-53031, CVE-2026-53032,CVE-2026-53033, CVE-2026-53034,CVE-2026-53035, CVE-2026-53036,CVE-2026-53038, CVE-2026-53050,CVE-2026-53053, CVE-2026-53060,CVE-2026-53061, CVE-2026-53062,CVE-2026-53063, CVE-2026-53064,CVE-2026-53069, CVE-2026-53074,CVE-2026-53075, CVE-2026-53076,CVE-2026-53080, CVE-2026-53081,CVE-2026-53083, CVE-2026-53084,CVE-2026-53085, CVE-2026-53094,CVE-2026-53096, CVE-2026-53111,CVE-2026-53115, CVE-2026-53120,CVE-2026-53122, CVE-2026-53123,CVE-2026-53126, CVE-2026-53129,CVE-2026-53132.

### Fixed

Upgraded app-admin/oslogin to v20260626.00.

### Fixed

Upgraded dev-db/sqlite to v3.53.3.

### Fixed

Upgraded dev-libs/expat to v2.8.2.

### Fixed

Upgraded net-misc/socat to v1.8.1.3.

### Fixed

Upgraded sys-apps/acl to v2.4.0.

### Security

Fixed CVE-2026-35388 in net-misc/openssh.

### Security

Fixed CVE-2026-40226 in sys-apps/systemd.

### Security

Fixed CVE-2026-53122 in the Linux kernel.

### Security

Fixed CVE-2026-53131 in the Linux kernel.

### Security

Fixed CVE-2026-53134 in the Linux kernel.

### Security

Fixed CVE-2026-53154 in the Linux kernel.

### Security

Fixed CVE-2026-53156 in the Linux kernel.

### Security

Fixed CVE-2026-53168 in the Linux kernel.

### Security

Fixed CVE-2026-53180 in the Linux kernel.

### Security

Fixed CVE-2026-53181 in the Linux kernel.

### Security

Fixed CVE-2026-53184 in the Linux kernel.

### Security

Fixed CVE-2026-53185 in the Linux kernel.

### Security

Fixed CVE-2026-53189 in the Linux kernel.

### Security

Fixed CVE-2026-53191 in the Linux kernel.

### Security

Fixed CVE-2026-53199 in the Linux kernel.

### Security

Fixed CVE-2026-53212 in the Linux kernel.

### Security

Fixed CVE-2026-53214 in the Linux kernel.

### Security

Fixed CVE-2026-53218 in the Linux kernel.

### Security

Fixed CVE-2026-53219 in the Linux kernel.

### Security

Fixed CVE-2026-53220 in the Linux kernel.

### Security

Fixed CVE-2026-53223 in the Linux kernel.

### Security

Fixed CVE-2026-53229 in the Linux kernel.

### Security

Fixed CVE-2026-53230 in the Linux kernel.

### Security

Fixed CVE-2026-53232 in the Linux kernel.

### Security

Fixed CVE-2026-53235 in the Linux kernel.

### Security

Fixed CVE-2026-53236 in the Linux kernel.

### Security

Fixed CVE-2026-53239 in the Linux kernel.

### Security

Fixed CVE-2026-53249 in the Linux kernel.

### Security

Fixed CVE-2026-53261 in the Linux kernel.

### Security

Fixed CVE-2026-53264 in the Linux kernel.

### Security

Fixed CVE-2026-53265 in the Linux kernel.

### Security

Fixed CVE-2026-53266 in the Linux kernel.

### Security

Fixed CVE-2026-53267 in the Linux kernel.

### Security

Fixed CVE-2026-53268 in the Linux kernel.

### Security

Fixed CVE-2026-53269 in the Linux kernel.

### Security

Fixed CVE-2026-53270 in the Linux kernel.

### Security

Fixed CVE-2026-53275 in the Linux kernel.

### Change



### cos-121-18867-528-3

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.143](https://cos.googlesource.com/third_party/kernel/+/3a060df9faaaa8e9287e2cd1687a14f35fd7b44a ) | v27.5.1 | v2.0.8 | [See List](https://storage.googleapis.com/cos-tools/18867.528.3/lakitu/gpu_driver_versions.textproto) |

### Change

Upgraded net-misc/rsync to v3.4.4.

### Change

Upgraded the Linux kernel to v6.6.143. Is resolves CVE-2026-52908,CVE-2026-52910, CVE-2026-52912,CVE-2026-52920, CVE-2026-52921,CVE-2026-52923, CVE-2026-52925,CVE-2026-52927, CVE-2026-52928,CVE-2026-52930, CVE-2026-52933,CVE-2026-52936, CVE-2026-52942,CVE-2026-52943, CVE-2026-52945,CVE-2026-52946, CVE-2026-52967,CVE-2026-52969, CVE-2026-52970,CVE-2026-52972, CVE-2026-52974,CVE-2026-52975, CVE-2026-52977,CVE-2026-52981, CVE-2026-52984,CVE-2026-52986, CVE-2026-52989,CVE-2026-52998, CVE-2026-52999,CVE-2026-53001, CVE-2026-53002,CVE-2026-53003, CVE-2026-53006,CVE-2026-53012, CVE-2026-53013,CVE-2026-53021, CVE-2026-53032,CVE-2026-53033, CVE-2026-53034,CVE-2026-53035, CVE-2026-53036,CVE-2026-53050, CVE-2026-53060,CVE-2026-53061, CVE-2026-53062,CVE-2026-53063, CVE-2026-53064,CVE-2026-53069, CVE-2026-53074,CVE-2026-53075, CVE-2026-53076,CVE-2026-53080, CVE-2026-53083,CVE-2026-53094, CVE-2026-53096,CVE-2026-53111, CVE-2026-53126.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.8.

### Fixed

Upgraded dev-db/sqlite to v3.53.3.

### Fixed

Upgraded dev-libs/expat to v2.8.2.

### Fixed

Upgraded net-libs/libtirpc to v1.3.7-r2.

### Fixed

Upgraded net-misc/socat to v1.8.1.3.

### Fixed

Upgraded sys-apps/acl to v2.4.0.

### Security

Fixed CVE-2026-31419 in the Linux kernel.

### Security

Fixed CVE-2026-35388 in net-misc/openssh.

### Security

Fixed CVE-2026-40226 in sys-apps/systemd.

### Security

Fixed CVE-2026-52936 in the Linux kernel.

### Security

Fixed CVE-2026-53033 in the Linux kernel.

### Security

Fixed CVE-2026-53131 in the Linux kernel.

### Security

Fixed CVE-2026-53134 in the Linux kernel.

### Security

Fixed CVE-2026-53154 in the Linux kernel.

### Security

Fixed CVE-2026-53168 in the Linux kernel.

### Security

Fixed CVE-2026-53181 in the Linux kernel.

### Security

Fixed CVE-2026-53184 in the Linux kernel.

### Security

Fixed CVE-2026-53185 in the Linux kernel.

### Security

Fixed CVE-2026-53189 in the Linux kernel.

### Security

Fixed CVE-2026-53199 in the Linux kernel.

### Security

Fixed CVE-2026-53212 in the Linux kernel.

### Security

Fixed CVE-2026-53218 in the Linux kernel.

### Security

Fixed CVE-2026-53219 in the Linux kernel.

### Security

Fixed CVE-2026-53223 in the Linux kernel.

### Security

Fixed CVE-2026-53230 in the Linux kernel.

### Security

Fixed CVE-2026-53232 in the Linux kernel.

### Security

Fixed CVE-2026-53236 in the Linux kernel.

### Security

Fixed CVE-2026-53239 in the Linux kernel.

### Security

Fixed CVE-2026-53249 in the Linux kernel.

### Security

Fixed CVE-2026-53264 in the Linux kernel.

### Security

Fixed CVE-2026-53266 in the Linux kernel.

### Security

Fixed CVE-2026-53267 in the Linux kernel.

### Security

Fixed CVE-2026-53268 in the Linux kernel.

### Security

Fixed CVE-2026-53269 in the Linux kernel.

### Security

Fixed CVE-2026-53270 in the Linux kernel.

### Security

Fixed CVE-2026-53275 in the Linux kernel.

### Change



### cos-117-18613-675-2

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.143](https://cos.googlesource.com/third_party/kernel/+/5fdd1e8b9c34a017086bbcb058f5532b3c0298d9 ) | v24.0.9 | v1.7.31 | [See List](https://storage.googleapis.com/cos-tools/18613.675.2/lakitu/gpu_driver_versions.textproto) |

### Change

Upgraded net-misc/rsync to v3.4.4.

### Change

Upgraded the Linux kernel to v6.6.143. It resolves CVE-2026-52908,CVE-2026-52910, CVE-2026-52912,CVE-2026-52920, CVE-2026-52921,CVE-2026-52923, CVE-2026-52925,CVE-2026-52927, CVE-2026-52928,CVE-2026-52930, CVE-2026-52933,CVE-2026-52936, CVE-2026-52942,CVE-2026-52943, CVE-2026-52945,CVE-2026-52946, CVE-2026-52967,CVE-2026-52969, CVE-2026-52970,CVE-2026-52972, CVE-2026-52974,CVE-2026-52975, CVE-2026-52977,CVE-2026-52981, CVE-2026-52984,CVE-2026-52986, CVE-2026-52989,CVE-2026-52998, CVE-2026-52999,CVE-2026-53001, CVE-2026-53002,CVE-2026-53003, CVE-2026-53006,CVE-2026-53012, CVE-2026-53013,CVE-2026-53021, CVE-2026-53032,CVE-2026-53033, CVE-2026-53034,CVE-2026-53035, CVE-2026-53036,CVE-2026-53050, CVE-2026-53060,CVE-2026-53061, CVE-2026-53062,CVE-2026-53063, CVE-2026-53064,CVE-2026-53069, CVE-2026-53074,CVE-2026-53075, CVE-2026-53076,CVE-2026-53080, CVE-2026-53083,CVE-2026-53094, CVE-2026-53096,CVE-2026-53111, CVE-2026-53126.

### Fixed

Upgraded app-shells/dash to v0.5.13.4-r2.

### Fixed

Upgraded net-fs/cifs-utils to v7.6, Upgraded sys-libs/talloc to v2.4.4-r1.

### Fixed

Upgraded net-misc/socat to v1.8.1.3.

### Security

Fixed CVE-2026-35388 in net-misc/openssh.

### Security

Fixed CVE-2026-40226 in sys-apps/systemd.

### Security

Fixed CVE-2026-52930 in the Linux kernel.

### Security

Fixed CVE-2026-53033 in the Linux kernel.

### Security

Fixed CVE-2026-53131 in the Linux kernel.

### Security

Fixed CVE-2026-53134 in the Linux kernel.

### Security

Fixed CVE-2026-53154 in the Linux kernel.

### Security

Fixed CVE-2026-53168 in the Linux kernel.

### Security

Fixed CVE-2026-53181 in the Linux kernel.

### Security

Fixed CVE-2026-53184 in the Linux kernel.

### Security

Fixed CVE-2026-53185 in the Linux kernel.

### Security

Fixed CVE-2026-53189 in the Linux kernel.

### Security

Fixed CVE-2026-53199 in the Linux kernel.

### Security

Fixed CVE-2026-53212 in the Linux kernel.

### Security

Fixed CVE-2026-53218 in the Linux kernel.

### Security

Fixed CVE-2026-53219 in the Linux kernel.

### Security

Fixed CVE-2026-53223 in the Linux kernel.

### Security

Fixed CVE-2026-53230 in the Linux kernel.

### Security

Fixed CVE-2026-53232 in the Linux kernel.

### Security

Fixed CVE-2026-53236 in the Linux kernel.

### Security

Fixed CVE-2026-53249 in the Linux kernel.

### Security

Fixed CVE-2026-53264 in the Linux kernel.

### Security

Fixed CVE-2026-53265 in the Linux kernel.

### Security

Fixed CVE-2026-53266 in the Linux kernel.

### Security

Fixed CVE-2026-53267 in the Linux kernel.

### Security

Fixed CVE-2026-53268 in the Linux kernel.

### Security

Fixed CVE-2026-53269 in the Linux kernel.

### Security

Fixed CVE-2026-53270 in the Linux kernel.

### Security

Fixed CVE-2026-53275 in the Linux kernel.

---
## 2026-06-29

### Change



### cos-129-19506-224-80

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.90](https://cos.googlesource.com/third_party/kernel/+/ebd6b5eac866f903f1cc7586ae6291004984e702 ) | v27.5.1 | v2.2.3 | [See List](https://storage.googleapis.com/cos-tools/19506.224.80/lakitu/gpu_driver_versions.textproto) |

### Change



### cos-dev-133-19907-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.36](https://cos.googlesource.com/third_party/kernel/+/3b8b0b32fb46c4ac9a0174e54d556700fcf584c7 ) | v29.4.3 | v2.2.3 | [See List](https://storage.googleapis.com/cos-tools/19907.0.0/lakitu/gpu_driver_versions.textproto) |

### Change

Updated cloud-provider-gcp to v35.0.8, docker-credential-gcr to v2.1.32, docker-credential-helpers to v0.9.7, nvidia-container-toolkit to v1.17.9, isa-l to v2.31.1, oauthlib to v3.0.2, apparmor-profiles to v3.1.7, apparmor to v3.1.7, ek-cpu-balloon to v1.2.3, libapparmor to v3.1.7.

### Change

Updated app-arch/gzip to v1.14\_p20260502, app-arch/xz-utils to v5.4.7, app-arch/zstd to v1.5.7, app-crypt/mit-krb5 to v1.22.2, app-editors/vim and app-editors/vim-core to v9.1.2148, dev-libs/libaio to v0.3.113-r2, dev-libs/xxhash to v0.8.3, dev-python/PySocks to v1.6.8, dev-python/cryptography to v39.0.2, dev-python/markupsafe to v2.1.5, dev-python/pyrsistent to v0.14.11, dev-python/python-magic to v0.4.27, dev-python/pyyaml to v6.0.3, dev-python/rfc3339-validator to v0.1.4-r1, net-misc/rsync to v3.4.4, sys-apps/mawk to v1.3.4\_p20260302, sys-libs/libxcrypt to v4.4.38, sys-libs/talloc to v2.4.4, sys-fs/lvm2 to v2.03.39, sys-libs/binutils-libs to v2.46.1.

### Change

Updated gzip to v1.14\_p20260502, xz-utils to v5.4.7, zstd to v1.5.7, mit-krb5 to v1.22.2, vim to v9.1.2148, vim-core to v9.1.2148, python-exec-conf to v2.4.10, libaio to v0.3.113, xxhash to v0.8.3, PySocks to v1.6.8, cryptography to v39.0.2, markupsafe to v2.1.5, pyrsistent to v0.14.11, python-magic to v0.4.27, pyyaml to v6.0.3, rfc3339-validator to v0.1.4, iptables to v1.8.13, mawk to v1.3.4\_p20260302, lvm2 to v2.03.39, binutils-libs to v2.46.1, libxcrypt to v4.4.38, talloc to v2.4.4.

### Change

Updated app-containers/cloud-provider-gcp to v35.0.8, app-containers/docker-credential-gcr to v2.1.32, app-containers/nvidia-container-toolkit to v1.17.9, dev-libs/isa-l to v2.31.1, dev-python/oauthlib to v3.0.2, net-fs/nfs-utils to v2.6.4, sec-policy/apparmor-profiles, sys-apps/apparmor, and sys-libs/libapparmor to v3.1.7.

### Change

Updated libtraceevent to v1.7.3, libtracefs to v1.6.4, conntrack-tools to v1.4.9, fuse to v2.9.9, fuse-common to v3.10.5.

### Change

Updated dev-libs/libtraceevent to v1.7.3, dev-libs/libtracefs to v1.6.4, net-firewall/conntrack-tools to v1.4.9, sys-fs/fuse to v2.9.9, sys-fs/fuse-common to v3.10.5.

### Change

Updated sys-apps/casfs to v0.1.14.

### Change

Updated sys-apps/casfs to v0.1.14.

### Feature

Added cos-dkms support for vast client
drivers v4.5.7.

### Change

Updated the Linux kernel to v6.18.36.

### Feature

Support nvidia-fs for COS GPU installer

### Feature

Added support for loading the ublk kernel module.

### Fixed

Upgraded app-admin/sosreport to v4.11.2.

### Fixed

Upgraded app-admin/sosreport to v4.11.2.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.8.

### Fixed

Upgraded app-shells/dash to v0.5.13.4-r2.

### Fixed

Upgraded app-emulation/cloud-init to v26.1.

### Fixed

Upgraded dev-libs/expat to v2.8.1.

### Fixed

Upgraded net-misc/curl to v8.20.0-r1.

### Fixed

Upgraded app-shells/dash to v0.5.13.4-r2.

### Fixed

Upgraded net-misc/rsync to v3.4.4.

### Fixed

Upgraded sys-apps/gentoo-functions to v1.7.7.

### Fixed

Upgraded chromeos-base/google-breakpad to v2026.06.22.165940-r278.

### Security

Fixed CVE-2026-11822, CVE-2026-11824 in dev-db/sqlite.

### Fixed

Upgraded net-misc/curl to v8.20.0-r1.

### Security

Fixed CVE-2026-43116 in the Linux kernel.

### Security

Fixed CVE-2026-40226 in sys-apps/systemd.

### Security

Fixed CVE-2026-45850 in the Linux kernel.

### Security

Fixed CVE-2026-5928 in sys-libs/glibc.

### Security

Fixed CVE-2026-52908 in the Linux kernel.

### Security

Fixed CVE-2026-6238 in sys-libs/glibc.

### Security

Fixed CVE-2026-52910 in the Linux kernel.

### Security

Fixed CVE-2026-7210 in dev-lang/python.

### Security

Fixed CVE-2026-52912 in the Linux kernel.

### Security

Upgraded dev-libs/openssl to v3.5.7 to fix CVE-2026-9076,
CVE-2026-34183,CVE-2026-45445,CVE-2026-42764,CVE-2026-7383,CVE-2026-45447,
CVE-2026-34182,CVE-2026-34181,CVE-2026-34180.

### Security

Fixed CVE-2026-52920 in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: kernel.threads-max: 63459 -> 63460
* Changed: net.ipv4.udp\_mem: 187989 250654 375978 -> 187989 250655 375978
* Changed: user.max\_cgroup\_namespaces: 31729 -> 31730
* Changed: user.max\_ipc\_namespaces: 31729 -> 31730
* Changed: user.max\_mnt\_namespaces: 31729 -> 31730
* Changed: user.max\_net\_namespaces: 31729 -> 31730
* Changed: user.max\_pid\_namespaces: 31729 -> 31730
* Changed: user.max\_time\_namespaces: 31729 -> 31730
* Changed: user.max\_user\_namespaces: 31729 -> 31730
* Changed: user.max\_uts\_namespaces: 31729 -> 31730

### Security

Fixed CVE-2026-52921 in the Linux kernel.

### Security

Fixed CVE-2026-52923 in the Linux kernel.

### Security

Fixed CVE-2026-52925 in the Linux kernel.

### Security

Fixed CVE-2026-52927 in the Linux kernel.

### Security

Fixed CVE-2026-52930 in the Linux kernel.

### Security

Fixed CVE-2026-52936 in the Linux kernel.

### Security

Fixed CVE-2026-52942 in the Linux kernel.

### Security

Fixed CVE-2026-52943 in the Linux kernel.

### Security

Fixed CVE-2026-52969 in the Linux kernel.

### Security

Fixed CVE-2026-52970 in the Linux kernel.

### Security

Fixed CVE-2026-52974 in the Linux kernel.

### Security

Fixed CVE-2026-52977 in the Linux kernel.

### Security

Fixed CVE-2026-52980 in the Linux kernel.

### Security

Fixed CVE-2026-52981 in the Linux kernel.

### Security

Fixed CVE-2026-52984 in the Linux kernel.

### Security

Fixed CVE-2026-52986 in the Linux kernel.

### Security

Fixed CVE-2026-52989 in the Linux kernel.

### Security

Fixed CVE-2026-52990 in the Linux kernel.

### Security

Fixed CVE-2026-52998 in the Linux kernel.

### Security

Fixed CVE-2026-52999 in the Linux kernel.

### Security

Fixed CVE-2026-53001 in the Linux kernel.

### Security

Fixed CVE-2026-53002 in the Linux kernel.

### Security

Fixed CVE-2026-53003 in the Linux kernel.

### Security

Fixed CVE-2026-53006 in the Linux kernel.

### Security

Fixed CVE-2026-53012 in the Linux kernel.

### Security

Fixed CVE-2026-53013 in the Linux kernel.

### Security

Fixed CVE-2026-53014 in the Linux kernel.

### Security

Fixed CVE-2026-53021 in the Linux kernel.

### Security

Fixed CVE-2026-53023 in the Linux kernel.

### Security

Fixed CVE-2026-53031 in the Linux kernel.

### Security

Fixed CVE-2026-53032 in the Linux kernel.

### Security

Fixed CVE-2026-53034 in the Linux kernel.

### Security

Fixed CVE-2026-53035 in the Linux kernel.

### Security

Fixed CVE-2026-53036 in the Linux kernel.

### Security

Fixed CVE-2026-53050 in the Linux kernel.

### Security

Fixed CVE-2026-53060 in the Linux kernel.

### Security

Fixed CVE-2026-53062 in the Linux kernel.

### Security

Fixed CVE-2026-53063 in the Linux kernel.

### Security

Fixed CVE-2026-53064 in the Linux kernel.

### Security

Fixed CVE-2026-53069 in the Linux kernel.

### Security

Fixed CVE-2026-53074 in the Linux kernel.

### Security

Fixed CVE-2026-53075 in the Linux kernel.

### Security

Fixed CVE-2026-53076 in the Linux kernel.

### Security

Fixed CVE-2026-53080 in the Linux kernel.

### Security

Fixed CVE-2026-53083 in the Linux kernel.

### Security

Fixed CVE-2026-53085 in the Linux kernel.

### Security

Fixed CVE-2026-53094 in the Linux kernel.

### Security

Fixed CVE-2026-53096 in the Linux kernel.

### Security

Fixed CVE-2026-53111 in the Linux kernel.

### Security

Fixed CVE-2026-53115 in the Linux kernel.

### Security

Fixed CVE-2026-53120 in the Linux kernel.

### Security

Fixed CVE-2026-53123 in the Linux kernel.

### Security

Fixed CVE-2026-53126 in the Linux kernel.

### Security

Fixed CVE-2026-53129 in the Linux kernel.

### Security

Fixed CVE-2026-7210 in dev-lang/python.

### Security

Upgraded dev-libs/openssl to v3.5.7 to fix CVE-2026-45447,
CVE-2026-45445,CVE-2026-34183,CVE-2026-42764,CVE-2026-7383,CVE-2026-34180,
CVE-2026-34182,CVE-2026-34181,CVE-2026-9076.

### Change



### cos-125-19216-395-138

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.85](https://cos.googlesource.com/third_party/kernel/+/97bb848ad07a5d645a2ca2193f223dbb01908690 ) | v27.5.1 | v2.1.7 | [See List](https://storage.googleapis.com/cos-tools/19216.395.138/lakitu/gpu_driver_versions.textproto) |

### Change

Updated app-containers/docker-credential-gcr to v2.1.32, app-containers/docker-credential-helpers to v0.9.7, app-containers/nvidia-container-toolkit to v1.17.9, dev-libs/isa-l to v2.31.1, dev-python/oauthlib to v3.0.2, net-fs/nfs-utils to v2.6.4, sec-policy/apparmor-profiles to v3.1.7, sys-apps/apparmor to v3.1.7, sys-libs/libapparmor to v3.1.7.

### Change

Updated app-editors/vim to v9.1.2148, app-editors/vim-core to v9.1.2148, dev-libs/libtraceevent to v1.7.3, dev-libs/libtracefs to v1.6.4, net-firewall/conntrack-tools to v1.4.9, sys-fs/fuse to v2.9.9, sys-fs/fuse-common to v3.10.5.

### Change

Updated gzip to v1.14\_p20260502, xz-utils to v5.4.7, zstd to v1.5.7, python-exec-conf to v2.4.10, expat to v2.8.1, json-c to v0.16.20220414, libaio to v0.3.113, xxhash to v0.8.3, PySocks to v1.6.8, cryptography to v39.0.2, markupsafe to v2.1.5, pyrsistent to v0.14.11, python-magic to v0.4.27, pyyaml to v6.0.3, rfc3339-validator to v0.1.4, urllib3 to v1.26.20, c-ares to v1.34.6, iptables to v1.8.13, gentoo-functions to v1.7.7, mawk to v1.3.4\_p20260302, lvm2 to v2.03.39, binutils-libs to v2.46.1, libxcrypt to v4.4.38, talloc to v2.4.4.

### Feature

Added cos-dkms support for vast client
drivers v4.5.7.

### Feature

Support nvidia-fs for COS GPU installer

### Fixed

Upgraded app-admin/logrotate to v3.22.0-r1.

### Fixed

Upgraded app-admin/sosreport to v4.11.2.

### Fixed

Upgraded app-shells/dash to v0.5.13.4-r2.

### Fixed

Upgraded dev-db/sqlite to v3.53.1.

### Fixed

Upgraded net-misc/curl to v8.20.0-r1.

### Fixed

Upgraded net-misc/rsync to v3.4.4.

### Fixed

Upgraded sys-apps/gentoo-functions to v1.7.6.

### Fixed

Upgraded sys-apps/less to v704.

### Security

Fixed CVE-2026-11822, CVE-2026-11824 in dev-db/sqlite.

### Security

Fixed CVE-2026-43116 in the Linux kernel.

### Security

Fixed CVE-2026-45850 in the Linux kernel.

### Security

Fixed CVE-2026-52908 in the Linux kernel.

### Security

Fixed CVE-2026-52910 in the Linux kernel.

### Security

Fixed CVE-2026-52912 in the Linux kernel.

### Security

Fixed CVE-2026-52920 in the Linux kernel.

### Security

Fixed CVE-2026-52923 in the Linux kernel.

### Security

Fixed CVE-2026-52925 in the Linux kernel.

### Security

Fixed CVE-2026-52928 in the Linux kernel.

### Security

Fixed CVE-2026-52933 in the Linux kernel.

### Security

Fixed CVE-2026-52936 in the Linux kernel.

### Security

Fixed CVE-2026-52943 in the Linux kernel.

### Security

Fixed CVE-2026-52969 in the Linux kernel.

### Security

Fixed CVE-2026-52970 in the Linux kernel.

### Security

Fixed CVE-2026-52974 in the Linux kernel.

### Security

Fixed CVE-2026-52977 in the Linux kernel.

### Security

Fixed CVE-2026-52980 in the Linux kernel.

### Security

Fixed CVE-2026-52981 in the Linux kernel.

### Security

Fixed CVE-2026-52984 in the Linux kernel.

### Security

Fixed CVE-2026-52986 in the Linux kernel.

### Security

Fixed CVE-2026-52989 in the Linux kernel.

### Security

Fixed CVE-2026-52990 in the Linux kernel.

### Security

Fixed CVE-2026-52998 in the Linux kernel.

### Security

Fixed CVE-2026-52999 in the Linux kernel.

### Security

Fixed CVE-2026-53001 in the Linux kernel.

### Security

Fixed CVE-2026-53002 in the Linux kernel.

### Security

Fixed CVE-2026-53003 in the Linux kernel.

### Security

Fixed CVE-2026-53006 in the Linux kernel.

### Security

Fixed CVE-2026-53012 in the Linux kernel.

### Security

Fixed CVE-2026-53013 in the Linux kernel.

### Security

Fixed CVE-2026-53014 in the Linux kernel.

### Security

Fixed CVE-2026-53021 in the Linux kernel.

### Security

Fixed CVE-2026-53023 in the Linux kernel.

### Security

Fixed CVE-2026-53031 in the Linux kernel.

### Security

Fixed CVE-2026-53032 in the Linux kernel.

### Security

Fixed CVE-2026-53034 in the Linux kernel.

### Security

Fixed CVE-2026-53035 in the Linux kernel.

### Security

Fixed CVE-2026-53036 in the Linux kernel.

### Security

Fixed CVE-2026-53050 in the Linux kernel.

### Security

Fixed CVE-2026-53060 in the Linux kernel.

### Security

Fixed CVE-2026-53062 in the Linux kernel.

### Security

Fixed CVE-2026-53063 in the Linux kernel.

### Security

Fixed CVE-2026-53064 in the Linux kernel.

### Security

Fixed CVE-2026-53069 in the Linux kernel.

### Security

Fixed CVE-2026-53074 in the Linux kernel.

### Security

Fixed CVE-2026-53075 in the Linux kernel.

### Security

Fixed CVE-2026-53076 in the Linux kernel.

### Security

Fixed CVE-2026-53080 in the Linux kernel.

### Security

Fixed CVE-2026-53083 in the Linux kernel.

### Security

Fixed CVE-2026-53085 in the Linux kernel.

### Security

Fixed CVE-2026-53094 in the Linux kernel.

### Security

Fixed CVE-2026-53096 in the Linux kernel.

### Security

Fixed CVE-2026-53111 in the Linux kernel.

### Security

Fixed CVE-2026-53115 in the Linux kernel.

### Security

Fixed CVE-2026-53120 in the Linux kernel.

### Security

Fixed CVE-2026-53123 in the Linux kernel.

### Security

Fixed CVE-2026-53126 in the Linux kernel.

### Security

Fixed CVE-2026-53129 in the Linux kernel.

### Security

Fixed CVE-2026-7210 in dev-lang/python.

### Security

Upgraded dev-libs/openssl to v3.5.7 to fix CVE-2026-45445,
CVE-2026-34180,CVE-2026-9076,CVE-2026-34181,CVE-2026-42764,CVE-2026-34183,
CVE-2026-34182,CVE-2026-45447,CVE-2026-7383.

### Change



### cos-121-18867-381-201

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.137](https://cos.googlesource.com/third_party/kernel/+/4a8a5b51fdf34070ff4e32703516ae6e2dbb3a1e ) | v27.5.1 | v2.0.8 | [See List](https://storage.googleapis.com/cos-tools/18867.381.201/lakitu/gpu_driver_versions.textproto) |

### Change

Updated app-containers/docker-credential-gcr to v2.1.32, app-containers/docker-credential-helpers to v0.9.7, app-containers/nvidia-container-toolkit to v1.17.9, dev-libs/isa-l to v2.31.1, dev-python/oauthlib to v3.0.2, net-fs/nfs-utils to v2.6.4, sec-policy/apparmor-profiles to v3.1.7, sys-apps/apparmor to v3.1.7, sys-libs/libapparmor to v3.1.7.

### Change

Updated app-editors/vim to v9.1.2148, app-editors/vim-core to v9.1.2148, dev-libs/libtraceevent to v1.7.3, dev-libs/libtracefs to v1.6.4, net-firewall/conntrack-tools to v1.4.9, sys-fs/fuse to v2.9.9, sys-fs/fuse-common to v3.10.5.

### Change

Updated gzip to v1.14\_p20260502, xz-utils to v5.4.7, zstd to v1.5.7, python-exec-conf to v2.4.10, expat to v2.8.1, json-c to v0.16.20220414, libaio to v0.3.113, xxhash to v0.8.3, PySocks to v1.6.8, cryptography to v39.0.2, markupsafe to v2.1.5, pyrsistent to v0.14.11, python-magic to v0.4.27, pyyaml to v6.0.3, rfc3339-validator to v0.1.4, urllib3 to v1.26.20, c-ares to v1.34.6, iptables to v1.8.13, gentoo-functions to v1.7.7, mawk to v1.3.4\_p20260302, lvm2 to v2.03.39, binutils-libs to v2.46.1, libxcrypt to v4.4.38, talloc to v2.4.4, procps to v4.0.6.

### Fixed

Upgraded app-admin/logrotate to v3.22.0-r1.

### Fixed

Upgraded app-admin/sosreport to v4.11.2.

### Fixed

Upgraded app-shells/dash to v0.5.13.4-r2.

### Fixed

Upgraded dev-db/sqlite to v3.53.1.

### Fixed

Upgraded net-misc/curl to v8.20.0-r1.

### Fixed

Upgraded sys-apps/less to v704.

### Security

Fixed CVE-2026-41567 in app-containers/docker.

### Security

Fixed CVE-2026-41568 in app-containers/docker.

### Security

Fixed CVE-2026-42306 in app-containers/docker.

### Security

Fixed CVE-2024-56647 in the Linux kernel.

### Security

Fixed CVE-2025-38584 in the Linux kernel.

### Security

Fixed CVE-2026-11822, CVE-2026-11824 in dev-db/sqlite.

### Security

Fixed CVE-2026-43088 in the Linux kernel.

### Security

Fixed CVE-2026-43116 in the Linux kernel.

### Security

Fixed CVE-2026-45850 in the Linux kernel.

### Security

Fixed CVE-2026-46321 in the Linux kernel.

### Security

Fixed CVE-2026-46322 in the Linux kernel.

### Security

Fixed CVE-2026-52908 in the Linux kernel.

### Security

Fixed CVE-2026-52910 in the Linux kernel.

### Security

Fixed CVE-2026-52912 in the Linux kernel.

### Security

Fixed CVE-2026-52920 in the Linux kernel.

### Security

Fixed CVE-2026-52921 in the Linux kernel.

### Security

Fixed CVE-2026-52923 in the Linux kernel.

### Security

Fixed CVE-2026-52925 in the Linux kernel.

### Security

Fixed CVE-2026-52927 in the Linux kernel.

### Security

Fixed CVE-2026-52928 in the Linux kernel.

### Security

Fixed CVE-2026-52930 in the Linux kernel.

### Security

Fixed CVE-2026-52933 in the Linux kernel.

### Security

Fixed CVE-2026-52942 in the Linux kernel.

### Security

Fixed CVE-2026-52943 in the Linux kernel.

### Security

Fixed CVE-2026-52969 in the Linux kernel.

### Security

Fixed CVE-2026-52970 in the Linux kernel.

### Security

Fixed CVE-2026-52974 in the Linux kernel.

### Security

Fixed CVE-2026-52977 in the Linux kernel.

### Security

Fixed CVE-2026-52984 in the Linux kernel.

### Security

Fixed CVE-2026-52986 in the Linux kernel.

### Security

Fixed CVE-2026-52989 in the Linux kernel.

### Security

Fixed CVE-2026-52998 in the Linux kernel.

### Security

Fixed CVE-2026-52999 in the Linux kernel.

### Security

Fixed CVE-2026-53001 in the Linux kernel.

### Security

Fixed CVE-2026-53002 in the Linux kernel.

### Security

Fixed CVE-2026-53003 in the Linux kernel.

### Security

Fixed CVE-2026-53006 in the Linux kernel.

### Security

Fixed CVE-2026-53012 in the Linux kernel.

### Security

Fixed CVE-2026-53013 in the Linux kernel.

### Security

Fixed CVE-2026-53021 in the Linux kernel.

### Security

Fixed CVE-2026-53032 in the Linux kernel.

### Security

Fixed CVE-2026-53034 in the Linux kernel.

### Security

Fixed CVE-2026-53035 in the Linux kernel.

### Security

Fixed CVE-2026-53036 in the Linux kernel.

### Security

Fixed CVE-2026-53050 in the Linux kernel.

### Security

Fixed CVE-2026-53060 in the Linux kernel.

### Security

Fixed CVE-2026-53062 in the Linux kernel.

### Security

Fixed CVE-2026-53063 in the Linux kernel.

### Security

Fixed CVE-2026-53064 in the Linux kernel.

### Security

Fixed CVE-2026-53069 in the Linux kernel.

### Security

Fixed CVE-2026-53074 in the Linux kernel.

### Security

Fixed CVE-2026-53075 in the Linux kernel.

### Security

Fixed CVE-2026-53076 in the Linux kernel.

### Security

Fixed CVE-2026-53080 in the Linux kernel.

### Security

Fixed CVE-2026-53083 in the Linux kernel.

### Security

Fixed CVE-2026-53094 in the Linux kernel.

### Security

Fixed CVE-2026-53126 in the Linux kernel.

### Security

Fixed CVE-2026-7210 in dev-lang/python.

### Security

Upgraded dev-libs/openssl to v3.0.21 to fix CVE-2026-9076,
CVE-2026-45447,CVE-2026-34182,CVE-2026-34180,CVE-2026-45445,CVE-2026-7383.

### Change



### cos-117-18613-613-77

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.137](https://cos.googlesource.com/third_party/kernel/+/6112fa0f1e427bf98fe4d7f096d82f5036a20dd1 ) | v24.0.9 | v1.7.31 | [See List](https://storage.googleapis.com/cos-tools/18613.613.77/lakitu/gpu_driver_versions.textproto) |

### Change

Updated app-admin/sosreport to v4.10.2, app-containers/docker-credential-gcr to v2.1.32, app-containers/docker-credential-helpers to v0.9.7, app-containers/nvidia-container-toolkit to v1.17.9, dev-libs/isa-l to v2.31.1, dev-python/oauthlib to v3.0.2, net-fs/nfs-utils to v2.6.4, sec-policy/apparmor-profiles to v3.1.7, sys-apps/apparmor to v3.1.7, sys-libs/libapparmor to v3.1.7.

### Change

Updated app-editors/vim to v9.1.2148, app-editors/vim-core to v9.1.2148, dev-libs/libtraceevent to v1.7.3, dev-libs/libtracefs to v1.6.4, net-firewall/conntrack-tools to v1.4.9, sys-fs/fuse to v2.9.9, sys-fs/fuse-common to v3.10.5.

### Change

Updated gzip to v1.14\_p20260502, xz-utils to v5.4.7, zstd to v1.5.7, python-exec-conf to v2.4.10, expat to v2.8.1, json-c to v0.16.20220414, libaio to v0.3.113, xxhash to v0.8.3, PySocks to v1.6.8, cryptography to v39.0.2, markupsafe to v2.1.5, ptyprocess to v0.5.2, pyrsistent to v0.14.11, python-magic to v0.4.27, pyyaml to v6.0.3, rfc3339-validator to v0.1.4, rfc3987 to v1.3.8, urllib3 to v1.26.20, iptables to v1.8.13, mawk to v1.3.4\_p20260302, lvm2 to v2.03.39, binutils-libs to v2.46.1, libxcrypt to v4.4.38.

### Fixed

Upgraded app-admin/logrotate to v3.22.0-r1.

### Fixed

Upgraded app-shells/dash to v0.5.13.4-r1.

### Fixed

Upgraded dev-db/sqlite to v3.53.1.

### Fixed

Upgraded net-misc/curl to v8.20.0-r1.

### Fixed

Upgraded sys-apps/gentoo-functions to v1.7.7.

### Fixed

Upgraded sys-apps/less to v704.

### Security

Fixed CVE-2026-11822, CVE-2026-11824 in dev-db/sqlite.

### Security

Fixed CVE-2026-43088 in the Linux kernel.

### Security

Fixed CVE-2026-43116 in the Linux kernel.

### Security

Fixed CVE-2026-43129 in the Linux kernel.

### Security

Fixed CVE-2026-45850 in the Linux kernel.

### Security

Fixed CVE-2026-46321 in the Linux kernel.

### Security

Fixed CVE-2026-46322 in the Linux kernel.

### Security

Fixed CVE-2026-52908 in the Linux kernel.

### Security

Fixed CVE-2026-52910 in the Linux kernel.

### Security

Fixed CVE-2026-52912 in the Linux kernel.

### Security

Fixed CVE-2026-52920 in the Linux kernel.

### Security

Fixed CVE-2026-52921 in the Linux kernel.

### Security

Fixed CVE-2026-52923 in the Linux kernel.

### Security

Fixed CVE-2026-52925 in the Linux kernel.

### Security

Fixed CVE-2026-52927 in the Linux kernel.

### Security

Fixed CVE-2026-52928 in the Linux kernel.

### Security

Fixed CVE-2026-52933 in the Linux kernel.

### Security

Fixed CVE-2026-52936 in the Linux kernel.

### Security

Fixed CVE-2026-52942 in the Linux kernel.

### Security

Fixed CVE-2026-52943 in the Linux kernel.

### Security

Fixed CVE-2026-52969 in the Linux kernel.

### Security

Fixed CVE-2026-52970 in the Linux kernel.

### Security

Fixed CVE-2026-52974 in the Linux kernel.

### Security

Fixed CVE-2026-52977 in the Linux kernel.

### Security

Fixed CVE-2026-52984 in the Linux kernel.

### Security

Fixed CVE-2026-52986 in the Linux kernel.

### Security

Fixed CVE-2026-52989 in the Linux kernel.

### Security

Fixed CVE-2026-52998 in the Linux kernel.

### Security

Fixed CVE-2026-52999 in the Linux kernel.

### Security

Fixed CVE-2026-53001 in the Linux kernel.

### Security

Fixed CVE-2026-53002 in the Linux kernel.

### Security

Fixed CVE-2026-53003 in the Linux kernel.

### Security

Fixed CVE-2026-53006 in the Linux kernel.

### Security

Fixed CVE-2026-53012 in the Linux kernel.

### Security

Fixed CVE-2026-53013 in the Linux kernel.

### Security

Fixed CVE-2026-53021 in the Linux kernel.

### Security

Fixed CVE-2026-53032 in the Linux kernel.

### Security

Fixed CVE-2026-53034 in the Linux kernel.

### Security

Fixed CVE-2026-53035 in the Linux kernel.

### Security

Fixed CVE-2026-53036 in the Linux kernel.

### Security

Fixed CVE-2026-53050 in the Linux kernel.

### Security

Fixed CVE-2026-53060 in the Linux kernel.

### Security

Fixed CVE-2026-53062 in the Linux kernel.

### Security

Fixed CVE-2026-53063 in the Linux kernel.

### Security

Fixed CVE-2026-53064 in the Linux kernel.

### Security

Fixed CVE-2026-53069 in the Linux kernel.

### Security

Fixed CVE-2026-53074 in the Linux kernel.

### Security

Fixed CVE-2026-53075 in the Linux kernel.

### Security

Fixed CVE-2026-53076 in the Linux kernel.

### Security

Fixed CVE-2026-53080 in the Linux kernel.

### Security

Fixed CVE-2026-53083 in the Linux kernel.

### Security

Fixed CVE-2026-53094 in the Linux kernel.

### Security

Fixed CVE-2026-53126 in the Linux kernel.

### Security

Fixed CVE-2026-7210 in dev-lang/python.

### Security

Upgraded dev-libs/openssl to v3.0.21 to fix CVE-2026-34180,
CVE-2026-45447,CVE-2026-45445,CVE-2026-9076,CVE-2026-7383,CVE-2026-34182.

---
## 2026-06-22

### Change



### cos-129-19506-224-52

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.90](https://cos.googlesource.com/third_party/kernel/+/fd31f7d8b65031d8f8a98c7aafc59c84a831dfc0 ) | v27.5.1 | v2.2.3 | [See List](https://storage.googleapis.com/cos-tools/19506.224.52/lakitu/gpu_driver_versions.textproto) |

### Change



### cos-dev-133-19879-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.35](https://cos.googlesource.com/third_party/kernel/+/ef0c067405ff6956b986d853c39c609e6d457228 ) | v29.4.3 | v2.2.3 | [See List](https://storage.googleapis.com/cos-tools/19879.0.0/lakitu/gpu_driver_versions.textproto) |

### Announcement

Minor changes.

### Fixed

Upgraded app-admin/logrotate to v3.22.0-r1.

### Fixed

Upgraded app-admin/oslogin to v20260605.00.

### Fixed

Upgraded chromeos-base/google-breakpad to v2026.06.03.194714-r275.

### Fixed

Upgraded cos-gpu-installer to v2.7.4.

### Fixed

Upgraded dev-db/sqlite to v3.53.2-r1.

### Fixed

Upgraded sys-apps/less to v704.

### Security

Fixed CVE-2026-50195, CVE-2026-53488, CVE-2026-53492, CVE-2026-53489, and CVE-2026-47262 in app-containers/containerd.

### Change



### cos-125-19216-395-112

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.85](https://cos.googlesource.com/third_party/kernel/+/1dd147644c2ffa2b98ed57056012bfed5c2d2190 ) | v27.5.1 | v2.1.7 | [See List](https://storage.googleapis.com/cos-tools/19216.395.112/lakitu/gpu_driver_versions.textproto) |

### Announcement

Minor changes.

### Change



### cos-121-18867-381-184

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.137](https://cos.googlesource.com/third_party/kernel/+/0cf599aaec4ef39b7c8fddb48963b257e7b1e3c7 ) | v27.5.1 | v2.0.8 | [See List](https://storage.googleapis.com/cos-tools/18867.381.184/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-5928 in sys-libs/glibc.

### Change



### cos-117-18613-613-62

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.137](https://cos.googlesource.com/third_party/kernel/+/6baf9cd9b87dc7ebfbc0bf533cef571e4fbcf31e ) | v24.0.9 | v1.7.31 | [See List](https://storage.googleapis.com/cos-tools/18613.613.62/lakitu/gpu_driver_versions.textproto) |

### Announcement

Minor changes.

---
## 2026-06-18

### Change



### cos-129-19506-224-49

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.90](https://cos.googlesource.com/third_party/kernel/+/fd31f7d8b65031d8f8a98c7aafc59c84a831dfc0 ) | v27.5.1 | v2.2.3 | [See List](https://storage.googleapis.com/cos-tools/19506.224.49/lakitu/gpu_driver_versions.textproto) |

### Change

Updated oslogin to v20260605.00.

### Fixed

Upgraded app-admin/logrotate to v3.22.0-r1.

### Fixed

Upgraded sys-apps/less to v704.

### Security

Fix CVE-2026-41567 in app-containers/docker.

### Security

Fix CVE-2026-41568 in app-containers/docker.

### Security

Fix CVE-2026-42306 in app-containers/docker.

### Security

Fixed CVE-2026-46160 in the Linux kernel.

### Security

Fixed CVE-2026-46315 in the Linux kernel.

### Security

Fixed CVE-2026-46321 in the Linux kernel.

### Security

Fixed CVE-2026-46322 in the Linux kernel.

### Security

Fixed CVE-2026-46323 in the Linux kernel.

### Security

Fixed CVE-2026-50195, CVE-2026-53488, CVE-2026-53492, CVE-2026-53489, and CVE-2026-47262 in app-containers/containerd.

### Change



### cos-125-19216-395-109

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.85](https://cos.googlesource.com/third_party/kernel/+/1dd147644c2ffa2b98ed57056012bfed5c2d2190 ) | v27.5.1 | v2.1.7 | [See List](https://storage.googleapis.com/cos-tools/19216.395.109/lakitu/gpu_driver_versions.textproto) |

### Change

Updated oslogin to v20260605.00.

### Security

Fix CVE-2026-41568 in app-containers/docker.

### Security

Fix CVE-2026-415687 in app-containers/docker.

### Security

Fix CVE-2026-42306 in app-containers/docker.

### Security

Fixed CVE-2026-46315 in the Linux kernel.

### Security

Fixed CVE-2026-46321 in the Linux kernel.

### Security

Fixed CVE-2026-46322 in the Linux kernel.

### Security

Fixed CVE-2026-46323 in the Linux kernel.

### Security

Fixed CVE-2026-50195, CVE-2026-53488, CVE-2026-53492, CVE-2026-53489, and CVE-2026-47262 in app-containers/containerd.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250715 376068 -> 188034 250714 376068

### Change



### cos-117-18613-613-61

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.137](https://cos.googlesource.com/third_party/kernel/+/6baf9cd9b87dc7ebfbc0bf533cef571e4fbcf31e ) | v24.0.9 | v1.7.31 | [See List](https://storage.googleapis.com/cos-tools/18613.613.61/lakitu/gpu_driver_versions.textproto) |

### Change

Updated oslogin to v20260605.00.

### Security

Fix CVE-2026-41567 in app-containers/docker.

### Security

Fix CVE-2026-41568 in app-containers/docker.

### Security

Fix CVE-2026-42306 in app-containers/docker.

### Security

Fixed CVE-2025-13462 in dev-lang/python.

### Security

Fixed CVE-2026-46323 in the Linux kernel.

### Security

Fixed CVE-2026-50195, CVE-2026-53488, CVE-2026-53492, CVE-2026-53489, and CVE-2026-47262 in app-containers/containerd.

### Change



### cos-121-18867-381-183

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.137](https://cos.googlesource.com/third_party/kernel/+/0cf599aaec4ef39b7c8fddb48963b257e7b1e3c7 ) | v27.5.1 | v2.0.8 | [See List](https://storage.googleapis.com/cos-tools/18867.381.183/lakitu/gpu_driver_versions.textproto) |

### Change

Updated oslogin to v20260605.00.

### Security

Fixed CVE-2026-46323 in the Linux kernel.

### Security

Fixed CVE-2026-50195, CVE-2026-53488, CVE-2026-53492, CVE-2026-53489, and CVE-2026-47262 in app-containers/containerd.

---
## 2026-06-15

### Change



### cos-129-19506-224-36

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.90](https://cos.googlesource.com/third_party/kernel/+/fac8e2b17485d0065f6f69f83ddb8eb0e9d9c55a ) | v27.5.1 | v2.2.3 | [See List](https://storage.googleapis.com/cos-tools/19506.224.36/lakitu/gpu_driver_versions.textproto) |

### Change



### cos-dev-133-19862-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.35](https://cos.googlesource.com/third_party/kernel/+/ef0c067405ff6956b986d853c39c609e6d457228 ) | v29.4.3 | v2.2.3 | [See List](https://storage.googleapis.com/cos-tools/19862.0.0/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded app-admin/fluent-bit to v4.2.5.

### Fixed

Upgraded cos-gpu-installer to v2.7.3.

### Change

Allow overriding IMA policy from oem partition.

### Fixed

Upgraded sys-apps/less to v702.

### Change

On cchost boards, autoload IMA policy on boot.

### Security

Fixed CVE-2025-71289 in the Linux kernel.

### Change

Set static UUID for the stateful partition.

### Security

Fixed CVE-2026-43245 in the Linux kernel.

### Change

Update sys-process/audit to v3.0.9.

### Security

Fixed CVE-2026-43503 in the Linux kernel.

### Security

Fixed CVE-2026-45838 in the Linux kernel.

### Change

Updated glib to v2.86.5.

### Security

Fixed CVE-2026-45839 in the Linux kernel.

### Change

Updated sys-libs/pam to v1.5.3.

### Security

Fixed CVE-2026-45841 in the Linux kernel.

### Change

Updated the Linux kernel to v6.18.35.

### Security

Fixed CVE-2026-45842 in the Linux kernel.

### Change

Upgraded net-misc/openssh to v10.0\_p2.

### Security

Fixed CVE-2026-45843 in the Linux kernel.

### Change

Upgraded sys-apps/ek-cpu-balloon to v1.2.3.

### Security

Fixed CVE-2026-45844 in the Linux kernel.

### Fixed

Added support for NVIDIA driver v580.159.04.

### Security

Fixed CVE-2026-46243 in the Linux kernel.

### Fixed

Fixed a crash that occurs when using the `configfile` or
`source` GRUB2 commands when Secure Boot is enabled.

### Security

Fixed CVE-2026-46244 in the Linux kernel.

### Fixed

Upgraded app-containers/docker to v29.4.3, Upgraded app-containers/docker-test to v29.4.3, Upgraded app-containers/docker-cli to v29.4.3.

### Security

Fixed CVE-2026-46274 in the Linux kernel.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.7.

### Security

Fixed CVE-2026-46300 in the Linux kernel.

### Fixed

Upgraded cos-gpu-installer to v2.7.2.

### Security

Fixed CVE-2026-46316 in the Linux kernel.

### Fixed

Upgraded sys-apps/gentoo-functions to v1.7.7.

### Security

Fixed KCTF-def602e in the Linux kernel.

### Fixed

Upgraded sys-apps/less to v702.

### Security

Fixed KCTF-e5b31d9 in the Linux kernel.

### Fixed

Upgraded sys-libs/libcap-ng to v0.9.3.

### Security

Updated dev-python/pyjwt to v2.13.0. This fixes
CVE-2026-48522, CVE-2026-48524, CVE-2026-48525, CVE-2026-485256.

### Security

Fixed CVE-2026-44431 in dev-python/urllib3.

### Security

Fixed CVE-2026-6732 in dev-libs/libxml2.

### Security

Updated dev-lang/go to 1.25.10. This fixes CVE-2026-33814,CVE-2026-39819,CVE-2026-39823,CVE-2026-39825,CVE-2026-42499,CVE-2026-39817,CVE-2026-39820,CVE-2026-39826,CVE-2026-39836.

### Security

Updated dev-python/pyjwt to v2.13.0. This fixes
CVE-2026-48522, CVE-2026-48524, CVE-2026-48525, CVE-2026-485256.

### Security

Updated net-misc/curl to v8.20. This fixes CVE-2026-5545,CVE-2026-4873,CVE-2026-6429,CVE-2026-7168,CVE-2026-6253,CVE-2026-6276,CVE-2026-7009,CVE-2026-5773.

### Change



### cos-117-18613-613-56

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.137](https://cos.googlesource.com/third_party/kernel/+/7ead0fd4c30a3ac938a51edf82fd36b526ffa21b ) | v24.0.9 | v1.7.31 | [See List](https://storage.googleapis.com/cos-tools/18613.613.56/lakitu/gpu_driver_versions.textproto) |

### Fixed

Fixed a race condition triggered by ext4 online resize that
rarely causes machines to fail to boot.

### Fixed

Upgraded cos-gpu-installer to v2.7.4.

### Fixed

Upgraded dev-libs/libusb to v1.0.30.

### Fixed

Upgraded sys-apps/less to v702.

### Security

Fixed CVE-2024-56647 in the Linux kernel.

### Security

Fixed CVE-2025-38584 in the Linux kernel.

### Security

Fixed CVE-2026-23272 in the Linux kernel.

### Security

Fixed CVE-2026-23394 in the Linux kernel.

### Security

Fixed CVE-2026-31527 in the Linux kernel.

### Security

Fixed CVE-2026-43492 in the Linux kernel.

### Security

Fixed CVE-2026-43496 in the Linux kernel.

### Security

Fixed CVE-2026-43503 in the Linux kernel.

### Security

Fixed CVE-2026-46243 in the Linux kernel.

### Security

Fixed CVE-2026-46244 in the Linux kernel.

### Security

Fixed CVE-2026-46274 in the Linux kernel.

### Security

Fixed CVE-2026-46289 in the Linux kernel.

### Security

Fixed CVE-2026-46294 in the Linux kernel.

### Security

Fixed CVE-2026-46303 in the Linux kernel.

### Security

Fixed CVE-2026-46304 in the Linux kernel.

### Security

Fixed CVE-2026-46306 in the Linux kernel.

### Security

Updated dev-python/pyjwt to v2.13.0. This fixes
CVE-2026-48522, CVE-2026-48524, CVE-2026-48525, CVE-2026-485256.

### Change



### cos-125-19216-395-101

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.85](https://cos.googlesource.com/third_party/kernel/+/19cc070c0f9a696f1ec666a1c12e685222e54963 ) | v27.5.1 | v2.1.7 | [See List](https://storage.googleapis.com/cos-tools/19216.395.101/lakitu/gpu_driver_versions.textproto) |

### Fixed

Fixed a race condition triggered by ext4 online resize that
rarely causes machines to fail to boot.

### Fixed

Upgraded cos-gpu-installer to v2.7.4.

### Fixed

Upgraded sys-apps/less to v702.

### Fixed

Uprev sys-kernel/lakitu-kernel-6\_12 to v6.12.92

### Security

Fixed CVE-2025-71289 in the Linux kernel.

### Security

Fixed CVE-2026-23394 in the Linux kernel.

### Security

Fixed CVE-2026-43245 in the Linux kernel.

### Security

Fixed CVE-2026-46160 in the Linux kernel.

### Security

Fixed CVE-2026-46244 in the Linux kernel.

### Security

Fixed CVE-2026-46274 in the Linux kernel.

### Security

Fixed CVE-2026-46283 in the Linux kernel.

### Security

Fixed CVE-2026-46289 in the Linux kernel.

### Security

Fixed CVE-2026-46294 in the Linux kernel.

### Security

Fixed CVE-2026-46303 in the Linux kernel.

### Security

Fixed CVE-2026-46304 in the Linux kernel.

### Security

Fixed CVE-2026-46306 in the Linux kernel.

### Security

Fixed CVE-2026-46316 in the Linux kernel.

### Security

Fixed KCTF-def602e in the Linux kernel.

### Security

Updated dev-python/pyjwt to v2.13.0. This fixes
CVE-2026-48522, CVE-2026-48524, CVE-2026-48525, CVE-2026-485256.

### Change



### cos-121-18867-381-177

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.137](https://cos.googlesource.com/third_party/kernel/+/0b06ec28c776324f21325b54d9c4c8e501b34301 ) | v27.5.1 | v2.0.8 | [See List](https://storage.googleapis.com/cos-tools/18867.381.177/lakitu/gpu_driver_versions.textproto) |

### Fixed

Fixed a race condition triggered by ext4 online resize that
rarely causes machines to fail to boot.

### Fixed

Upgraded cos-gpu-installer to v2.7.4.

### Fixed

Upgraded sys-apps/less to v702.

### Security

Fixed CVE-2026-23394 in the Linux kernel.

### Security

Fixed CVE-2026-31527 in the Linux kernel.

### Security

Fixed CVE-2026-43492 in the Linux kernel.

### Security

Fixed CVE-2026-43496 in the Linux kernel.

### Security

Fixed CVE-2026-46243 in the Linux kernel.

### Security

Fixed CVE-2026-46244 in the Linux kernel.

### Security

Fixed CVE-2026-46274 in the Linux kernel.

### Security

Fixed CVE-2026-46289 in the Linux kernel.

### Security

Fixed CVE-2026-46294 in the Linux kernel.

### Security

Fixed CVE-2026-46303 in the Linux kernel.

### Security

Fixed CVE-2026-46304 in the Linux kernel.

### Security

Fixed CVE-2026-46306 in the Linux kernel.

### Security

Fixed KCTF-def602e in the Linux kernel.

### Security

Updated dev-python/pyjwt to v2.13.0. This fixes
CVE-2026-48522, CVE-2026-48524, CVE-2026-48525, CVE-2026-485256.

---
## 2026-06-08

### Change



### cos-125-19216-395-73

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.85](https://cos.googlesource.com/third_party/kernel/+/9b2019e2a0a65bafcc7fb941120bfa3088ef8a59 ) | v27.5.1 | v2.1.7 | [See List](https://storage.googleapis.com/cos-tools/19216.395.73/lakitu/gpu_driver_versions.textproto) |

### Change

Updated minijail to r188.

### Security

Fixed CVE-2026-43303 in the Linux kernel.

### Security

Fixed CVE-2026-43492 in the Linux kernel.

### Security

Fixed CVE-2026-43496 in the Linux kernel.

### Security

Fixed CVE-2026-43499 in the Linux kernel.

### Security

Fixed CVE-2026-43503 in the Linux kernel.

### Security

Fixed CVE-2026-45837 in the Linux kernel.

### Security

Fixed CVE-2026-45838 in the Linux kernel.

### Security

Fixed CVE-2026-45839 in the Linux kernel.

### Security

Fixed CVE-2026-45841 in the Linux kernel.

### Security

Fixed CVE-2026-45842 in the Linux kernel.

### Security

Fixed CVE-2026-45843 in the Linux kernel.

### Security

Fixed CVE-2026-45844 in the Linux kernel.

### Security

Fixed CVE-2026-45987 in the Linux kernel.

### Security

Fixed CVE-2026-45991 in the Linux kernel.

### Security

Fixed CVE-2026-45997 in the Linux kernel.

### Security

Fixed CVE-2026-46005 in the Linux kernel.

### Security

Fixed CVE-2026-46015 in the Linux kernel.

### Security

Fixed CVE-2026-46021 in the Linux kernel.

### Security

Fixed CVE-2026-46033 in the Linux kernel.

### Security

Fixed CVE-2026-46037 in the Linux kernel.

### Security

Fixed CVE-2026-46040 in the Linux kernel.

### Security

Fixed CVE-2026-46046 in the Linux kernel.

### Security

Fixed CVE-2026-46050 in the Linux kernel.

### Security

Fixed CVE-2026-46051 in the Linux kernel.

### Security

Fixed CVE-2026-46061 in the Linux kernel.

### Security

Fixed CVE-2026-46062 in the Linux kernel.

### Security

Fixed CVE-2026-46065 in the Linux kernel.

### Security

Fixed CVE-2026-46070 in the Linux kernel.

### Security

Fixed CVE-2026-46072 in the Linux kernel.

### Security

Fixed CVE-2026-46076 in the Linux kernel.

### Security

Fixed CVE-2026-46082 in the Linux kernel.

### Security

Fixed CVE-2026-46086 in the Linux kernel.

### Security

Fixed CVE-2026-46089 in the Linux kernel.

### Security

Fixed CVE-2026-46094 in the Linux kernel.

### Security

Fixed CVE-2026-46101 in the Linux kernel.

### Security

Fixed CVE-2026-46102 in the Linux kernel.

### Security

Fixed CVE-2026-46106 in the Linux kernel.

### Security

Fixed CVE-2026-46107 in the Linux kernel.

### Security

Fixed CVE-2026-46108 in the Linux kernel.

### Security

Fixed CVE-2026-46115 in the Linux kernel.

### Security

Fixed CVE-2026-46116 in the Linux kernel.

### Security

Fixed CVE-2026-46120 in the Linux kernel.

### Security

Fixed CVE-2026-46124 in the Linux kernel.

### Security

Fixed CVE-2026-46128 in the Linux kernel.

### Security

Fixed CVE-2026-46129 in the Linux kernel.

### Security

Fixed CVE-2026-46131 in the Linux kernel.

### Security

Fixed CVE-2026-46132 in the Linux kernel.

### Security

Fixed CVE-2026-46135 in the Linux kernel.

### Security

Fixed CVE-2026-46139 in the Linux kernel.

### Security

Fixed CVE-2026-46149 in the Linux kernel.

### Security

Fixed CVE-2026-46150 in the Linux kernel.

### Security

Fixed CVE-2026-46155 in the Linux kernel.

### Security

Fixed CVE-2026-46159 in the Linux kernel.

### Security

Fixed CVE-2026-46161 in the Linux kernel.

### Security

Fixed CVE-2026-46172 in the Linux kernel.

### Security

Fixed CVE-2026-46173 in the Linux kernel.

### Security

Fixed CVE-2026-46174 in the Linux kernel.

### Security

Fixed CVE-2026-46176 in the Linux kernel.

### Security

Fixed CVE-2026-46177 in the Linux kernel.

### Security

Fixed CVE-2026-46185 in the Linux kernel.

### Security

Fixed CVE-2026-46193 in the Linux kernel.

### Security

Fixed CVE-2026-46195 in the Linux kernel.

### Security

Fixed CVE-2026-46196 in the Linux kernel.

### Security

Fixed CVE-2026-46209 in the Linux kernel.

### Security

Fixed CVE-2026-46214 in the Linux kernel.

### Security

Fixed CVE-2026-46234 in the Linux kernel.

### Security

Fixed CVE-2026-46243 in the Linux kernel.

### Security

Fixed CVE-2026-46300 in the Linux kernel.

### Change



### cos-129-19506-224-16

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.90](https://cos.googlesource.com/third_party/kernel/+/e06aec09f8bd1eace9b1d1adb0ec84899e9a05f5 ) | v27.5.1 | v2.2.3 | [See List](https://storage.googleapis.com/cos-tools/19506.224.16/lakitu/gpu_driver_versions.textproto) |

### Change

Updated minijail to r188.

### Security

Fixed CVE-2026-43303 in the Linux kernel.

### Change



### cos-121-18867-381-162

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.137](https://cos.googlesource.com/third_party/kernel/+/3d2eca1b468c707fe3702ad6e28719c31d6176b1 ) | v27.5.1 | v2.0.8 | [See List](https://storage.googleapis.com/cos-tools/18867.381.162/lakitu/gpu_driver_versions.textproto) |

---
## 2026-06-04

### Change



### cos-121-18867-381-161

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.137](https://cos.googlesource.com/third_party/kernel/+/3d2eca1b468c707fe3702ad6e28719c31d6176b1 ) | v27.5.1 | v2.0.8 | [See List](https://storage.googleapis.com/cos-tools/18867.381.161/lakitu/gpu_driver_versions.textproto) |

### Change

Updated minijail to r188.

### Security

Fixed CVE-2026-43303 in the Linux kernel.

### Security

Fixed CVE-2026-43499 in the Linux kernel.

### Security

Fixed CVE-2026-43503 in the Linux kernel.

### Security

Fixed CVE-2026-45838 in the Linux kernel.

### Security

Fixed CVE-2026-45839 in the Linux kernel.

### Security

Fixed CVE-2026-45841 in the Linux kernel.

### Security

Fixed CVE-2026-45842 in the Linux kernel.

### Security

Fixed CVE-2026-45843 in the Linux kernel.

### Security

Fixed CVE-2026-45844 in the Linux kernel.

### Security

Fixed CVE-2026-45987 in the Linux kernel.

### Security

Fixed CVE-2026-45991 in the Linux kernel.

### Security

Fixed CVE-2026-45997 in the Linux kernel.

### Security

Fixed CVE-2026-46005 in the Linux kernel.

### Security

Fixed CVE-2026-46015 in the Linux kernel.

### Security

Fixed CVE-2026-46021 in the Linux kernel.

### Security

Fixed CVE-2026-46033 in the Linux kernel.

### Security

Fixed CVE-2026-46037 in the Linux kernel.

### Security

Fixed CVE-2026-46040 in the Linux kernel.

### Security

Fixed CVE-2026-46046 in the Linux kernel.

### Security

Fixed CVE-2026-46050 in the Linux kernel.

### Security

Fixed CVE-2026-46051 in the Linux kernel.

### Security

Fixed CVE-2026-46065 in the Linux kernel.

### Security

Fixed CVE-2026-46070 in the Linux kernel.

### Security

Fixed CVE-2026-46082 in the Linux kernel.

### Security

Fixed CVE-2026-46086 in the Linux kernel.

### Security

Fixed CVE-2026-46089 in the Linux kernel.

### Security

Fixed CVE-2026-46094 in the Linux kernel.

### Security

Fixed CVE-2026-46101 in the Linux kernel.

### Security

Fixed CVE-2026-46102 in the Linux kernel.

### Security

Fixed CVE-2026-46106 in the Linux kernel.

### Security

Fixed CVE-2026-46107 in the Linux kernel.

### Security

Fixed CVE-2026-46115 in the Linux kernel.

### Security

Fixed CVE-2026-46116 in the Linux kernel.

### Security

Fixed CVE-2026-46120 in the Linux kernel.

### Security

Fixed CVE-2026-46124 in the Linux kernel.

### Security

Fixed CVE-2026-46131 in the Linux kernel.

### Security

Fixed CVE-2026-46132 in the Linux kernel.

### Security

Fixed CVE-2026-46149 in the Linux kernel.

### Security

Fixed CVE-2026-46150 in the Linux kernel.

### Security

Fixed CVE-2026-46155 in the Linux kernel.

### Security

Fixed CVE-2026-46161 in the Linux kernel.

### Security

Fixed CVE-2026-46172 in the Linux kernel.

### Security

Fixed CVE-2026-46173 in the Linux kernel.

### Security

Fixed CVE-2026-46174 in the Linux kernel.

### Security

Fixed CVE-2026-46176 in the Linux kernel.

### Security

Fixed CVE-2026-46185 in the Linux kernel.

### Security

Fixed CVE-2026-46195 in the Linux kernel.

### Security

Fixed CVE-2026-46196 in the Linux kernel.

### Security

Fixed CVE-2026-46209 in the Linux kernel.

### Security

Fixed CVE-2026-46214 in the Linux kernel.

### Security

Fixed CVE-2026-46234 in the Linux kernel.

### Security

Fixed CVE-2026-46300 in the Linux kernel.

### Change



### cos-117-18613-613-40

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.137](https://cos.googlesource.com/third_party/kernel/+/8b4d5a73b054b07c3abedde85bd34343fffb9566 ) | v24.0.9 | v1.7.31 | [See List](https://storage.googleapis.com/cos-tools/18613.613.40/lakitu/gpu_driver_versions.textproto) |

### Change

Updated minijail to r188.

### Security

Fixed CVE-2026-43303 in the Linux kernel.

### Security

Fixed CVE-2026-43499 in the Linux kernel.

### Security

Fixed CVE-2026-45838 in the Linux kernel.

### Security

Fixed CVE-2026-45839 in the Linux kernel.

### Security

Fixed CVE-2026-45841 in the Linux kernel.

### Security

Fixed CVE-2026-45842 in the Linux kernel.

### Security

Fixed CVE-2026-45843 in the Linux kernel.

### Security

Fixed CVE-2026-45844 in the Linux kernel.

### Security

Fixed CVE-2026-45987 in the Linux kernel.

### Security

Fixed CVE-2026-45991 in the Linux kernel.

### Security

Fixed CVE-2026-45997 in the Linux kernel.

### Security

Fixed CVE-2026-46005 in the Linux kernel.

### Security

Fixed CVE-2026-46015 in the Linux kernel.

### Security

Fixed CVE-2026-46021 in the Linux kernel.

### Security

Fixed CVE-2026-46033 in the Linux kernel.

### Security

Fixed CVE-2026-46037 in the Linux kernel.

### Security

Fixed CVE-2026-46040 in the Linux kernel.

### Security

Fixed CVE-2026-46046 in the Linux kernel.

### Security

Fixed CVE-2026-46050 in the Linux kernel.

### Security

Fixed CVE-2026-46051 in the Linux kernel.

### Security

Fixed CVE-2026-46065 in the Linux kernel.

### Security

Fixed CVE-2026-46070 in the Linux kernel.

### Security

Fixed CVE-2026-46082 in the Linux kernel.

### Security

Fixed CVE-2026-46086 in the Linux kernel.

### Security

Fixed CVE-2026-46089 in the Linux kernel.

### Security

Fixed CVE-2026-46094 in the Linux kernel.

### Security

Fixed CVE-2026-46101 in the Linux kernel.

### Security

Fixed CVE-2026-46102 in the Linux kernel.

### Security

Fixed CVE-2026-46106 in the Linux kernel.

### Security

Fixed CVE-2026-46107 in the Linux kernel.

### Security

Fixed CVE-2026-46115 in the Linux kernel.

### Security

Fixed CVE-2026-46116 in the Linux kernel.

### Security

Fixed CVE-2026-46120 in the Linux kernel.

### Security

Fixed CVE-2026-46124 in the Linux kernel.

### Security

Fixed CVE-2026-46131 in the Linux kernel.

### Security

Fixed CVE-2026-46132 in the Linux kernel.

### Security

Fixed CVE-2026-46149 in the Linux kernel.

### Security

Fixed CVE-2026-46150 in the Linux kernel.

### Security

Fixed CVE-2026-46155 in the Linux kernel.

### Security

Fixed CVE-2026-46161 in the Linux kernel.

### Security

Fixed CVE-2026-46172 in the Linux kernel.

### Security

Fixed CVE-2026-46173 in the Linux kernel.

### Security

Fixed CVE-2026-46174 in the Linux kernel.

### Security

Fixed CVE-2026-46176 in the Linux kernel.

### Security

Fixed CVE-2026-46185 in the Linux kernel.

### Security

Fixed CVE-2026-46195 in the Linux kernel.

### Security

Fixed CVE-2026-46196 in the Linux kernel.

### Security

Fixed CVE-2026-46209 in the Linux kernel.

### Security

Fixed CVE-2026-46214 in the Linux kernel.

### Security

Fixed CVE-2026-46234 in the Linux kernel.

### Security

Fixed CVE-2026-46300 in the Linux kernel.

---
## 2026-06-01

### Change



### cos-121-18867-381-148

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.137](https://cos.googlesource.com/third_party/kernel/+/6c119c63599291cd468409254669be8082f330b9 ) | v27.5.1 | v2.0.8 | [See List](https://storage.googleapis.com/cos-tools/18867.381.148/lakitu/gpu_driver_versions.textproto) |

### Change

Added dev-libs/mpdecimal and dev-python/gentoo-common.

### Change

Updated app-containers/runc from v1.2.8 to v1.2.9

### Change

Updated dev-lang/python to v3.11.15.

### Fixed

Added support for NVIDIA driver v580.159.04.

### Fixed

Upgraded app-shells/dash to v0.5.13.4.

### Security

Fixed EFI variable OOB read in grub config parsing.

### Change



### cos-125-19216-395-55

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.85](https://cos.googlesource.com/third_party/kernel/+/d2ec5b118f6f5f38bb03d3079965327c76256ba1 ) | v27.5.1 | v2.1.7 | [See List](https://storage.googleapis.com/cos-tools/19216.395.55/lakitu/gpu_driver_versions.textproto) |

### Change

Allow overriding IMA policy from oem partition.

### Change

On cchost boards, autoload IMA policy on boot.

### Change

Set static UUID for the stateful partition.

### Fixed

Added support for NVIDIA driver v580.159.04.

### Change



### cos-117-18613-613-29

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.137](https://cos.googlesource.com/third_party/kernel/+/4c8dd0401cd7357d11e75a8467d834167db03513 ) | v24.0.9 | v1.7.31 | [See List](https://storage.googleapis.com/cos-tools/18613.613.29/lakitu/gpu_driver_versions.textproto) |

### Change

Updated Python to v3.8.20.

### Change

Updated app-containers/runc from v1.2.8 to v1.2.9

### Fixed

Added support for NVIDIA driver v580.159.04.

### Security

Fixed EFI variable OOB read in grub config parsing.

### Change



### cos-129-19506-224-7

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.90](https://cos.googlesource.com/third_party/kernel/+/ee5c0e72ce4f921969d64843af4f37b1e22a9738 ) | v27.5.1 | v2.2.3 | [See List](https://storage.googleapis.com/cos-tools/19506.224.7/lakitu/gpu_driver_versions.textproto) |

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250714 376068 -> 188034 250715 376068

### Fixed

Added support for NVIDIA driver v580.159.04.

---
## 2026-05-26

### Change



### cos-129-19506-120-115

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.77](https://cos.googlesource.com/third_party/kernel/+/4b67db877bccca1607f98ab4fd34f80e6245828f ) | v27.5.1 | v2.2.3 | [See List](https://storage.googleapis.com/cos-tools/19506.120.115/lakitu/gpu_driver_versions.textproto) |

### Announcement

This update contains several package upgrades to the latest patch version to ensure security, along with package patches for known CVEs.

### Change

Added support for the `swiotlb=any` kernel command line parameter.

### Change

Update sys-process/audit to v3.0.9.

### Change

Updated glib to v2.86.5.

### Change

Updated sys-libs/pam to v1.5.3.

### Change

Upgraded net-misc/openssh to v10.0\_p2.

### Fixed

Fixed a crash that occurs when using the `configfile` or
`source` GRUB2 commands when Secure Boot is enabled.

### Fixed

Fixed a race condition triggered by ext4 online resize that
rarely causes machines to fail to boot.

### Fixed

Upgraded cos-gpu-installer to v2.7.2.

### Security

Fixed CVE-2026-23171 in the Linux kernel.

### Security

Fixed CVE-2026-31419 in the Linux kernel.

### Security

Fixed CVE-2026-31430 in the Linux kernel.

### Security

Fixed CVE-2026-31709 in the Linux kernel.

### Security

Fixed CVE-2026-43074 in the Linux kernel.

### Security

Fixed CVE-2026-43088 in the Linux kernel.

### Security

Fixed CVE-2026-44431 in dev-python/urllib3.

### Security

Fixed CVE-2026-6732 in dev-libs/libxml2.

### Security

Fixed EFI variable OOB read in grub config parsing.

### Security

Fixed KCTF-9e6bf14 in the Linux kernel.

### Security

Updated dev-lang/go to 1.25.10. This fixes CVE-2026-32289,CVE-2026-32282,CVE-2026-32288,CVE-2026-27142,CVE-2025-61728,CVE-2026-27139,CVE-2026-39817,CVE-2026-39819,CVE-2025-68119,CVE-2025-61732,CVE-2026-32280,CVE-2026-25679,CVE-2026-27144,CVE-2026-32283,CVE-2026-27140,CVE-2025-61731,CVE-2026-32281,CVE-2025-61726,CVE-2025-68121,CVE-2026-27143,CVE-2026-39826,CVE-2026-39823,CVE-2026-39825,CVE-2026-33814,CVE-2026-39820,CVE-2026-42499,CVE-2026-39836.

### Security

Updated net-misc/curl to v8.20. This fixes CVE-2026-5545,CVE-2026-4873,CVE-2026-6429,CVE-2026-7168,CVE-2026-6253,CVE-2026-6276,CVE-2026-7009,CVE-2026-5773.

### Change



### cos-125-19216-395-47

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.85](https://cos.googlesource.com/third_party/kernel/+/b82d4fb79da9ccb0fb216da3a51f977397f3193d ) | v27.5.1 | v2.1.7 | [See List](https://storage.googleapis.com/cos-tools/19216.395.47/lakitu/gpu_driver_versions.textproto) |

### Announcement

This update contains several package upgrades to the latest patch version to ensure security, along with package patches for known CVEs.

### Change

Added support for the `swiotlb=any` kernel command line parameter.

### Change

Update sys-process/audit to v3.0.9.

### Change

Updated glib to v2.86.5.

### Change

Upgrade app-admin/fluent-bit to v3.2.10

### Change

Updated sys-libs/pam to v1.5.3.

### Change

Upgraded net-misc/openssh to v10.0\_p2.

### Fixed

Fixed a crash that occurs when using the `configfile` or
`source` GRUB2 commands when Secure Boot is enabled.

### Fixed

Upgraded cos-gpu-installer to v2.7.2.

### Security

Fixed CVE-2026-23171 in the Linux kernel.

### Security

Fixed CVE-2026-31419 in the Linux kernel.

### Security

Fixed CVE-2026-31709 in the Linux kernel.

### Security

Fixed CVE-2026-43088 in the Linux kernel.

### Security

Fixed CVE-2026-44431 in dev-python/urllib3.

### Security

Fixed CVE-2026-6732 in dev-libs/libxml2.

### Security

Fixed KCTF-9e6bf14 in the Linux kernel.

### Security

Updated dev-lang/go to 1.25.10. This fixes CVE-2026-42499,CVE-2026-39820,CVE-2026-39826,CVE-2026-33814,CVE-2026-39836,CVE-2026-39823,CVE-2026-39825,CVE-2026-39817,CVE-2026-39819.

### Security

Updated net-misc/curl to v8.20. This fixes CVE-2026-5545,CVE-2026-4873,CVE-2026-6429,CVE-2026-7168,CVE-2026-6253,CVE-2026-6276,CVE-2026-7009,CVE-2026-5773.

### Change



### cos-121-18867-381-144

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.137](https://cos.googlesource.com/third_party/kernel/+/49ca470354b8180a68a948c2512fb9b5f4ef8b5f ) | v27.5.1 | v2.0.8 | [See List](https://storage.googleapis.com/cos-tools/18867.381.144/lakitu/gpu_driver_versions.textproto) |

### Announcement

This update contains several package upgrades to the latest patch version to ensure security, along with package patches for known CVEs.

### Change

Update sys-process/audit to v3.0.9.

### Change

Upgrade app-admin/fluent-bit to v3.2.10

### Change

Updated glib to v2.86.5.

### Change

Updated sys-libs/pam to v1.5.3.

### Fixed

Upgraded cos-gpu-installer to v2.7.2.

### Security

Fixed CVE-2026-23171 in the Linux kernel.

### Security

Fixed CVE-2026-23473 in the Linux kernel.

### Security

Fixed CVE-2026-31449 in the Linux kernel.

### Security

Fixed CVE-2026-31709 in the Linux kernel.

### Security

Fixed CVE-2026-43109 in the Linux kernel.

### Security

Fixed CVE-2026-44431 in dev-python/urllib3.

### Security

Fixed CVE-2026-6732 in dev-libs/libxml2.

### Security

Fixed KCTF-9e6bf14 in the Linux kernel.

### Security

Updated dev-lang/go to 1.25.10. This fixes CVE-2026-33814,CVE-2026-39823,CVE-2026-39826,CVE-2026-39817,CVE-2026-39819,CVE-2026-39820,CVE-2026-39836,CVE-2026-42499,CVE-2026-39825.

### Security

Updated net-misc/curl to v8.20. This fixes CVE-2026-5545,CVE-2026-4873,CVE-2026-6429,CVE-2026-7168,CVE-2026-6253,CVE-2026-6276,CVE-2026-7009,CVE-2026-5773.

### Change



### cos-117-18613-613-25

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.137](https://cos.googlesource.com/third_party/kernel/+/6cd389d7730d16d15e008a822b46e2f5d450d562 ) | v24.0.9 | v1.7.31 | [See List](https://storage.googleapis.com/cos-tools/18613.613.25/lakitu/gpu_driver_versions.textproto) |

### Announcement

This update contains several package upgrades to the latest patch version to ensure security, along with package patches for known CVEs.

### Change

Update sys-process/audit to v3.0.9.

### Change

Updated glib to v2.86.5.

### Change

Updated sys-libs/pam to v1.5.3.

### Change

Upgraded app-containers/containerd from v1.7.29 to
v1.7.31.

### Security

Fixed CVE-2026-23171 in the Linux kernel.

### Security

Fixed CVE-2026-23473 in the Linux kernel.

### Security

Fixed CVE-2026-31449 in the Linux kernel.

### Security

Fixed CVE-2026-31709 in the Linux kernel.

### Security

Fixed CVE-2026-43109 in the Linux kernel.

### Security

Fixed CVE-2026-44431 in dev-python/urllib3.

### Security

Fixed CVE-2026-6732 in dev-libs/libxml2.

### Security

Fixed KCTF-9e6bf14 in the Linux kernel.

### Security

Updated dev-lang/go to 1.25.10. This fixes CVE-2026-39817,CVE-2026-39825,CVE-2026-33814,CVE-2026-39819,CVE-2026-39826,CVE-2026-39823,CVE-2026-39820,CVE-2026-42499,CVE-2026-39836.

### Security

Updated net-misc/curl to v8.20. This fixes CVE-2026-5545,CVE-2026-4873,CVE-2026-6429,CVE-2026-7168,CVE-2026-6253,CVE-2026-6276,CVE-2026-7009,CVE-2026-5773.

---
## 2026-05-21

### Change



### cos-129-19506-120-97

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.77](https://cos.googlesource.com/third_party/kernel/+/dfd76308ba62f00253b0f99cf10089931d12241d ) | v27.5.1 | v2.2.3 | [See List](https://storage.googleapis.com/cos-tools/19506.120.97/lakitu/gpu_driver_versions.textproto) |

### Change



### cos-dev-133-19804-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.18.32](https://cos.googlesource.com/third_party/kernel/+/39aff0f4a2a2fe29718f45dcab025a25fc7c46d6 ) | v27.5.1 | v2.2.3 | [See List](https://storage.googleapis.com/cos-tools/19804.0.0/lakitu/gpu_driver_versions.textproto) |

### Change

Switch cchost-\* boards to legacy iptables.

### Change

Added support for the R595 Nvidia driver production branch.

### Fixed

Added support for NVIDIA driver v535.309.01.

### Change

Apply hardening sysctls on cchost boards.

### Fixed

Added support for NVIDIA driver v580.159.03.

### Change

Dropped support for the NVIDIA 535 drivers.

### Fixed

Added support for NVIDIA driver v595.71.05.

### Change

Enabled mm hardening kernel cmdlines on cchost.

### Fixed

Upgraded app-shells/dash to v0.5.13.4.

### Change

Increased the size of the EFI partition from 32 MiB to 64 MiB and increased the sizes of both kernel partitions from 16 MiB to 32 MiB on x86.

### Fixed

Upgraded cos-gpu-installer to v2.7.1.

### Change

Made it so that /etc/machine-id is mounted with noexec, nosuid, and nodev.

### Fixed

Upgraded net-misc/rsync to v3.4.2.

### Change

Switch cchost-\* boards to legacy iptables.

### Security

Fixed CVE-2025-38584 in the Linux kernel.

### Change

Updated the Linux kernel to v6.18.32.

### Security

Fixed CVE-2026-23473 in the Linux kernel.

### Change

Updated uhaul to v6.18-0.

### Security

Fixed CVE-2026-43060 in the Linux kernel.

### Change

Upgrade the Linux kernel to version 6.18.

### Security

Fixed CVE-2026-43063 in the Linux kernel.

### Change

Upgraded sys-apps/xemu to v0.0.9.

### Security

Fixed CVE-2026-43065 in the Linux kernel.

### Change

Upgraded sys-fs/cryptsetup to v2.8.6.

### Security

Fixed CVE-2026-43066 in the Linux kernel.

### Change

Upgraded sysram to v6.18-0.

### Security

Fixed CVE-2026-43067 in the Linux kernel.

### Feature

Added the cos\_kernel\_args tool that allows manipulating kernel command line arguments of a COS image.

### Security

Fixed CVE-2026-43068 in the Linux kernel.

### Feature

Added nvidia-fs support to the COS GPU installer.

### Security

Fixed CVE-2026-43071 in the Linux kernel.

### Security

Fixed CVE-2026-43073 in the Linux kernel.

### Security

Fixed CVE-2026-43079 in the Linux kernel.

### Fixed

Added support for NVIDIA driver v580.159.03.

### Security

Fixed CVE-2026-43085 in the Linux kernel.

### Fixed

Added support for NVIDIA driver v595.71.05.

### Security

Fixed CVE-2026-43086 in the Linux kernel.

### Fixed

Added support for NVIDIA drivers v580.126.16 and v580.126.20.

### Security

Fixed CVE-2026-43089 in the Linux kernel.

### Fixed

Dropped support for NVIDIA MFT Tools v4.32.0.

### Security

Fixed CVE-2026-43090 in the Linux kernel.

### Fixed

Upgraded CASFS to v0.1.3.

### Security

Fixed CVE-2026-43091 in the Linux kernel.

### Fixed

Upgraded app-admin/oslogin to v20260227.00.

### Security

Fixed CVE-2026-43093 in the Linux kernel.

### Fixed

Upgraded app-admin/oslogin to v20260430.00.

### Security

Fixed CVE-2026-43094 in the Linux kernel.

### Fixed

Upgraded app-admin/sosreport to v4.11.1.

### Security

Fixed CVE-2026-43099 in the Linux kernel.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.6.

### Security

Fixed CVE-2026-43107 in the Linux kernel.

### Fixed

Upgraded app-shells/dash to v0.5.13.3.

### Security

Fixed CVE-2026-43112 in the Linux kernel.

### Fixed

Upgraded app-shells/dash to v0.5.13.4.

### Security

Fixed CVE-2026-43114 in the Linux kernel.

### Fixed

Upgraded chromeos-base/chromeos-common-script to v0.0.1-r672.

### Security

Fixed CVE-2026-43117 in the Linux kernel.

### Fixed

Upgraded chromeos-base/debugd-client to v0.0.1-r2738.

### Security

Fixed CVE-2026-43329 in the Linux kernel.

### Fixed

Upgraded chromeos-base/google-breakpad to v2026.04.24.230834-r272.

### Security

Fixed CVE-2026-43332 in the Linux kernel.

### Fixed

Upgraded chromeos-base/google-breakpad to v2026.05.06.161957-r274.

### Security

Fixed CVE-2026-43333 in the Linux kernel.

### Fixed

Upgraded chromeos-base/power\_manager-client to v0.0.1-r2973.

### Security

Fixed CVE-2026-43336 in the Linux kernel.

### Fixed

Upgraded chromeos-base/session\_manager-client to v0.0.1-r2834.

### Security

Fixed CVE-2026-43338 in the Linux kernel.

### Fixed

Upgraded cos-gpu-installer to v2.7.1.

### Security

Fixed CVE-2026-43339 in the Linux kernel.

### Fixed

Upgraded dev-db/sqlite to v3.53.1.

### Security

Fixed CVE-2026-43341 in the Linux kernel.

### Fixed

Upgraded dev-libs/expat to v2.8.0.

### Security

Fixed CVE-2026-43350 in the Linux kernel.

### Fixed

Upgraded dev-libs/expat to v2.8.1.

### Security

Fixed CVE-2026-43359 in the Linux kernel.

### Fixed

Upgraded net-libs/libnetfilter\_queue to v1.0.5-r1.

### Security

Fixed CVE-2026-43360 in the Linux kernel.

### Fixed

Upgraded net-misc/rsync to v3.4.2.

### Security

Fixed CVE-2026-43361 in the Linux kernel.

### Fixed

Upgraded sys-apps/makedumpfile to v1.7.9.

### Security

Fixed CVE-2026-43362 in the Linux kernel.

### Fixed

Upgraded sys-libs/libcap to v2.78.

### Security

Fixed CVE-2026-43363 in the Linux kernel.

### Fixed

Upgraded sys-process/lsof to v4.99.6.

### Security

Fixed CVE-2026-43365 in the Linux kernel.

### Fixed

Upgraded the dump capture kernel to Linux v6.18.

### Security

Fixed CVE-2026-43366 in the Linux kernel.

### Security

Fixed CVE-2026-0994 in dev-libs/protobuf.

### Security

Fixed CVE-2026-43374 in the Linux kernel.

### Security

Fixed CVE-2026-34743 in app-arch/xz-utils.

### Security

Fixed CVE-2026-43383 in the Linux kernel.

### Security

Fixed CVE-2026-35385 and CVE-2026-35386 in net-misc/openssh.

### Security

Fixed CVE-2026-43392 in the Linux kernel.

### Security

Fixed CVE-2026-35414 in net-misc/openssh.

### Security

Fixed CVE-2026-43393 in the Linux kernel.

### Security

Fixed CVE-2026-4046 in sys-libs/glibc.

### Security

Fixed CVE-2026-43394 in the Linux kernel.

### Security

Fixed CVE-2026-4437,CVE-2026-4438 in sys-libs/glibc.

### Security

Fixed CVE-2026-43403 in the Linux kernel.

### Security

Fixed EFI variable OOB read in grub config parsing.

### Security

Fixed CVE-2026-43409 in the Linux kernel.

### Security

Fixed argument injection in toolbox.

### Security

Fixed CVE-2026-43438 in the Linux kernel.

### Security

Updated go to v1.25.9. This resolves CVE-2026-32280, CVE-2026-32281, CVE-2026-32283, CVE-2026-27140, CVE-2026-27144.

### Security

Fixed CVE-2026-43439 in the Linux kernel.

### Security

Updated the Linux kernel to v6.18.31.

### Security

Fixed CVE-2026-43441 in the Linux kernel.

### Security

Upgraded containerd to v2.2.3. This fixes CVE-2026-35469.

### Security

Fixed CVE-2026-43448 in the Linux kernel.

### Security

Upgraded dev-libs/libgcrypt to v1.10.4 to fix CVE-2026-41989.

### Security

Fixed CVE-2026-43449 in the Linux kernel.

### Security

Upgraded dev-libs/openssl to v3.5.6 to fix CVE-2026-28387, CVE-2026-28388, CVE-2026-28389, CVE-2026-28390, CVE-2026-31790.

### Security

Fixed CVE-2026-43450 in the Linux kernel.

### Change

Runtime sysctl changes:

* Added: dev.raid.sync\_io\_depth: 32
* Added: fs.dentry-negative: 0
* Added: fs.fanotify.watchdog\_timeout: 0
* Added: fs.fuse.default\_request\_timeout: 0
* Added: fs.fuse.max\_request\_timeout: 0
* Added: kernel.core\_modes: socket
* Added: kernel.hung\_task\_detect\_count: 0
* Added: kernel.panic\_sys\_info:
* Added: net.ipv4.tcp\_ecn\_option: 2
* Added: net.ipv4.tcp\_ecn\_option\_beacon: 3
* Added: net.ipv4.tcp\_rto\_max\_ms: 120000
* Added: net.ipv4.tcp\_tw\_reuse\_delay: 1000
* Added: net.ipv6.conf.all.force\_forwarding: 0
* Added: net.ipv6.conf.default.force\_forwarding: 0
* Added: net.ipv6.conf.docker0.force\_forwarding: 0
* Added: net.ipv6.conf.eth0.force\_forwarding: 0
* Added: net.ipv6.conf.lo.force\_forwarding: 0
* Added: vm.defrag\_mode: 0
* Added: vm.vfs\_cache\_pressure\_denom: 100
* Changed: fs.epoll.max\_user\_watches: 1808517 -> 1808094
* Changed: fs.fanotify.max\_user\_marks: 68412 -> 68395
* Changed: fs.inotify.max\_user\_watches: 64189 -> 64173
* Changed: kernel.threads-max: 63178 -> 63459
* Changed: net.core.rmem\_max: 212992 -> 4194304
* Changed: net.core.wmem\_max: 212992 -> 4194304
* Changed: net.ipv4.tcp\_mem: 94017 125357 188034 -> 93993 125327 187986
* Changed: net.ipv4.tcp\_rmem: 4096 131072 6291456 -> 4096 131072 33554432
* Changed: net.ipv4.udp\_mem: 188034 250714 376068 -> 187989 250654 375978
* Changed: net.ipv6.icmp.ratelimit: 1000 -> 100
* Changed: user.max\_cgroup\_namespaces: 31589 -> 31729
* Changed: user.max\_fanotify\_marks: 68412 -> 68395
* Changed: user.max\_inotify\_watches: 64189 -> 64173
* Changed: user.max\_ipc\_namespaces: 31589 -> 31729
* Changed: user.max\_mnt\_namespaces: 31589 -> 31729
* Changed: user.max\_net\_namespaces: 31589 -> 31729
* Changed: user.max\_pid\_namespaces: 31589 -> 31729
* Changed: user.max\_time\_namespaces: 31589 -> 31729
* Changed: user.max\_user\_namespaces: 31589 -> 31729
* Changed: user.max\_uts\_namespaces: 31589 -> 31729
* Deleted: fs.xfs.irix\_sgid\_inherit: 0
* Deleted: fs.xfs.irix\_symlink\_mode: 0
* Deleted: fs.xfs.speculative\_cow\_prealloc\_lifetime: 300
* Deleted: net.netfilter.nf\_conntrack\_dccp\_loose: 1
* Deleted: net.netfilter.nf\_conntrack\_dccp\_timeout\_closereq: 64
* Deleted: net.netfilter.nf\_conntrack\_dccp\_timeout\_closing: 64
* Deleted: net.netfilter.nf\_conntrack\_dccp\_timeout\_open: 43200
* Deleted: net.netfilter.nf\_conntrack\_dccp\_timeout\_partopen: 480
* Deleted: net.netfilter.nf\_conntrack\_dccp\_timeout\_request: 240
* Deleted: net.netfilter.nf\_conntrack\_dccp\_timeout\_respond: 480
* Deleted: net.netfilter.nf\_conntrack\_dccp\_timeout\_timewait: 240

### Security

Fixed CVE-2026-43451 in the Linux kernel.

### Security

Fixed CVE-2026-43452 in the Linux kernel.

### Security

Fixed CVE-2026-43453 in the Linux kernel.

### Security

Fixed CVE-2026-43466 in the Linux kernel.

### Security

Fixed CVE-2026-43469 in the Linux kernel.

### Security

Fixed CVE-2026-43470 in the Linux kernel.

### Security

Fixed CVE-2026-43472 in the Linux kernel.

### Security

Fixed CVE-2026-43475 in the Linux kernel.

### Security

Fixed CVE-2026-43482 in the Linux kernel.

### Security

Fixed CVE-2026-43486 in the Linux kernel.

### Security

Fixed CVE-2026-43487 in the Linux kernel.

### Security

Fixed CVE-2026-46333 in the Linux kernel.

### Security

Fixed argument injection in toolbox.

### Change



### cos-121-18867-381-132

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.137](https://cos.googlesource.com/third_party/kernel/+/068bbd7c450db6c0538186d272865f74efd74316 ) | v27.5.1 | v2.0.8 | [See List](https://storage.googleapis.com/cos-tools/18867.381.132/lakitu/gpu_driver_versions.textproto) |

### Announcement

This is an [LTS Refresh release.](https://docs.cloud.google.com/container-optimized-os/docs/concepts/versioning#lts_refresh_releases)

### Fixed

Added support for NVIDIA driver v535.309.01.

### Fixed

Added support for NVIDIA driver v580.159.03.

### Fixed

Upgraded app-admin/google-guest-configs to v20251014.00.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.4.

### Fixed

Upgraded cos-gpu-installer to v2.7.1.

### Fixed

Upgraded net-libs/libnetfilter\_conntrack to v1.1.1.

### Fixed

Upgraded net-libs/libtirpc to v1.3.7.

### Fixed

Upgraded net-nds/rpcbind to v1.2.8.

### Fixed

Upgraded sys-apps/acl to v2.3.2-r3.

### Fixed

Upgraded sys-apps/gentoo-functions to v1.7.4.

### Fixed

Upgraded sys-auth/pambase to v20251104.

### Fixed

Upgraded sys-libs/libcap to v2.77.

### Fixed

Upgraded sys-libs/libseccomp to v2.6.0-r3.

### Security

Fixed CVE-2026-43187 in the Linux kernel.

### Security

Fixed CVE-2026-46333 in the Linux kernel.

### Security

Fixed argument injection in toolbox.

### Change

Runtime sysctl changes:

* Added: net.ipv4.tcp\_pingpong\_thresh: 1

### Change



### cos-125-19216-395-31

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.85](https://cos.googlesource.com/third_party/kernel/+/5241cda1d789949bbcddde5d9320a36c610237d4 ) | v27.5.1 | v2.1.7 | [See List](https://storage.googleapis.com/cos-tools/19216.395.31/lakitu/gpu_driver_versions.textproto) |

### Change

Switch cchost-\* boards to legacy iptables.

### Fixed

Added support for NVIDIA driver v535.309.01.

### Fixed

Added support for NVIDIA driver v580.159.03.

### Fixed

Added support for NVIDIA driver v595.71.05.

### Fixed

Upgraded app-shells/dash to v0.5.13.4.

### Fixed

Upgraded cos-gpu-installer to v2.7.1.

### Fixed

Upgraded net-misc/rsync to v3.4.2.

### Security

Fixed CVE-2025-38584 in the Linux kernel.

### Security

Fixed CVE-2026-23473 in the Linux kernel.

### Security

Fixed CVE-2026-46333 in the Linux kernel.

### Security

Fixed argument injection in toolbox.

### Change



### cos-117-18613-613-15

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.137](https://cos.googlesource.com/third_party/kernel/+/3b26f2eb5b1d5bcf6947c6656262e5b073999775 ) | v24.0.9 | v1.7.29 | [See List](https://storage.googleapis.com/cos-tools/18613.613.15/lakitu/gpu_driver_versions.textproto) |

### Fixed

Added support for NVIDIA driver v535.309.01.

### Fixed

Added support for NVIDIA driver v580.159.03.

### Fixed

Upgraded app-shells/dash to v0.5.13.4.

### Fixed

Upgraded cos-gpu-installer to v2.7.1.

### Security

Fixed CVE-2026-46333 in the Linux kernel.

### Security

Fixed argument injection in toolbox.

---
## 2026-05-12

### Change



### cos-113-18244-582-104

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.161](https://cos.googlesource.com/third_party/kernel/+/55acfaa0d8192e080417075465aaffd1f75df1a9 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.582.104/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded sys-apps/makedumpfile to v1.7.9.

---
## 2026-05-11

### Change



### cos-125-19216-395-7

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.85](https://cos.googlesource.com/third_party/kernel/+/8615dfb7470816ab28b148bb67bba5f12bb4ea0b ) | v27.5.1 | v2.1.7 | [See List](https://storage.googleapis.com/cos-tools/19216.395.7/lakitu/gpu_driver_versions.textproto) |

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250715 376068 -> 188034 250714 376068

### Change



### cos-117-18613-613-7

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.137](https://cos.googlesource.com/third_party/kernel/+/e416822ebf1c6b3a9c3304ba8d9903b55190df6d ) | v24.0.9 | v1.7.29 | [See List](https://storage.googleapis.com/cos-tools/18613.613.7/lakitu/gpu_driver_versions.textproto) |

### Announcement

Addressed internal infrastructure issues. No substantial change.

---
## 2026-05-09

### Change



### cos-beta-129-19506-120-64

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.77](https://cos.googlesource.com/third_party/kernel/+/261ec2a82c20483a919d7d25c05c7138ed1859c8 ) | v27.5.1 | v2.2.3 | [See List](https://storage.googleapis.com/cos-tools/19506.120.64/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-43284 (dirtyfrag) in the Linux kernel.

### Change

Apply hardening sysctls on cchost boards.

### Change

Enabled mm hardening kernel cmdlines on cchost.

### Security

Fixed CVE-2026-23255 in the Linux kernel.

### Security

Fixed CVE-2026-23302 in the Linux kernel.

### Security

Fixed CVE-2026-23458 in the Linux kernel.

### Security

Fixed CVE-2026-31614 in the Linux kernel.

### Security

Fixed CVE-2026-31694 in the Linux kernel.

### Security

Fixed CVE-2026-31700 in the Linux kernel.

### Security

Fixed CVE-2026-31708 in the Linux kernel.

### Security

Fixed CVE-2026-31716 in the Linux kernel.

### Security

Fixed CVE-2026-31733 in the Linux kernel.

### Security

Fixed CVE-2026-31738 in the Linux kernel.

### Security

Fixed CVE-2026-31752 in the Linux kernel.

### Security

Fixed CVE-2026-31774 in the Linux kernel.

### Security

Fixed CVE-2026-31781 in the Linux kernel.

### Security

Fixed CVE-2026-35385 and CVE-2026-35386 in net-misc/openssh.

### Security

Fixed CVE-2026-43012 in the Linux kernel.

### Security

Fixed CVE-2026-43013 in the Linux kernel.

### Security

Fixed CVE-2026-43016 in the Linux kernel.

### Security

Fixed CVE-2026-43024 in the Linux kernel.

### Security

Fixed CVE-2026-43026 in the Linux kernel.

### Security

Fixed CVE-2026-43027 in the Linux kernel.

### Security

Fixed CVE-2026-43028 in the Linux kernel.

### Security

Fixed CVE-2026-43030 in the Linux kernel.

### Security

Fixed CVE-2026-43035 in the Linux kernel.

### Security

Fixed CVE-2026-43037 in the Linux kernel.

### Security

Fixed CVE-2026-43038 in the Linux kernel.

### Security

Fixed CVE-2026-43040 in the Linux kernel.

### Security

Fixed CVE-2026-43043 in the Linux kernel.

### Security

Fixed CVE-2026-43046 in the Linux kernel.

### Security

Fixed CVE-2026-43054 in the Linux kernel.

### Security

Fixed CVE-2026-43057 in the Linux kernel.

### Security

Upgraded cos-gpu-installer to v2.6.8.

### Security

Upgraded dev-libs/libgcrypt to v1.10.4 to fix CVE-2026-41989.

---
## 2026-05-08

### Change



### cos-125-19216-395-4

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.85](https://cos.googlesource.com/third_party/kernel/+/8615dfb7470816ab28b148bb67bba5f12bb4ea0b ) | v27.5.1 | v2.1.7 | [See List](https://storage.googleapis.com/cos-tools/19216.395.4/lakitu/gpu_driver_versions.textproto) |

### Announcement

This is an [LTS Refresh release.](https://docs.cloud.google.com/container-optimized-os/docs/concepts/versioning#lts_refresh_releases)

### Security

Fixed CVE-2026-43284 (dirtyfrag) in the Linux kernel.

### Change

Apply hardening sysctls on cchost boards.

### Change

Enabled mm hardening kernel cmdlines on cchost.

### Fixed

Upgraded dev-db/sqlite to v3.51.2.

### Fixed

Upgraded dev-libs/expat to v2.7.4.

### Fixed

Upgraded net-libs/libnetfilter\_conntrack to v1.1.1.

### Fixed

Upgraded sys-libs/libseccomp to v2.6.0-r3.

### Fixed

Upgraded sys-process/procps to v4.0.6.

### Security

Fixed CVE-2026-31693 in the Linux kernel.

### Security

Fixed CVE-2026-31694 in the Linux kernel.

### Security

Fixed CVE-2026-31700 in the Linux kernel.

### Security

Fixed CVE-2026-31708 in the Linux kernel.

### Security

Fixed CVE-2026-31716 in the Linux kernel.

### Security

Fixed CVE-2026-31738 in the Linux kernel.

### Security

Fixed CVE-2026-31752 in the Linux kernel.

### Security

Fixed CVE-2026-31774 in the Linux kernel.

### Security

Fixed CVE-2026-31781 in the Linux kernel.

### Security

Fixed CVE-2026-35385 and CVE-2026-35386 in net-misc/openssh.

### Security

Fixed CVE-2026-43012 in the Linux kernel.

### Security

Fixed CVE-2026-43013 in the Linux kernel.

### Security

Fixed CVE-2026-43016 in the Linux kernel.

### Security

Fixed CVE-2026-43024 in the Linux kernel.

### Security

Fixed CVE-2026-43026 in the Linux kernel.

### Security

Fixed CVE-2026-43027 in the Linux kernel.

### Security

Fixed CVE-2026-43028 in the Linux kernel.

### Security

Fixed CVE-2026-43030 in the Linux kernel.

### Security

Fixed CVE-2026-43035 in the Linux kernel.

### Security

Fixed CVE-2026-43037 in the Linux kernel.

### Security

Fixed CVE-2026-43038 in the Linux kernel.

### Security

Fixed CVE-2026-43040 in the Linux kernel.

### Security

Fixed CVE-2026-43043 in the Linux kernel.

### Security

Fixed CVE-2026-43057 in the Linux kernel.

### Security

Upgraded cos-gpu-installer to v2.6.8.

### Security

Upgraded dev-libs/libgcrypt to v1.10.4 to fix CVE-2026-41989.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250714 376068 -> 188034 250715 376068

### Change



### cos-121-18867-381-125

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.122](https://cos.googlesource.com/third_party/kernel/+/cb29612e10c383e119032dbb62243c2284a7a18d ) | v27.5.1 | v2.0.8 | [See List](https://storage.googleapis.com/cos-tools/18867.381.125/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-43284 (dirtyfrag) in the Linux kernel.

### Security

Fixed CVE-2026-31693 in the Linux kernel.

### Security

Fixed CVE-2026-31694 in the Linux kernel.

### Security

Fixed CVE-2026-31700 in the Linux kernel.

### Security

Fixed CVE-2026-31708 in the Linux kernel.

### Security

Fixed CVE-2026-31738 in the Linux kernel.

### Security

Fixed CVE-2026-31752 in the Linux kernel.

### Security

Fixed CVE-2026-31781 in the Linux kernel.

### Security

Fixed CVE-2026-43013 in the Linux kernel.

### Security

Fixed CVE-2026-43016 in the Linux kernel.

### Security

Fixed CVE-2026-43024 in the Linux kernel.

### Security

Fixed CVE-2026-43026 in the Linux kernel.

### Security

Fixed CVE-2026-43027 in the Linux kernel.

### Security

Fixed CVE-2026-43028 in the Linux kernel.

### Security

Fixed CVE-2026-43030 in the Linux kernel.

### Security

Fixed CVE-2026-43035 in the Linux kernel.

### Security

Fixed CVE-2026-43037 in the Linux kernel.

### Security

Fixed CVE-2026-43038 in the Linux kernel.

### Security

Fixed CVE-2026-43040 in the Linux kernel.

### Security

Fixed CVE-2026-43043 in the Linux kernel.

### Security

Fixed CVE-2026-43054 in the Linux kernel.

### Security

Fixed CVE-2026-43057 in the Linux kernel.

### Security

Upgraded dev-libs/libgcrypt to v1.10.4 to fix CVE-2026-41989.

### Change



### cos-117-18613-613-5

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.137](https://cos.googlesource.com/third_party/kernel/+/e416822ebf1c6b3a9c3304ba8d9903b55190df6d ) | v24.0.9 | v1.7.29 | [See List](https://storage.googleapis.com/cos-tools/18613.613.5/lakitu/gpu_driver_versions.textproto) |

### Announcement

This is an [LTS Refresh release.](https://docs.cloud.google.com/container-optimized-os/docs/concepts/versioning#lts_refresh_releases)

### Security

Fixed CVE-2026-43284 (dirtyfrag) in the Linux kernel.

### Fixed

Upgraded net-fs/cifs-utils to v7.5.

### Fixed

Upgraded sys-libs/talloc to v2.4.4.

### Fixed

Upgraded net-libs/libnetfilter\_conntrack to v1.1.1.

### Fixed

Upgraded net-libs/libtirpc to v1.3.7-r2.

### Fixed

Upgraded sys-apps/acl to v2.3.2-r3.

### Fixed

Upgraded sys-libs/libseccomp to v2.6.0-r3.

### Fixed

Upgraded sys-process/procps to v4.0.6.

### Security

Fixed CVE-2026-35385 in net-misc/openssh.

### Security

Upgraded dev-libs/libgcrypt to v1.10.4 to fix CVE-2026-41989.

### Change

Runtime sysctl changes:

* Added: net.ipv4.tcp\_pingpong\_thresh: 1

---
## 2026-05-07

### Change



### cos-113-18244-582-103

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.161](https://cos.googlesource.com/third_party/kernel/+/55acfaa0d8192e080417075465aaffd1f75df1a9 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.582.103/lakitu/gpu_driver_versions.textproto) |

### Announcement

Aggregate release notes.
Please check whether the types are correct.
Available types are:
breaking\_change|non\_breaking\_change|deprecation|feature|fix|security\_bulletin|service\_announcement|issue].
Please add another service\_announcement block if this is an LTS Refresh release.

### Security

Fixed CVE-2026-23411 in the Linux kernel.

### Security

Fixed CVE-2026-31738 in the Linux kernel.

### Security

Fixed CVE-2026-31752 in the Linux kernel.

### Security

Fixed CVE-2026-43013 in the Linux kernel.

### Security

Fixed CVE-2026-43024 in the Linux kernel.

### Security

Fixed CVE-2026-43026 in the Linux kernel.

### Security

Fixed CVE-2026-43027 in the Linux kernel.

### Security

Fixed CVE-2026-43028 in the Linux kernel.

### Security

Fixed CVE-2026-43030 in the Linux kernel.

### Security

Fixed CVE-2026-43035 in the Linux kernel.

### Security

Fixed CVE-2026-43037 in the Linux kernel.

### Security

Fixed CVE-2026-43038 in the Linux kernel.

### Security

Fixed CVE-2026-43040 in the Linux kernel.

### Security

Fixed CVE-2026-43043 in the Linux kernel.

### Security

Fixed CVE-2026-43054 in the Linux kernel.

### Security

Fixed CVE-2026-43057 in the Linux kernel.

### Change



### cos-121-18867-381-121

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.122](https://cos.googlesource.com/third_party/kernel/+/81a1a5c044b4f62bb492acb3dc787f12de339232 ) | v27.5.1 | v2.0.8 | [See List](https://storage.googleapis.com/cos-tools/18867.381.121/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-35385 in net-misc/openssh.

### Security

Upgraded cos-gpu-installer to v2.6.8.

---
## 2026-05-04

### Change



### cos-beta-129-19506-120-52

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.77](https://cos.googlesource.com/third_party/kernel/+/ab5449e6af743561ec3d078ea8fcec22a07d8e75 ) | v27.5.1 | v2.2.3 | [See List](https://storage.googleapis.com/cos-tools/19506.120.52/lakitu/gpu_driver_versions.textproto) |

### Feature

Added the cos\_kernel\_args tool that allows manipulating kernel command line arguments of a COS image.

### Fixed

Upgraded app-admin/sosreport to v4.11.1.

### Fixed

Upgraded app-shells/dash to v0.5.13.3.

### Security

Fixed CVE-2025-21709 in the Linux kernel.

### Security

Fixed CVE-2025-22116 in the Linux kernel.

### Security

Fixed CVE-2025-39764 in the Linux kernel.

### Security

Fixed CVE-2025-40135 in the Linux kernel.

### Security

Fixed CVE-2025-68239 in the Linux kernel.

### Security

Fixed CVE-2025-71161 in the Linux kernel.

### Security

Fixed CVE-2026-23004 in the Linux kernel.

### Security

Fixed CVE-2026-23138 in the Linux kernel.

### Security

Fixed CVE-2026-23157 in the Linux kernel.

### Security

Fixed CVE-2026-23245 in the Linux kernel.

### Security

Fixed CVE-2026-23277 in the Linux kernel.

### Security

Fixed CVE-2026-23368 in the Linux kernel.

### Security

Fixed CVE-2026-23374 in the Linux kernel.

### Security

Fixed CVE-2026-23441 in the Linux kernel.

### Security

Fixed CVE-2026-23442 in the Linux kernel.

### Security

Fixed CVE-2026-31532 in the Linux kernel.

### Security

Fixed CVE-2026-31546 in the Linux kernel.

### Security

Fixed CVE-2026-31554 in the Linux kernel.

### Security

Fixed CVE-2026-31555 in the Linux kernel.

### Security

Fixed CVE-2026-31557 in the Linux kernel.

### Security

Fixed CVE-2026-31561 in the Linux kernel.

### Security

Fixed CVE-2026-31580 in the Linux kernel.

### Security

Fixed CVE-2026-31586 in the Linux kernel.

### Security

Fixed CVE-2026-31588 in the Linux kernel.

### Security

Fixed CVE-2026-31628 in the Linux kernel.

### Security

Fixed CVE-2026-31647 in the Linux kernel.

### Security

Fixed CVE-2026-31648 in the Linux kernel.

### Security

Fixed CVE-2026-31664 in the Linux kernel.

### Security

Fixed CVE-2026-31665 in the Linux kernel.

### Security

Fixed CVE-2026-31667 in the Linux kernel.

### Security

Fixed CVE-2026-31671 in the Linux kernel.

### Security

Fixed CVE-2026-31673 in the Linux kernel.

### Security

Fixed CVE-2026-31675 in the Linux kernel.

### Security

Fixed CVE-2026-31677 in the Linux kernel.

### Security

Fixed CVE-2026-31680 in the Linux kernel.

### Security

Fixed CVE-2026-31681 in the Linux kernel.

### Security

Fixed CVE-2026-31682 in the Linux kernel.

### Security

Upgraded dev-libs/openssl to v3.5.6 to fix CVE-2026-28387,
CVE-2026-28388,CVE-2026-28389,CVE-2026-28390,CVE-2026-31790.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250714 376068 -> 188034 250715 376068

### Change



### cos-125-19216-220-185

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.68](https://cos.googlesource.com/third_party/kernel/+/6c4905f5e0a57864e8f8d2792397d30065f6ba4b ) | v27.5.1 | v2.1.7 | [See List](https://storage.googleapis.com/cos-tools/19216.220.185/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-39764 in the Linux kernel.

### Security

Fixed CVE-2025-68239 in the Linux kernel.

### Security

Fixed CVE-2025-71161 in the Linux kernel.

### Security

Fixed CVE-2026-23004 in the Linux kernel.

### Security

Fixed CVE-2026-23138 in the Linux kernel.

### Security

Fixed CVE-2026-23157 in the Linux kernel.

### Security

Fixed CVE-2026-23277 in the Linux kernel.

### Security

Fixed CVE-2026-23375 in the Linux kernel.

### Security

Fixed CVE-2026-23391 in the Linux kernel.

### Security

Fixed CVE-2026-23401 in the Linux kernel.

### Security

Fixed CVE-2026-23417 in the Linux kernel.

### Security

Fixed CVE-2026-23439 in the Linux kernel.

### Security

Fixed CVE-2026-23458 in the Linux kernel.

### Security

Fixed CVE-2026-31403 in the Linux kernel.

### Security

Fixed CVE-2026-31546 in the Linux kernel.

### Security

Fixed CVE-2026-31554 in the Linux kernel.

### Security

Fixed CVE-2026-31555 in the Linux kernel.

### Security

Fixed CVE-2026-31561 in the Linux kernel.

### Security

Fixed CVE-2026-31590 in the Linux kernel.

### Security

Fixed CVE-2026-31593 in the Linux kernel.

### Security

Fixed CVE-2026-31614 in the Linux kernel.

### Security

Fixed CVE-2026-31628 in the Linux kernel.

### Security

Fixed CVE-2026-31647 in the Linux kernel.

### Security

Fixed CVE-2026-31665 in the Linux kernel.

### Security

Fixed CVE-2026-31671 in the Linux kernel.

### Security

Fixed CVE-2026-31673 in the Linux kernel.

### Security

Fixed CVE-2026-31675 in the Linux kernel.

### Security

Fixed CVE-2026-31677 in the Linux kernel.

### Security

Fixed CVE-2026-31680 in the Linux kernel.

### Security

Fixed CVE-2026-31681 in the Linux kernel.

### Security

Fixed CVE-2026-31682 in the Linux kernel.

### Security

Fixed CVE-2026-31688 in the Linux kernel.

### Security

Upgraded dev-libs/openssl to v3.5.6 to fix CVE-2026-28387,
CVE-2026-28388,CVE-2026-28389,CVE-2026-28390,CVE-2026-31790.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250715 376068 -> 188034 250714 376068

### Change



### cos-113-18244-582-100

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.161](https://cos.googlesource.com/third_party/kernel/+/2e246cc16ea70388d1ce7be1ce694805ccb64d3f ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.582.100/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded app-shells/dash to v0.5.13.3.

### Fixed

Upgraded sys-process/lsof to v4.99.6.

### Security

Fixed CVE-2025-37980 in the Linux kernel.

### Security

Fixed CVE-2026-23268 in the Linux kernel.

### Security

Fixed CVE-2026-23269 in the Linux kernel.

### Security

Fixed CVE-2026-23403 in the Linux kernel.

### Security

Fixed CVE-2026-23404 in the Linux kernel.

### Security

Fixed CVE-2026-23405 in the Linux kernel.

### Security

Fixed CVE-2026-23406 in the Linux kernel.

### Security

Fixed CVE-2026-23407 in the Linux kernel.

### Security

Fixed CVE-2026-23408 in the Linux kernel.

### Security

Fixed CVE-2026-23409 in the Linux kernel.

### Security

Fixed CVE-2026-23410 in the Linux kernel.

### Security

Fixed CVE-2026-31446 in the Linux kernel.

### Security

Fixed CVE-2026-31447 in the Linux kernel.

### Security

Fixed CVE-2026-31452 in the Linux kernel.

### Security

Fixed CVE-2026-31453 in the Linux kernel.

### Security

Fixed CVE-2026-31454 in the Linux kernel.

### Security

Fixed CVE-2026-31466 in the Linux kernel.

### Security

Fixed CVE-2026-31469 in the Linux kernel.

### Security

Fixed CVE-2026-31496 in the Linux kernel.

### Security

Fixed CVE-2026-31515 in the Linux kernel.

### Security

Fixed CVE-2026-31521 in the Linux kernel.

### Security

Fixed CVE-2026-31523 in the Linux kernel.

### Security

Fixed CVE-2026-31546 in the Linux kernel.

### Security

Fixed CVE-2026-31555 in the Linux kernel.

### Security

Fixed CVE-2026-31664 in the Linux kernel.

### Security

Fixed CVE-2026-31665 in the Linux kernel.

### Security

Fixed CVE-2026-31667 in the Linux kernel.

### Security

Fixed CVE-2026-31671 in the Linux kernel.

### Security

Fixed CVE-2026-31680 in the Linux kernel.

### Security

Fixed CVE-2026-31682 in the Linux kernel.

### Security

Fixed KCTF-42156f9 in the Linux kernel.

### Security

Fixed KCTF-a9b8b18 in the Linux kernel.

### Change



### cos-121-18867-381-118

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.122](https://cos.googlesource.com/third_party/kernel/+/81a1a5c044b4f62bb492acb3dc787f12de339232 ) | v27.5.1 | v2.0.8 | [See List](https://storage.googleapis.com/cos-tools/18867.381.118/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded app-admin/sosreport to v4.11.1.

### Fixed

Upgraded app-shells/dash to v0.5.13.3.

### Fixed

Upgraded sys-apps/makedumpfile to v1.7.9.

### Security

Fixed CVE-2025-22125 in the Linux kernel.

### Security

Fixed CVE-2026-23255 in the Linux kernel.

### Security

Fixed CVE-2026-23302 in the Linux kernel.

### Security

Fixed CVE-2026-23374 in the Linux kernel.

### Security

Fixed CVE-2026-23399 in the Linux kernel.

### Security

Fixed CVE-2026-23442 in the Linux kernel.

### Security

Fixed CVE-2026-31407 in the Linux kernel.

### Security

Fixed CVE-2026-31429 in the Linux kernel.

### Security

Fixed CVE-2026-31555 in the Linux kernel.

### Security

Fixed CVE-2026-31628 in the Linux kernel.

### Security

Fixed CVE-2026-31648 in the Linux kernel.

### Security

Fixed CVE-2026-31664 in the Linux kernel.

### Security

Fixed CVE-2026-31665 in the Linux kernel.

### Security

Fixed CVE-2026-31671 in the Linux kernel.

### Security

Fixed CVE-2026-31673 in the Linux kernel.

### Security

Fixed CVE-2026-31675 in the Linux kernel.

### Security

Fixed CVE-2026-31680 in the Linux kernel.

### Security

Fixed CVE-2026-31681 in the Linux kernel.

### Security

Fixed CVE-2026-31682 in the Linux kernel.

### Security

Fixed CVE-2026-31688 in the Linux kernel.

### Security

Upgraded openssl to v3.0.20 to fix CVE-2026-28387,
CVE-2026-28388,CVE-2026-28389,CVE-2026-28390,CVE-2026-31790.

### Change



### cos-117-18613-534-110

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.123](https://cos.googlesource.com/third_party/kernel/+/3805daa9d669b5d7a32bf0655bc3bc8abb66eeb2 ) | v24.0.9 | v1.7.29 | [See List](https://storage.googleapis.com/cos-tools/18613.534.110/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded app-shells/dash to v0.5.13.3.

### Fixed

Upgraded sys-apps/makedumpfile to v1.7.9.

### Security

Fixed CVE-2025-22125 in the Linux kernel.

### Security

Fixed CVE-2026-23255 in the Linux kernel.

### Security

Fixed CVE-2026-23302 in the Linux kernel.

### Security

Fixed CVE-2026-23374 in the Linux kernel.

### Security

Fixed CVE-2026-23399 in the Linux kernel.

### Security

Fixed CVE-2026-31407 in the Linux kernel.

### Security

Fixed CVE-2026-31429 in the Linux kernel.

### Security

Fixed CVE-2026-31546 in the Linux kernel.

### Security

Fixed CVE-2026-31555 in the Linux kernel.

### Security

Fixed CVE-2026-31628 in the Linux kernel.

### Security

Fixed CVE-2026-31648 in the Linux kernel.

### Security

Fixed CVE-2026-31664 in the Linux kernel.

### Security

Fixed CVE-2026-31665 in the Linux kernel.

### Security

Fixed CVE-2026-31667 in the Linux kernel.

### Security

Fixed CVE-2026-31671 in the Linux kernel.

### Security

Fixed CVE-2026-31673 in the Linux kernel.

### Security

Fixed CVE-2026-31680 in the Linux kernel.

### Security

Fixed CVE-2026-31681 in the Linux kernel.

### Security

Fixed CVE-2026-31682 in the Linux kernel.

### Security

Fixed CVE-2026-31688 in the Linux kernel.

### Security

Upgraded openssl to v3.0.20 to fix CVE-2026-28387,
CVE-2026-28388,CVE-2026-28389,CVE-2026-28390,CVE-2026-31790.

---
## 2026-05-01

### Change



### cos-beta-129-19506-120-44

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.77](https://cos.googlesource.com/third_party/kernel/+/8656d3e850e89f3430c31b56ebae60096f99a71b ) | v27.5.1 | v2.2.3 | [See List](https://storage.googleapis.com/cos-tools/19506.120.44/lakitu/gpu_driver_versions.textproto) |

### Change

Added support for the R595 Nvidia driver production branch.

### Change

Made it so that /etc/machine-id is mounted with noexec, nosuid, and nodev.

### Feature

Enabled CONFIG\_SCHED\_CLASS\_EXT and CONFIG\_EXT\_GROUP\_SCHED.

### Fixed

Added support for NVIDIA drivers v580.126.16 and v580.126.20.

### Fixed

Fixed KCTF-42156f9 in the Linux kernel.

### Fixed

Fixed an ext4/jbd2 performance regression on CPU Node.

### Fixed

Optimized IOMMU reference counting using atomic64\_inc\_return().

### Fixed

Serialized sequence allocation to prevent timeouts during
concurrent TLB invalidations.

### Fixed

Upgraded sys-apps/makedumpfile to v1.7.9.

### Security

Fixed CVE-2026-23276 in the Linux kernel.

### Security

Fixed CVE-2026-23375 in the Linux kernel.

### Security

Fixed CVE-2026-23391 in the Linux kernel.

### Security

Fixed CVE-2026-23397 in the Linux kernel.

### Security

Fixed CVE-2026-23398 in the Linux kernel.

### Security

Fixed CVE-2026-23399 in the Linux kernel.

### Security

Fixed CVE-2026-23401 in the Linux kernel.

### Security

Fixed CVE-2026-23412 in the Linux kernel.

### Security

Fixed CVE-2026-23413 in the Linux kernel.

### Security

Fixed CVE-2026-23414 in the Linux kernel.

### Security

Fixed CVE-2026-23417 in the Linux kernel.

### Security

Fixed CVE-2026-23439 in the Linux kernel.

### Security

Fixed CVE-2026-23449 in the Linux kernel.

### Security

Fixed CVE-2026-23452 in the Linux kernel.

### Security

Fixed CVE-2026-23455 in the Linux kernel.

### Security

Fixed CVE-2026-23456 in the Linux kernel.

### Security

Fixed CVE-2026-23457 in the Linux kernel.

### Security

Fixed CVE-2026-23465 in the Linux kernel.

### Security

Fixed CVE-2026-23471 in the Linux kernel.

### Security

Fixed CVE-2026-31392 in the Linux kernel.

### Security

Fixed CVE-2026-31400 in the Linux kernel.

### Security

Fixed CVE-2026-31402 in the Linux kernel.

### Security

Fixed CVE-2026-31403 in the Linux kernel.

### Security

Fixed CVE-2026-31406 in the Linux kernel.

### Security

Fixed CVE-2026-31407 in the Linux kernel.

### Security

Fixed CVE-2026-31413 in the Linux kernel.

### Security

Fixed CVE-2026-31414 in the Linux kernel.

### Security

Fixed CVE-2026-31415 in the Linux kernel.

### Security

Fixed CVE-2026-31416 in the Linux kernel.

### Security

Fixed CVE-2026-31418 in the Linux kernel.

### Security

Fixed CVE-2026-31421 in the Linux kernel.

### Security

Fixed CVE-2026-31423 in the Linux kernel.

### Security

Fixed CVE-2026-31424 in the Linux kernel.

### Security

Fixed CVE-2026-31426 in the Linux kernel.

### Security

Fixed CVE-2026-31427 in the Linux kernel.

### Security

Fixed CVE-2026-31428 in the Linux kernel.

### Security

Fixed CVE-2026-31431 (copy.fail) in the Linux kernel.

### Security

Fixed CVE-2026-31434 in the Linux kernel.

### Security

Fixed CVE-2026-31438 in the Linux kernel.

### Security

Fixed CVE-2026-31446 in the Linux kernel.

### Security

Fixed CVE-2026-31447 in the Linux kernel.

### Security

Fixed CVE-2026-31448 in the Linux kernel.

### Security

Fixed CVE-2026-31449 in the Linux kernel.

### Security

Fixed CVE-2026-31450 in the Linux kernel.

### Security

Fixed CVE-2026-31451 in the Linux kernel.

### Security

Fixed CVE-2026-31452 in the Linux kernel.

### Security

Fixed CVE-2026-31453 in the Linux kernel.

### Security

Fixed CVE-2026-31454 in the Linux kernel.

### Security

Fixed CVE-2026-31455 in the Linux kernel.

### Security

Fixed CVE-2026-31466 in the Linux kernel.

### Security

Fixed CVE-2026-31469 in the Linux kernel.

### Security

Fixed CVE-2026-31495 in the Linux kernel.

### Security

Fixed CVE-2026-31496 in the Linux kernel.

### Security

Fixed CVE-2026-31515 in the Linux kernel.

### Security

Fixed CVE-2026-31516 in the Linux kernel.

### Security

Fixed CVE-2026-31519 in the Linux kernel.

### Security

Fixed CVE-2026-31521 in the Linux kernel.

### Security

Fixed CVE-2026-31523 in the Linux kernel.

### Security

Fixed CVE-2026-31525 in the Linux kernel.

### Security

Fixed CVE-2026-31528 in the Linux kernel.

### Security

Fixed CVE-2026-31531 in the Linux kernel.

### Security

Fixed CVE-2026-32280, CVE-2026-32281, CVE-2026-32283,
CVE-2026-27140, CVE-2026-27144 in dev-lang/go.

### Security

Fixed CVE-2026-34743 in app-arch/xz-utils.

### Security

Fixed CVE-2026-4046 in sys-libs/glibc.

### Security

Fixed KCTF-42156f9 in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250715 376068 -> 188034 250714 376068

### Change



### cos-125-19216-220-180

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.68](https://cos.googlesource.com/third_party/kernel/+/62c8397822908f2ff448fcb9691e81a9902dfc8b ) | v27.5.1 | v2.1.7 | [See List](https://storage.googleapis.com/cos-tools/19216.220.180/lakitu/gpu_driver_versions.textproto) |

### Change

Made it so that /etc/machine-id is mounted with noexec, nosuid, and nodev.

### Fixed

Fixed an ext4/jbd2 performance regression on CPU Node.

### Fixed

Optimized IOMMU reference counting using atomic64\_inc\_return().

### Fixed

Serialized sequence allocation to prevent timeouts during
concurrent TLB invalidations.

### Security

Fixed CVE-2026-31431 (copy.fail) in the Linux kernel.

### Security

Fixed CVE-2026-31664 in the Linux kernel.

### Change



### cos-121-18867-381-113

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.122](https://cos.googlesource.com/third_party/kernel/+/7241a904e8946d8c3871ed01783d66bcad649023 ) | v27.5.1 | v2.0.8 | [See List](https://storage.googleapis.com/cos-tools/18867.381.113/lakitu/gpu_driver_versions.textproto) |

### Fixed

Optimized IOMMU reference counting using atomic64\_inc\_return().

### Fixed

Serialized sequence allocation to prevent timeouts during
concurrent TLB invalidations.

### Security

Fixed CVE-2026-31431 (copy.fail) in the Linux kernel.

### Security

Fixed CVE-2026-31454 in the Linux kernel.

### Security

Fixed CVE-2026-31546 in the Linux kernel.

### Security

Fixed CVE-2026-31667 in the Linux kernel.

### Change



### cos-117-18613-534-106

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.123](https://cos.googlesource.com/third_party/kernel/+/4b597462e86bbce53ec5e8a8e452751b7c8617c2 ) | v24.0.9 | v1.7.29 | [See List](https://storage.googleapis.com/cos-tools/18613.534.106/lakitu/gpu_driver_versions.textproto) |

### Fixed

Optimized IOMMU reference counting using atomic64\_inc\_return().

### Fixed

Serialized sequence allocation to prevent timeouts during
concurrent TLB invalidations.

### Security

Fixed CVE-2026-31431 (copy.fail) in the Linux kernel.

---
## 2026-04-28

### Change



### cos-125-19216-220-174

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.68](https://cos.googlesource.com/third_party/kernel/+/86ce3b3fe7e3b54c836775f62acff9f5218e166e ) | v27.5.1 | v2.1.7 | [See List](https://storage.googleapis.com/cos-tools/19216.220.174/lakitu/gpu_driver_versions.textproto) |

### Change

Added support for the R595 Nvidia driver production branch.

### Fixed

Added support for NVIDIA drivers v580.126.16 and v580.126.20.

### Fixed

Fixed KCTF-42156f9 in the Linux kernel.

### Fixed

Upgraded app-admin/sosreport to v4.11.1.

### Fixed

Upgraded app-shells/dash to v0.5.13.3.

### Fixed

Upgraded sys-apps/makedumpfile to v1.7.9.

### Security

Fixed CVE-2025-22116 in the Linux kernel.

### Security

Fixed CVE-2025-40135 in the Linux kernel.

### Security

Fixed CVE-2025-70873 in dev-db/sqlite.

### Security

Fixed CVE-2026-23245 in the Linux kernel.

### Security

Fixed CVE-2026-23255 in the Linux kernel.

### Security

Fixed CVE-2026-23276 in the Linux kernel.

### Security

Fixed CVE-2026-23302 in the Linux kernel.

### Security

Fixed CVE-2026-23368 in the Linux kernel.

### Security

Fixed CVE-2026-23374 in the Linux kernel.

### Security

Fixed CVE-2026-23397 in the Linux kernel.

### Security

Fixed CVE-2026-23398 in the Linux kernel.

### Security

Fixed CVE-2026-23399 in the Linux kernel.

### Security

Fixed CVE-2026-23412 in the Linux kernel.

### Security

Fixed CVE-2026-23413 in the Linux kernel.

### Security

Fixed CVE-2026-23441 in the Linux kernel.

### Security

Fixed CVE-2026-23442 in the Linux kernel.

### Security

Fixed CVE-2026-23449 in the Linux kernel.

### Security

Fixed CVE-2026-23452 in the Linux kernel.

### Security

Fixed CVE-2026-23455 in the Linux kernel.

### Security

Fixed CVE-2026-23456 in the Linux kernel.

### Security

Fixed CVE-2026-23457 in the Linux kernel.

### Security

Fixed CVE-2026-23465 in the Linux kernel.

### Security

Fixed CVE-2026-23471 in the Linux kernel.

### Security

Fixed CVE-2026-31392 in the Linux kernel.

### Security

Fixed CVE-2026-31400 in the Linux kernel.

### Security

Fixed CVE-2026-31402 in the Linux kernel.

### Security

Fixed CVE-2026-31406 in the Linux kernel.

### Security

Fixed CVE-2026-31407 in the Linux kernel.

### Security

Fixed CVE-2026-31414 in the Linux kernel.

### Security

Fixed CVE-2026-31415 in the Linux kernel.

### Security

Fixed CVE-2026-31416 in the Linux kernel.

### Security

Fixed CVE-2026-31418 in the Linux kernel.

### Security

Fixed CVE-2026-31421 in the Linux kernel.

### Security

Fixed CVE-2026-31423 in the Linux kernel.

### Security

Fixed CVE-2026-31424 in the Linux kernel.

### Security

Fixed CVE-2026-31426 in the Linux kernel.

### Security

Fixed CVE-2026-31427 in the Linux kernel.

### Security

Fixed CVE-2026-31428 in the Linux kernel.

### Security

Fixed CVE-2026-31434 in the Linux kernel.

### Security

Fixed CVE-2026-31438 in the Linux kernel.

### Security

Fixed CVE-2026-31446 in the Linux kernel.

### Security

Fixed CVE-2026-31447 in the Linux kernel.

### Security

Fixed CVE-2026-31448 in the Linux kernel.

### Security

Fixed CVE-2026-31449 in the Linux kernel.

### Security

Fixed CVE-2026-31450 in the Linux kernel.

### Security

Fixed CVE-2026-31451 in the Linux kernel.

### Security

Fixed CVE-2026-31452 in the Linux kernel.

### Security

Fixed CVE-2026-31453 in the Linux kernel.

### Security

Fixed CVE-2026-31454 in the Linux kernel.

### Security

Fixed CVE-2026-31455 in the Linux kernel.

### Security

Fixed CVE-2026-31466 in the Linux kernel.

### Security

Fixed CVE-2026-31469 in the Linux kernel.

### Security

Fixed CVE-2026-31495 in the Linux kernel.

### Security

Fixed CVE-2026-31496 in the Linux kernel.

### Security

Fixed CVE-2026-31515 in the Linux kernel.

### Security

Fixed CVE-2026-31516 in the Linux kernel.

### Security

Fixed CVE-2026-31519 in the Linux kernel.

### Security

Fixed CVE-2026-31521 in the Linux kernel.

### Security

Fixed CVE-2026-31523 in the Linux kernel.

### Security

Fixed CVE-2026-31525 in the Linux kernel.

### Security

Fixed CVE-2026-31528 in the Linux kernel.

### Security

Fixed CVE-2026-31531 in the Linux kernel.

### Security

Fixed CVE-2026-31557 in the Linux kernel.

### Security

Fixed CVE-2026-31648 in the Linux kernel.

### Security

Fixed CVE-2026-31667 in the Linux kernel.

### Security

Fixed CVE-2026-32280, CVE-2026-32281, CVE-2026-32283,
CVE-2026-27140, CVE-2026-27144 in dev-lang/go.

### Security

Fixed CVE-2026-34743 in app-arch/xz-utils.

### Security

Fixed CVE-2026-4046 in sys-libs/glibc.

### Security

Fixed KCTF-42156f9 in the Linux kernel.

### Change



### cos-121-18867-381-106

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.122](https://cos.googlesource.com/third_party/kernel/+/cce81d8ec032eaf4a27103743c3106ca5c4f14ec ) | v27.5.1 | v2.0.8 | [See List](https://storage.googleapis.com/cos-tools/18867.381.106/lakitu/gpu_driver_versions.textproto) |

### Fixed

Added support for NVIDIA drivers v580.126.16 and v580.126.20.

### Security

Fixed CVE-2025-70873 in dev-db/sqlite.

### Security

Fixed CVE-2026-31430 in the Linux kernel.

### Security

Fixed CVE-2026-31446 in the Linux kernel.

### Security

Fixed CVE-2026-31447 in the Linux kernel.

### Security

Fixed CVE-2026-31450 in the Linux kernel.

### Security

Fixed CVE-2026-31451 in the Linux kernel.

### Security

Fixed CVE-2026-31452 in the Linux kernel.

### Security

Fixed CVE-2026-31453 in the Linux kernel.

### Security

Fixed CVE-2026-31455 in the Linux kernel.

### Security

Fixed CVE-2026-31466 in the Linux kernel.

### Security

Fixed CVE-2026-31469 in the Linux kernel.

### Security

Fixed CVE-2026-31495 in the Linux kernel.

### Security

Fixed CVE-2026-31496 in the Linux kernel.

### Security

Fixed CVE-2026-31515 in the Linux kernel.

### Security

Fixed CVE-2026-31521 in the Linux kernel.

### Security

Fixed CVE-2026-31523 in the Linux kernel.

### Security

Fixed CVE-2026-31525 in the Linux kernel.

### Security

Fixed CVE-2026-32280, CVE-2026-32281, CVE-2026-32283,
CVE-2026-27140, CVE-2026-27144 in dev-lang/go.

### Security

Fixed CVE-2026-34743 in app-arch/xz-utils.

### Security

Fixed KCTF-42156f9 in the Linux kernel.

### Change



### cos-117-18613-534-104

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.123](https://cos.googlesource.com/third_party/kernel/+/6d5420309dd6902776517e31546fbd26337d2819 ) | v24.0.9 | v1.7.29 | [See List](https://storage.googleapis.com/cos-tools/18613.534.104/lakitu/gpu_driver_versions.textproto) |

### Fixed

Added support for NVIDIA drivers v580.126.16 and v580.126.20.

### Security

Fixed CVE-2025-70873 in dev-db/sqlite.

### Security

Fixed CVE-2026-31430 in the Linux kernel.

### Security

Fixed CVE-2026-31446 in the Linux kernel.

### Security

Fixed CVE-2026-31447 in the Linux kernel.

### Security

Fixed CVE-2026-31450 in the Linux kernel.

### Security

Fixed CVE-2026-31451 in the Linux kernel.

### Security

Fixed CVE-2026-31452 in the Linux kernel.

### Security

Fixed CVE-2026-31453 in the Linux kernel.

### Security

Fixed CVE-2026-31454 in the Linux kernel.

### Security

Fixed CVE-2026-31455 in the Linux kernel.

### Security

Fixed CVE-2026-31466 in the Linux kernel.

### Security

Fixed CVE-2026-31469 in the Linux kernel.

### Security

Fixed CVE-2026-31495 in the Linux kernel.

### Security

Fixed CVE-2026-31496 in the Linux kernel.

### Security

Fixed CVE-2026-31515 in the Linux kernel.

### Security

Fixed CVE-2026-31521 in the Linux kernel.

### Security

Fixed CVE-2026-31523 in the Linux kernel.

### Security

Fixed CVE-2026-31525 in the Linux kernel.

### Security

Fixed CVE-2026-32280, CVE-2026-32281, CVE-2026-32283,
CVE-2026-27140, CVE-2026-27144 in dev-lang/go.

### Security

Fixed CVE-2026-34743 in app-arch/xz-utils.

---
## 2026-04-27

### Change



### cos-121-18867-381-95

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.122](https://cos.googlesource.com/third_party/kernel/+/e0aeb6772ffabffa654fb3039d17167686a5d4b6 ) | v27.5.1 | v2.0.8 | [See List](https://storage.googleapis.com/cos-tools/18867.381.95/lakitu/gpu_driver_versions.textproto) |

### Fixed

Resolved an issue that could cause soft lockups
in stressed environments when iommu.strict=1.

### Fixed

Upgraded app-admin/node-problem-detector to v0.8.25.

### Fixed

Upgraded sys-apps/hwdata to v0.401.

### Fixed

Upgraded sys-process/lsof to v4.99.6.

### Fixed

Upgraded virtual/logger to v0-r3.

### Security

Fixed CVE-2026-0994 in dev-libs/protobuf.

### Security

Fixed CVE-2026-31414 in the Linux kernel.

### Security

Fixed CVE-2026-31415 in the Linux kernel.

### Security

Fixed CVE-2026-31416 in the Linux kernel.

### Security

Fixed CVE-2026-31418 in the Linux kernel.

### Security

Fixed CVE-2026-31421 in the Linux kernel.

### Security

Fixed CVE-2026-31423 in the Linux kernel.

### Security

Fixed CVE-2026-31424 in the Linux kernel.

### Security

Fixed CVE-2026-31426 in the Linux kernel.

### Security

Fixed CVE-2026-31427 in the Linux kernel.

### Security

Fixed CVE-2026-31428 in the Linux kernel.

### Security

Fixed CVE-2026-35414 in net-misc/openssh.

### Security

Fixed CVE-2026-4046 in sys-libs/glibc.

### Security

Fixed CVE-2026-4437,CVE-2026-4438 in sys-libs/glibc.

### Security

Fixed KCTF-a9b8b18 in the Linux kernel.

### Security

Upgraded containerd to v2.0.8. This fixes CVE-2026-35469.

### Change



### cos-117-18613-534-95

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.123](https://cos.googlesource.com/third_party/kernel/+/db065d1e581611d7f1ef1451eb2d54ed3e1e43bc ) | v24.0.9 | v1.7.29 | [See List](https://storage.googleapis.com/cos-tools/18613.534.95/lakitu/gpu_driver_versions.textproto) |

### Fixed

Resolved an issue that could cause soft lockups
in stressed environments when iommu.strict=1

### Fixed

Upgraded app-admin/node-problem-detector to v0.8.25.

### Fixed

Upgraded sys-process/lsof to v4.99.6.

### Security

Fixed CVE-2026-0994 in dev-libs/protobuf.

### Security

Fixed CVE-2026-31414 in the Linux kernel.

### Security

Fixed CVE-2026-31415 in the Linux kernel.

### Security

Fixed CVE-2026-31416 in the Linux kernel.

### Security

Fixed CVE-2026-31418 in the Linux kernel.

### Security

Fixed CVE-2026-31421 in the Linux kernel.

### Security

Fixed CVE-2026-31423 in the Linux kernel.

### Security

Fixed CVE-2026-31424 in the Linux kernel.

### Security

Fixed CVE-2026-31426 in the Linux kernel.

### Security

Fixed CVE-2026-31427 in the Linux kernel.

### Security

Fixed CVE-2026-31428 in the Linux kernel.

### Security

Fixed CVE-2026-35414 in net-misc/openssh.

### Security

Fixed CVE-2026-4046 in sys-libs/glibc.

### Security

Fixed CVE-2026-4437,CVE-2026-4438 in sys-libs/glibc.

### Security

Fixed KCTF-42156f9 in the Linux kernel.

### Security

Fixed KCTF-a9b8b18 in the Linux kernel.

### Security

Updated spdystream to v0.5.1 for containerd. This fixed CVE-2026-35469.

### Change



### cos-113-18244-582-86

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.161](https://cos.googlesource.com/third_party/kernel/+/5b7904f18e1dfecfd30cf5076f57f302029b6404 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.582.86/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-0994 in dev-libs/protobuf.

### Security

Fixed CVE-2026-23360 in the Linux kernel.

### Security

Fixed CVE-2026-23401 in the Linux kernel.

### Security

Fixed CVE-2026-23414 in the Linux kernel.

### Security

Fixed CVE-2026-31414 in the Linux kernel.

### Security

Fixed CVE-2026-31415 in the Linux kernel.

### Security

Fixed CVE-2026-31416 in the Linux kernel.

### Security

Fixed CVE-2026-31418 in the Linux kernel.

### Security

Fixed CVE-2026-31421 in the Linux kernel.

### Security

Fixed CVE-2026-31423 in the Linux kernel.

### Security

Fixed CVE-2026-31424 in the Linux kernel.

### Security

Fixed CVE-2026-31427 in the Linux kernel.

### Security

Fixed CVE-2026-31428 in the Linux kernel.

### Security

Updated spdystream to v0.5.1 for containerd. This fixed CVE-2026-35469.

### Change



### cos-125-19216-220-150

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.68](https://cos.googlesource.com/third_party/kernel/+/290dd196f19720702d0837eb8c03202d0f63b7ef ) | v27.5.1 | v2.1.7 | [See List](https://storage.googleapis.com/cos-tools/19216.220.150/lakitu/gpu_driver_versions.textproto) |

### Fixed

Resolved an issue that could cause soft lockups
in stressed environments when iommu.strict=1

### Fixed

Upgraded app-shells/dash to v0.5.13.2.

### Fixed

Upgraded sys-libs/libseccomp to v2.6.0-r3.

### Fixed

Upgraded sys-process/lsof to v4.99.6.

### Security

Fixed CVE-2026-0994 in dev-libs/protobuf.

### Security

Fixed CVE-2026-35414 in net-misc/openssh.

### Security

Fixed CVE-2026-4437,CVE-2026-4438 in sys-libs/glibc.

### Security

Fixed KCTF-7e3955b in the Linux kernel.

### Security

Fixed KCTF-a9b8b18 in the Linux kernel.

### Security

Upgraded containerd to v2.1.7. This fixes CVE-2026-35469.

### Change



### cos-beta-129-19506-120-15

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.77](https://cos.googlesource.com/third_party/kernel/+/494b0342b38b614242985fa139fc510253b3b81f ) | v27.5.1 | v2.2.3 | [See List](https://storage.googleapis.com/cos-tools/19506.120.15/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded app-admin/fluent-bit to v4.2.4.

### Fixed

Upgraded sys-apps/pv to v1.10.4.

### Fixed

Upgraded sys-process/lsof to v4.99.6.

### Security

Fixed CVE-2026-0994 in dev-libs/protobuf.

### Security

Fixed CVE-2026-35414 in net-misc/openssh.

### Security

Fixed CVE-2026-4437,CVE-2026-4438 in sys-libs/glibc.

### Security

Fixed KCTF-7e3955b in the Linux kernel.

### Security

Fixed KCTF-a9b8b18 in the Linux kernel.

### Security

Upgrdaed containerd to v2.2.3. This fixes CVE-2026-35469.

---
## 2026-04-13

### Change



### cos-beta-129-19506-0-140

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.77](https://cos.googlesource.com/third_party/kernel/+/3dee22804a41a202d6d8646c9504236d05170730 ) | v27.5.1 | v2.2.2 | [See List](https://storage.googleapis.com/cos-tools/19506.0.140/lakitu/gpu_driver_versions.textproto) |

### Change



### cos-dev-133-19700-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.77](https://cos.googlesource.com/third_party/kernel/+/e1d779f9a514b8e89a4661da858601d143841c0c ) | v27.5.1 | v2.2.1 | [See List](https://storage.googleapis.com/cos-tools/19700.0.0/lakitu/gpu_driver_versions.textproto) |

### Announcement

This is an [LTS Refresh release.](https://docs.cloud.google.com/container-optimized-os/docs/concepts/versioning#lts_refresh_releases)

### Change

Added support for 8th generation TPU devices.

### Change

Fixed CVE-2026-33997 and CVE-2026-34040 in Docker.

### Feature

Changed default sysctl networking values on A4x-max machine type only.

### Change

Upgraded sys-apps/iproute2 to version 6.18.0.

### Feature

Reverted iproute2 to v5.16.0.

### Feature

Changed default sysctl networking values on A4x-max machine type only.

### Fixed

Upgraded app-arch/unzip to v6.0\_p29-r2.

### Feature

Reverted iproute2 to v5.16.0.

### Fixed

Upgraded app-containers/cni-plugins to v1.9.1.

### Fixed

Fixed a kernel panic in virtio\_pci teardown when virtual queues are conditionally skipped.

### Fixed

Upgraded app-shells/dash to v0.5.13.2.

### Fixed

Upgraded net-misc/rsync to v3.4.1-r3.

### Fixed

Upgraded sys-apps/hwdata to v0.401.

### Fixed

Upgraded sys-apps/pv to v1.10.4.

### Fixed

Upgraded sys-libs/zlib to v1.3.2-r1.

### Fixed

Upgraded app-shells/dash to v0.5.13.2.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250715 376068 -> 188034 250714 376068

### Fixed

Upgraded dev-db/sqlite to v3.51.2.

### Fixed

Upgraded net-misc/rsync to v3.4.1-r3.

### Fixed

Upgraded net-misc/socat to v1.8.1.1.

### Fixed

Upgraded sys-apps/hwdata to v0.401.

### Fixed

Upgraded sys-process/procps to v4.0.6.

### Fixed

Upgraded virtual/logger to v0-r3.

### Security

Fixed CVE-2024-14027 in the Linux kernel.

### Security

Fixed CVE-2026-23270 in the Linux kernel.

### Security

Fixed KCTF-7cb9a23 in the Linux kernel.

### Change



### cos-121-18867-381-81

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.122](https://cos.googlesource.com/third_party/kernel/+/71cd44c2ce14a7098a606eb6f627d68348342bae ) | v27.5.1 | v2.0.7 | [See List](https://storage.googleapis.com/cos-tools/18867.381.81/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded app-shells/dash to v0.5.13.2.

### Security

Fixed CVE-2024-14027 in the Linux kernel.

### Security

Fixed CVE-2024-43826 in the Linux kernel.

### Security

Fixed CVE-2025-38704 in the Linux kernel.

### Security

Fixed CVE-2025-39748 in the Linux kernel.

### Security

Fixed CVE-2025-39764 in the Linux kernel.

### Security

Fixed CVE-2026-23154 in the Linux kernel.

### Security

Fixed CVE-2026-23243 in the Linux kernel.

### Security

Fixed CVE-2026-23343 in the Linux kernel.

### Security

Fixed CVE-2026-23360 in the Linux kernel.

### Security

Fixed CVE-2026-23401 in the Linux kernel.

### Security

Fixed CVE-2026-23412 in the Linux kernel.

### Security

Fixed CVE-2026-23413 in the Linux kernel.

### Security

Fixed CVE-2026-23414 in the Linux kernel.

### Security

Fixed CVE-2026-23439 in the Linux kernel.

### Security

Fixed CVE-2026-23441 in the Linux kernel.

### Security

Fixed CVE-2026-23449 in the Linux kernel.

### Security

Fixed CVE-2026-23452 in the Linux kernel.

### Security

Fixed CVE-2026-23455 in the Linux kernel.

### Security

Fixed CVE-2026-23456 in the Linux kernel.

### Security

Fixed CVE-2026-23457 in the Linux kernel.

### Security

Fixed CVE-2026-23458 in the Linux kernel.

### Security

Fixed CVE-2026-23471 in the Linux kernel.

### Security

Fixed CVE-2026-31392 in the Linux kernel.

### Security

Fixed CVE-2026-31400 in the Linux kernel.

### Security

Fixed CVE-2026-31402 in the Linux kernel.

### Security

Fixed CVE-2026-31403 in the Linux kernel.

### Security

Fixed CVE-2026-33997 and CVE-2026-34040 in Docker.

### Change



### cos-117-18613-534-80

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.123](https://cos.googlesource.com/third_party/kernel/+/fd4744a57de7a7334d4bade6ccb2ae20d0a0fdf3 ) | v24.0.9 | v1.7.29 | [See List](https://storage.googleapis.com/cos-tools/18613.534.80/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded app-shells/dash to v0.5.13.2.

### Fixed

Upgraded sys-apps/hwdata to v0.401.

### Fixed

Upgraded virtual/logger to v0-r3.

### Security

Fixed CVE-2024-14027 in the Linux kernel.

### Security

Fixed CVE-2026-23154 in the Linux kernel.

### Security

Fixed CVE-2026-23244 in the Linux kernel.

### Security

Fixed CVE-2026-23319 in the Linux kernel.

### Security

Fixed CVE-2026-23343 in the Linux kernel.

### Security

Fixed CVE-2026-23360 in the Linux kernel.

### Security

Fixed CVE-2026-23401 in the Linux kernel.

### Security

Fixed CVE-2026-23439 in the Linux kernel.

### Security

Fixed CVE-2026-23441 in the Linux kernel.

### Security

Fixed CVE-2026-23449 in the Linux kernel.

### Security

Fixed CVE-2026-23452 in the Linux kernel.

### Security

Fixed CVE-2026-23455 in the Linux kernel.

### Security

Fixed CVE-2026-23456 in the Linux kernel.

### Security

Fixed CVE-2026-23457 in the Linux kernel.

### Security

Fixed CVE-2026-23458 in the Linux kernel.

### Security

Fixed CVE-2026-23471 in the Linux kernel.

### Security

Fixed CVE-2026-31392 in the Linux kernel.

### Security

Fixed CVE-2026-31400 in the Linux kernel.

### Security

Fixed CVE-2026-31402 in the Linux kernel.

### Security

Fixed CVE-2026-31403 in the Linux kernel.

### Security

Fixed CVE-2026-33997 and CVE-2026-34040 in Docker.

### Change



### cos-113-18244-582-80

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.161](https://cos.googlesource.com/third_party/kernel/+/c6ca9a3a76c52435cb9459a6c724d8e25cc02e22 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.582.80/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded app-shells/dash to v0.5.13.2.

### Fixed

Upgraded sys-apps/hwdata to v0.401.

### Fixed

Upgraded virtual/logger to v0-r3.

### Security

Fixed CVE-2025-38162 in the Linux kernel.

### Security

Fixed CVE-2025-39764 in the Linux kernel.

### Security

Fixed CVE-2026-23154 in the Linux kernel.

### Security

Fixed CVE-2026-23343 in the Linux kernel.

### Security

Fixed CVE-2026-23439 in the Linux kernel.

### Security

Fixed CVE-2026-23449 in the Linux kernel.

### Security

Fixed CVE-2026-23452 in the Linux kernel.

### Security

Fixed CVE-2026-23455 in the Linux kernel.

### Security

Fixed CVE-2026-23456 in the Linux kernel.

### Security

Fixed CVE-2026-23457 in the Linux kernel.

### Security

Fixed CVE-2026-23458 in the Linux kernel.

### Security

Fixed CVE-2026-31392 in the Linux kernel.

### Security

Fixed CVE-2026-31400 in the Linux kernel.

### Security

Fixed CVE-2026-31402 in the Linux kernel.

### Security

Fixed CVE-2026-31403 in the Linux kernel.

### Security

Fixed CVE-2026-33997 and CVE-2026-34040 in Docker.

### Change



### cos-125-19216-220-130

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.68](https://cos.googlesource.com/third_party/kernel/+/ac718bd9b1307ca355c5ad6cfcd520cdd7f6e27d ) | v27.5.1 | v2.1.5 | [See List](https://storage.googleapis.com/cos-tools/19216.220.130/lakitu/gpu_driver_versions.textproto) |

### Feature

Changed default sysctl networking values on A4x-max machine type only.

### Feature

Reverted iproute2 to v5.16.0.

### Fixed

Upgraded net-misc/rsync to v3.4.1-r3.

### Fixed

Upgraded sys-apps/hwdata to v0.401.

### Fixed

Upgraded virtual/logger to v0-r3.

### Security

Fixed CVE-2026-23343 in the Linux kernel.

---
## 2026-04-06

### Change



### cos-117-18613-534-62

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.123](https://cos.googlesource.com/third_party/kernel/+/adc0dc9357977720199f700bbea8912f61c934a9 ) | v24.0.9 | v1.7.29 | [See List](https://storage.googleapis.com/cos-tools/18613.534.62/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2024-43826 in the Linux kernel.

### Security

Fixed CVE-2025-38704 in the Linux kernel.

### Security

Fixed CVE-2025-39748 in the Linux kernel.

### Security

Fixed CVE-2025-39764 in the Linux kernel.

### Security

Fixed CVE-2025-40135 in the Linux kernel.

### Security

Fixed CVE-2025-68206 in the Linux kernel.

### Security

Fixed CVE-2025-68239 in the Linux kernel.

### Security

Fixed CVE-2025-71161 in the Linux kernel.

### Security

Fixed CVE-2026-23004 in the Linux kernel.

### Security

Fixed CVE-2026-23050 in the Linux kernel.

### Security

Fixed CVE-2026-23138 in the Linux kernel.

### Security

Fixed CVE-2026-23245 in the Linux kernel.

### Security

Fixed CVE-2026-23270 in the Linux kernel.

### Security

Fixed CVE-2026-23271 in the Linux kernel.

### Security

Fixed CVE-2026-23277 in the Linux kernel.

### Security

Fixed CVE-2026-23340 in the Linux kernel.

### Security

Fixed CVE-2026-23397 in the Linux kernel.

### Security

Fixed CVE-2026-23398 in the Linux kernel.

### Security

Fixed CVE-2026-23412 in the Linux kernel.

### Security

Fixed CVE-2026-23413 in the Linux kernel.

### Security

Fixed CVE-2026-23414 in the Linux kernel.

### Change



### cos-113-18244-582-62

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.161](https://cos.googlesource.com/third_party/kernel/+/bd30b98f1ad2d619c26425f9698025613037e170 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.582.62/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-38192 in the Linux kernel.

### Security

Fixed CVE-2025-40135 in the Linux kernel.

### Security

Fixed CVE-2025-68206 in the Linux kernel.

### Security

Fixed CVE-2025-68239 in the Linux kernel.

### Security

Fixed CVE-2025-68265 in the Linux kernel.

### Security

Fixed CVE-2025-71161 in the Linux kernel.

### Security

Fixed CVE-2026-23100 in the Linux kernel.

### Security

Fixed CVE-2026-23113 in the Linux kernel.

### Security

Fixed CVE-2026-23245 in the Linux kernel.

### Security

Fixed CVE-2026-23270 in the Linux kernel.

### Security

Fixed CVE-2026-23271 in the Linux kernel.

### Security

Fixed CVE-2026-23277 in the Linux kernel.

### Security

Fixed CVE-2026-23381 in the Linux kernel.

### Security

Fixed CVE-2026-23397 in the Linux kernel.

### Security

Fixed CVE-2026-23398 in the Linux kernel.

### Security

Fixed KCTF-9df9578 in the Linux kernel.

### Change



### cos-121-18867-381-63

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.122](https://cos.googlesource.com/third_party/kernel/+/881eed6735256ed08c042b5ae37423670343957b ) | v27.5.1 | v2.0.7 | [See List](https://storage.googleapis.com/cos-tools/18867.381.63/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-40135 in the Linux kernel.

### Security

Fixed CVE-2025-68206 in the Linux kernel.

### Security

Fixed CVE-2025-68239 in the Linux kernel.

### Security

Fixed CVE-2025-71161 in the Linux kernel.

### Security

Fixed CVE-2026-23004 in the Linux kernel.

### Security

Fixed CVE-2026-23050 in the Linux kernel.

### Security

Fixed CVE-2026-23138 in the Linux kernel.

### Security

Fixed CVE-2026-23245 in the Linux kernel.

### Security

Fixed CVE-2026-23270 in the Linux kernel.

### Security

Fixed CVE-2026-23271 in the Linux kernel.

### Security

Fixed CVE-2026-23277 in the Linux kernel.

### Security

Fixed CVE-2026-23388 in the Linux kernel.

### Security

Fixed CVE-2026-23391 in the Linux kernel.

### Security

Fixed CVE-2026-23397 in the Linux kernel.

### Security

Fixed CVE-2026-23398 in the Linux kernel.

### Change



### cos-beta-129-19506-0-121

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.67](https://cos.googlesource.com/third_party/kernel/+/3c72f15648aedcf11689537f9545addd4377da5f ) | v27.5.1 | v2.2.2 | [See List](https://storage.googleapis.com/cos-tools/19506.0.121/lakitu/gpu_driver_versions.textproto) |

### Change



### cos-dev-133-19681-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.77](https://cos.googlesource.com/third_party/kernel/+/350c271d1b528bc4fe572d2cadd2a16c3a758e41 ) | v27.5.1 | v2.2.1 | [See List](https://storage.googleapis.com/cos-tools/19681.0.0/lakitu/gpu_driver_versions.textproto) |

### Change

Upgraded sys-apps/iproute2 to version 6.18.0.

### Change

Fixes a kernel panic in virtio\_pci teardown when virtually queues are conditionally skipped.

### Fixed

Fixed a kernel panic in virtio\_pci teardown when virtually queues are conditionally skipped.

### Security

Fixed CVE-2026-33997 and CVE-2026-34040 in Docker.

### Security

Fixed CVE-2024-14027 in the Linux kernel.

### Security

Fixed KCTF-7cb9a23 in the Linux kernel.

### Security

Fixed CVE-2026-23270 in the Linux kernel.

### Change

Upgraded sys-apps/iproute2 to version 6.18.0.

### Security

Fixed KCTF-7cb9a23 in the Linux kernel.

### Change



### cos-125-19216-220-117

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.68](https://cos.googlesource.com/third_party/kernel/+/f66bf9eb15aea83cae027143806b6af01481c296 ) | v27.5.1 | v2.1.5 | [See List](https://storage.googleapis.com/cos-tools/19216.220.117/lakitu/gpu_driver_versions.textproto) |

### Change

Made it so that /dev/hugepages is mounted as noexec for cchost boards.

### Change

Made it so that /mnt/disks is mounted as noexec for cchost boards.

### Change

Made it so that /run is mounted as noexec for cchost boards.

### Change

Upgraded sys-apps/iproute2 to version 6.18.0.

### Fixed

Fixed a kernel panic in virtio\_pci teardown when virtually queues are conditionally skipped.

### Security

Fixed CVE-2024-14027 in the Linux kernel.

### Security

Fixed CVE-2026-23270 in the Linux kernel.

### Security

Fixed CVE-2026-23304 in the Linux kernel.

### Security

Fixed CVE-2026-33997 and CVE-2026-34040 in Docker.

### Security

Fixed KCTF-7cb9a23 in the Linux kernel.

---
## 2026-04-01

### Change



### cos-beta-129-19506-0-115

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.67](https://cos.googlesource.com/third_party/kernel/+/808b921cc891c1cb66519d4374662823bfe1713a ) | v27.5.1 | v2.2.2 | [See List](https://storage.googleapis.com/cos-tools/19506.0.115/lakitu/gpu_driver_versions.textproto) |

### Change



### cos-dev-133-19672-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.77](https://cos.googlesource.com/third_party/kernel/+/95e3317c03816d2a958f9aee05d52d08c50b7e2c ) | v27.5.1 | v2.2.1 | [See List](https://storage.googleapis.com/cos-tools/19672.0.0/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2024-14027 in the Linux kernel.

### Security

Fixed KCTF-7cb9a23 in the Linux kernel.

### Security

Fixed KCTF-7cb9a23 in the Linux kernel.

### Change



### cos-125-19216-220-106

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.68](https://cos.googlesource.com/third_party/kernel/+/ff3a3595bc985d25661d470eab88dd46aa459d98 ) | v27.5.1 | v2.1.5 | [See List](https://storage.googleapis.com/cos-tools/19216.220.106/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2024-14027 in the Linux kernel.

### Security

Fixed CVE-2026-23304 in the Linux kernel.

### Security

Fixed KCTF-7cb9a23 in the Linux kernel.

---
## 2026-03-30

### Change



### cos-beta-129-19506-0-109

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.67](https://cos.googlesource.com/third_party/kernel/+/82c29e7c6b260a76fdf55a67f4339c2bcb44b824 ) | v27.5.1 | v2.2.2 | [See List](https://storage.googleapis.com/cos-tools/19506.0.109/lakitu/gpu_driver_versions.textproto) |

### Change



### cos-dev-133-19666-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.77](https://cos.googlesource.com/third_party/kernel/+/ef4e393c358e8c7675d8c2a260cbca1163ead2a3 ) | v27.5.1 | v2.2.1 | [See List](https://storage.googleapis.com/cos-tools/19666.0.0/lakitu/gpu_driver_versions.textproto) |

### Change

Fixed CVE-2026-27135 in net-libs/nghttp2.

### Change

Updated the Linux kernel to v6.12.77.

### Feature

Enabled dynamic configuration of FUSE max pages limit.

### Feature

Enabled dynamic configuration of FUSE max pages limit.

### Security

Fixed CVE-2026-23292 in the Linux kernel.

### Security

Fixed CVE-2026-27135 in net-libs/nghttp2.

### Security

Fixed CVE-2026-23293 in the Linux kernel.

### Change

Runtime sysctl changes:

* Added: fs.fuse.max\_pages\_limit: 256

### Security

Fixed CVE-2026-23296 in the Linux kernel.

### Security

Fixed CVE-2026-23297 in the Linux kernel.

### Security

Fixed CVE-2026-23300 in the Linux kernel.

### Security

Fixed CVE-2026-23303 in the Linux kernel.

### Security

Fixed CVE-2026-23304 in the Linux kernel.

### Security

Fixed CVE-2026-23310 in the Linux kernel.

### Security

Fixed CVE-2026-23316 in the Linux kernel.

### Security

Fixed CVE-2026-23319 in the Linux kernel.

### Security

Fixed CVE-2026-23340 in the Linux kernel.

### Security

Fixed CVE-2026-23352 in the Linux kernel.

### Security

Fixed CVE-2026-23359 in the Linux kernel.

### Security

Fixed CVE-2026-23360 in the Linux kernel.

### Security

Fixed CVE-2026-23380 in the Linux kernel.

### Security

Fixed CVE-2026-23381 in the Linux kernel.

### Security

Fixed CVE-2026-23383 in the Linux kernel.

### Security

Fixed CVE-2026-23388 in the Linux kernel.

### Security

Fixed CVE-2026-23390 in the Linux kernel.

### Security

Fixed KCTF-9df9578 in the Linux kernel.

### Change

Runtime sysctl changes:

* Added: fs.fuse.max\_pages\_limit: 256

### Change



### cos-125-19216-220-99

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.68](https://cos.googlesource.com/third_party/kernel/+/bcbb125a5a57da7523992b266b4f07d3510bd0de ) | v27.5.1 | v2.1.5 | [See List](https://storage.googleapis.com/cos-tools/19216.220.99/lakitu/gpu_driver_versions.textproto) |

### Feature

Enabled dynamic configuration of FUSE max pages limit.

### Security

Fixed CVE-2026-23292 in the Linux kernel.

### Security

Fixed CVE-2026-23293 in the Linux kernel.

### Security

Fixed CVE-2026-23296 in the Linux kernel.

### Security

Fixed CVE-2026-23297 in the Linux kernel.

### Security

Fixed CVE-2026-23300 in the Linux kernel.

### Security

Fixed CVE-2026-23303 in the Linux kernel.

### Security

Fixed CVE-2026-23310 in the Linux kernel.

### Security

Fixed CVE-2026-23316 in the Linux kernel.

### Security

Fixed CVE-2026-23319 in the Linux kernel.

### Security

Fixed CVE-2026-23340 in the Linux kernel.

### Security

Fixed CVE-2026-23352 in the Linux kernel.

### Security

Fixed CVE-2026-23359 in the Linux kernel.

### Security

Fixed CVE-2026-23360 in the Linux kernel.

### Security

Fixed CVE-2026-23380 in the Linux kernel.

### Security

Fixed CVE-2026-23381 in the Linux kernel.

### Security

Fixed CVE-2026-23383 in the Linux kernel.

### Security

Fixed CVE-2026-23388 in the Linux kernel.

### Security

Fixed CVE-2026-23390 in the Linux kernel.

### Security

Fixed CVE-2026-27135 in net-libs/nghttp2.

### Security

Fixed CVE-2026-27448 in dev-python/pyopenssl.

### Security

Fixed CVE-2026-27459 in dev-python/pyopenssl.

### Security

Fixed KCTF-9df9578 in the Linux kernel.

### Change

Runtime sysctl changes:

* Added: fs.fuse.max\_pages\_limit: 256

### Change



### cos-121-18867-381-56

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.122](https://cos.googlesource.com/third_party/kernel/+/31a85cce1fd063629a36c894be803b515077311b ) | v27.5.1 | v2.0.7 | [See List](https://storage.googleapis.com/cos-tools/18867.381.56/lakitu/gpu_driver_versions.textproto) |

### Feature

Added support for loading the ublk kernel module.

### Security

Fixed CVE-2026-23292 in the Linux kernel.

### Security

Fixed CVE-2026-23293 in the Linux kernel.

### Security

Fixed CVE-2026-23296 in the Linux kernel.

### Security

Fixed CVE-2026-23300 in the Linux kernel.

### Security

Fixed CVE-2026-23303 in the Linux kernel.

### Security

Fixed CVE-2026-23304 in the Linux kernel.

### Security

Fixed CVE-2026-23310 in the Linux kernel.

### Security

Fixed CVE-2026-23340 in the Linux kernel.

### Security

Fixed CVE-2026-23352 in the Linux kernel.

### Security

Fixed CVE-2026-23359 in the Linux kernel.

### Security

Fixed CVE-2026-23368 in the Linux kernel.

### Security

Fixed CVE-2026-23381 in the Linux kernel.

### Security

Fixed CVE-2026-23386 in the Linux kernel.

### Security

Fixed CVE-2026-23392 in the Linux kernel.

### Security

Fixed CVE-2026-27135 in net-libs/nghttp2.

### Security

Fixed CVE-2026-27448 in dev-python/pyopenssl.

### Security

Fixed CVE-2026-27459 in dev-python/pyopenssl.

### Security

Fixed CVE-2026-32597 with pyjwt package upgrade to 2.12.1.

### Security

Fixed KCTF-329f0b9 in the Linux kernel.

### Security

Fixed KCTF-9df9578 in the Linux kernel.

### Security

Fixed the "CrackArmor" vulnerability in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: kernel.threads-max: 63487 -> 63199
* Changed: user.max\_cgroup\_namespaces: 31743 -> 31599
* Changed: user.max\_ipc\_namespaces: 31743 -> 31599
* Changed: user.max\_mnt\_namespaces: 31743 -> 31599
* Changed: user.max\_net\_namespaces: 31743 -> 31599
* Changed: user.max\_pid\_namespaces: 31743 -> 31599
* Changed: user.max\_time\_namespaces: 31743 -> 31599
* Changed: user.max\_user\_namespaces: 31743 -> 31599
* Changed: user.max\_uts\_namespaces: 31743 -> 31599

### Change



### cos-117-18613-534-53

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.123](https://cos.googlesource.com/third_party/kernel/+/0af9e0905663e609aafa3b8d9c485e534efdd2a9 ) | v24.0.9 | v1.7.29 | [See List](https://storage.googleapis.com/cos-tools/18613.534.53/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-23292 in the Linux kernel.

### Security

Fixed CVE-2026-23293 in the Linux kernel.

### Security

Fixed CVE-2026-23296 in the Linux kernel.

### Security

Fixed CVE-2026-23300 in the Linux kernel.

### Security

Fixed CVE-2026-23303 in the Linux kernel.

### Security

Fixed CVE-2026-23304 in the Linux kernel.

### Security

Fixed CVE-2026-23310 in the Linux kernel.

### Security

Fixed CVE-2026-23351 in the Linux kernel.

### Security

Fixed CVE-2026-23352 in the Linux kernel.

### Security

Fixed CVE-2026-23359 in the Linux kernel.

### Security

Fixed CVE-2026-23368 in the Linux kernel.

### Security

Fixed CVE-2026-23381 in the Linux kernel.

### Security

Fixed CVE-2026-23386 in the Linux kernel.

### Security

Fixed CVE-2026-23388 in the Linux kernel.

### Security

Fixed CVE-2026-23391 in the Linux kernel.

### Security

Fixed CVE-2026-23392 in the Linux kernel.

### Security

Fixed CVE-2026-27135 in net-libs/nghttp2.

### Security

Fixed CVE-2026-27448 in dev-python/pyopenssl.

### Security

Fixed the "CrackArmor" vulnerability in the Linux kernel.

### Security

Fixed the "CrackArmor" vulnerability in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: kernel.threads-max: 63487 -> 63199
* Changed: user.max\_cgroup\_namespaces: 31743 -> 31599
* Changed: user.max\_ipc\_namespaces: 31743 -> 31599
* Changed: user.max\_mnt\_namespaces: 31743 -> 31599
* Changed: user.max\_net\_namespaces: 31743 -> 31599
* Changed: user.max\_pid\_namespaces: 31743 -> 31599
* Changed: user.max\_time\_namespaces: 31743 -> 31599
* Changed: user.max\_user\_namespaces: 31743 -> 31599
* Changed: user.max\_uts\_namespaces: 31743 -> 31599

### Change



### cos-113-18244-582-55

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.161](https://cos.googlesource.com/third_party/kernel/+/a5e67a9c58dc766e562460c826eac46e42da4ada ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.582.55/lakitu/gpu_driver_versions.textproto) |

### Fixed

Updated cos-gpu-installer to v2.6.1.

### Security

Fixed CVE-2026-23292 in the Linux kernel.

### Security

Fixed CVE-2026-23293 in the Linux kernel.

### Security

Fixed CVE-2026-23296 in the Linux kernel.

### Security

Fixed CVE-2026-23300 in the Linux kernel.

### Security

Fixed CVE-2026-23303 in the Linux kernel.

### Security

Fixed CVE-2026-23304 in the Linux kernel.

### Security

Fixed CVE-2026-23340 in the Linux kernel.

### Security

Fixed CVE-2026-23352 in the Linux kernel.

### Security

Fixed CVE-2026-23359 in the Linux kernel.

### Security

Fixed CVE-2026-23368 in the Linux kernel.

### Security

Fixed CVE-2026-23388 in the Linux kernel.

### Security

Fixed CVE-2026-23391 in the Linux kernel.

### Security

Fixed CVE-2026-23392 in the Linux kernel.

### Security

Fixed CVE-2026-27135 in net-libs/nghttp2.

### Security

Fixed CVE-2026-27448 in dev-python/pyopenssl.

### Security

Fixed CVE-2026-27459 in dev-python/pyopenssl.

### Security

Fixed CVE-2026-32597 with pyjwt package upgrade to 2.12.1.

### Security

Fixed KCTF-329f0b9 in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: kernel.threads-max: 63503 -> 63215
* Changed: user.max\_cgroup\_namespaces: 31751 -> 31607
* Changed: user.max\_ipc\_namespaces: 31751 -> 31607
* Changed: user.max\_mnt\_namespaces: 31751 -> 31607
* Changed: user.max\_net\_namespaces: 31751 -> 31607
* Changed: user.max\_pid\_namespaces: 31751 -> 31607
* Changed: user.max\_time\_namespaces: 31751 -> 31607
* Changed: user.max\_user\_namespaces: 31751 -> 31607
* Changed: user.max\_uts\_namespaces: 31751 -> 31607

---
## 2026-03-26

### Change



### cos-beta-129-19506-0-98

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.67](https://cos.googlesource.com/third_party/kernel/+/665d2061d21ae56123f4de285c75962c6cf56b91 ) | v27.5.1 | v2.2.2 | [See List](https://storage.googleapis.com/cos-tools/19506.0.98/lakitu/gpu_driver_versions.textproto) |

### Change

Added support for the Lustre 2.14.0\_p249 drivers.

### Change

Fixed CVE-2026-32597 with pyjwt package upgrade to 2.12.1.

### Feature

Added support for loading the ublk kernel module.

### Fixed

Fixed an ek-cpu-balloon bug which would result in CPUs being underreported on ek machines with SMT enabled.

### Fixed

Upgraded app-admin/google-osconfig-agent to v20260119.00.

### Security

Fixed CVE-2025-71265 in the Linux kernel.

### Security

Fixed CVE-2025-71266 in the Linux kernel.

### Security

Fixed CVE-2025-71267 in the Linux kernel.

### Security

Fixed CVE-2025-71268 in the Linux kernel.

### Security

Fixed CVE-2026-23069 in the Linux kernel.

### Security

Fixed CVE-2026-23083 in the Linux kernel.

### Security

Fixed CVE-2026-23085 in the Linux kernel.

### Security

Fixed CVE-2026-23086 in the Linux kernel.

### Security

Fixed CVE-2026-23095 in the Linux kernel.

### Security

Fixed CVE-2026-23097 in the Linux kernel.

### Security

Fixed CVE-2026-23099 in the Linux kernel.

### Security

Fixed CVE-2026-23103 in the Linux kernel.

### Security

Fixed CVE-2026-23105 in the Linux kernel.

### Security

Fixed CVE-2026-23107 in the Linux kernel.

### Security

Fixed CVE-2026-23110 in the Linux kernel.

### Security

Fixed CVE-2026-23243 in the Linux kernel.

### Security

Fixed CVE-2026-23254 in the Linux kernel.

### Security

Fixed CVE-2026-23262 in the Linux kernel.

### Security

Fixed KCTF-329f0b9 in the Linux kernel.

### Security

Fixed KCTF-c9bc175 in the Linux kernel.

### Security

Updated dev-libs/openssl to v3.5.5. This resolves CVE-2025-15467.

### Security

Updated net-misc/curl to v8.19.0. This resolves CVE-2026-1965 and CVE-2026-3783.

### Security

Updated sys-libs/binutils-libs to 2.46.0. This resolves CVE-2025-69644.

### Change



### cos-117-18613-534-48

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.123](https://cos.googlesource.com/third_party/kernel/+/b30c5b2734870c7802c8a3e6691ff29d8e65b739 ) | v24.0.9 | v1.7.29 | [See List](https://storage.googleapis.com/cos-tools/18613.534.48/lakitu/gpu_driver_versions.textproto) |

### Change

Added support for the Lustre 2.14.0\_p249 drivers.

### Feature

Added support for loading the ublk kernel module.

### Fixed

Updated cos-gpu-installer to v2.6.1.

### Fixed

Upgraded app-admin/google-osconfig-agent to v20260119.00.

### Fixed

Upgraded sys-apps/file to v5.47-r1.

### Security

Fixed CVE-2026-23231 in the Linux kernel.

### Security

Fixed CVE-2026-23243 in the Linux kernel.

### Security

Fixed CVE-2026-23254 in the Linux kernel.

### Security

Fixed CVE-2026-27459 in dev-python/pyopenssl.

### Security

Fixed CVE-2026-32597 with pyjwt package upgrade to 2.12.1.

### Security

Fixed KCTF-329f0b9 in the Linux kernel.

---
## 2026-03-25

### Change



### cos-125-19216-220-87

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.68](https://cos.googlesource.com/third_party/kernel/+/98c1b6ad6f970918e8fe029d2ee331c556111ae3 ) | v27.5.1 | v2.1.5 | [See List](https://storage.googleapis.com/cos-tools/19216.220.87/lakitu/gpu_driver_versions.textproto) |

### Change

Added support for the Lustre 2.14.0\_p249 drivers.

### Feature

Added support for loading the ublk kernel module.

### Fixed

Added CPU balloon support for Arm CPUs.

### Fixed

Upgraded app-admin/google-osconfig-agent to v20260119.00.

### Fixed

Upgraded sys-apps/file to v5.47-r1.

### Security

Fixed CVE-2025-71265 in the Linux kernel.

### Security

Fixed CVE-2025-71266 in the Linux kernel.

### Security

Fixed CVE-2025-71267 in the Linux kernel.

### Security

Fixed CVE-2025-71268 in the Linux kernel.

### Security

Fixed CVE-2026-23243 in the Linux kernel.

### Security

Fixed CVE-2026-23254 in the Linux kernel.

### Security

Fixed CVE-2026-23262 in the Linux kernel.

### Security

Fixed CVE-2026-32597 with pyjwt package upgrade to 2.12.1.

### Security

Fixed KCTF-329f0b9 in the Linux kernel.

### Security

Fixed KCTF-c9bc175 in the Linux kernel.

### Security

Updated net-misc/curl to v8.19.0. This resolves CVE-2026-1965 and CVE-2026-3783.

### Security

Updated sys-libs/binutils-libs to 2.46.0. This resolves CVE-2025-69644.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250714 376068 -> 188034 250715 376068

### Change



### cos-dev-133-19654-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.76](https://cos.googlesource.com/third_party/kernel/+/8ecb3fb8b4bed2db662e41f5991ae84debec7939 ) | v27.5.1 | v2.2.1 | [See List](https://storage.googleapis.com/cos-tools/19654.0.0/lakitu/gpu_driver_versions.textproto) |

### Fixed

Fixed an ek-cpu-balloon bug which would result in CPUs being underreported on ek machines with SMT enabled.

### Fixed

Upgraded dev-db/sqlite to v3.51.3.

### Fixed

Upgraded dev-libs/expat to v2.7.5.

### Fixed

Upgraded virtual/logger to v0-r3.

### Security

Fixed CVE-2026-32597 with pyjwt package upgrade to v2.12.1.

### Security

Fixed KCTF-329f0b9 in the Linux kernel.

### Security

Fixed KCTF-c9bc175 in the Linux kernel.

### Security

Updated net-misc/curl to v8.19.0. This resolves CVE-2026-1965 and CVE-2026-3783.

### Security

Updated sys-libs/binutils-libs to 2.46.0. This resolves CVE-2025-69644.

---
## 2026-03-23

### Change



### cos-125-19216-220-72

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.68](https://cos.googlesource.com/third_party/kernel/+/6df21e3fc3957bf2dc7eeb7d8e703fc57b1e07ac ) | v27.5.1 | v2.1.5 | [See List](https://storage.googleapis.com/cos-tools/19216.220.72/lakitu/gpu_driver_versions.textproto) |

### Change

Added support for the Lustre 2.14.0\_p249 drivers.

### Fixed

Added CPU balloon support for Arm CPUs.

### Fixed

Upgraded app-admin/google-osconfig-agent to v20260119.00.

### Fixed

Upgraded sys-apps/file to v5.47-r1.

### Security

Fixed CVE-2025-71265 in the Linux kernel.

### Security

Fixed CVE-2025-71266 in the Linux kernel.

### Security

Fixed CVE-2025-71267 in the Linux kernel.

### Security

Fixed CVE-2025-71268 in the Linux kernel.

### Security

Fixed CVE-2026-23243 in the Linux kernel.

### Security

Fixed CVE-2026-23254 in the Linux kernel.

### Security

Fixed CVE-2026-23262 in the Linux kernel.

### Security

Updated net-misc/curl to v8.19.0. This resolves CVE-2026-1965 and CVE-2026-3783.

### Security

Updated sys-libs/binutils-libs to 2.46.0. This resolves CVE-2025-69644.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250714 376068 -> 188034 250715 376068

### Change



### cos-121-18867-381-45

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.122](https://cos.googlesource.com/third_party/kernel/+/d8086709417b04f7a79c84710f6bf3db42e87814 ) | v27.5.1 | v2.0.7 | [See List](https://storage.googleapis.com/cos-tools/18867.381.45/lakitu/gpu_driver_versions.textproto) |

### Change

Added support for the Lustre 2.14.0\_p249 drivers.

### Fixed

Updated cos-gpu-installer to v2.6.1.

### Fixed

Upgraded app-admin/google-osconfig-agent to v20260119.00.

### Fixed

Upgraded sys-apps/file to v5.47-r1.

### Security

Fixed CVE-2025-22026 in the Linux kernel.

### Security

Fixed CVE-2025-69647 in binutils-libs.

### Security

Fixed CVE-2025-69648 in binutils-libs.

### Security

Fixed CVE-2026-23254 in the Linux kernel.

### Security

Fixed KCTF-71e99ee in the Linux kernel.

### Security

Updated net-misc/curl to v8.19.0. This resolves CVE-2026-1965 and CVE-2026-3783.

### Security

Updated sys-libs/binutils-libs to 2.46.0. This resolves CVE-2025-69644.

### Change



### cos-dev-133-19633-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.76](https://cos.googlesource.com/third_party/kernel/+/788077df45931035984615c9958e274d89bd7e1f ) | v27.5.1 | v2.2.1 | [See List](https://storage.googleapis.com/cos-tools/19633.0.0/lakitu/gpu_driver_versions.textproto) |

### Change

Added support for the Lustre 2.14.0\_p249 drivers.

### Feature

Added support for 8th generation TPU devices.

### Fixed

Upgraded app-admin/google-osconfig-agent to v20260119.00.

### Fixed

Upgraded chromeos-base/google-breakpad to v2026.03.03.162944-r270.

### Fixed

Upgraded dev-libs/expat to v2.7.4.

### Fixed

Upgraded net-firewall/iptables to v1.8.13.

### Fixed

Upgraded sys-apps/file to v5.47-r1.

### Security

Fixed KCTF-c9bc175 in the Linux kernel.

### Security

Updated net-misc/curl to v8.19.0. This resolves CVE-2026-1965 and CVE-2026-3783.

### Security

Updated sys-libs/binutils-libs to 2.46.0. This resolves CVE-2025-69644.

### Change



### cos-117-18613-534-44

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.123](https://cos.googlesource.com/third_party/kernel/+/e91b457d7df4624c595f612f65f6a2f2bc973df4 ) | v24.0.9 | v1.7.29 | [See List](https://storage.googleapis.com/cos-tools/18613.534.44/lakitu/gpu_driver_versions.textproto) |

### Change

Added support for the Lustre 2.14.0\_p249 drivers.

### Fixed

Updated cos-gpu-installer to v2.6.1.

### Fixed

Upgraded sys-apps/file to v5.47-r1.

### Security

Fixed CVE-2026-23231 in the Linux kernel.

### Security

Fixed CVE-2026-23243 in the Linux kernel.

### Security

Fixed CVE-2026-23254 in the Linux kernel.

### Security

Updated net-misc/curl to v8.19.0. This resolves CVE-2026-1965 and CVE-2026-3783.

### Security

Updated sys-libs/binutils-libs to 2.46.0. This resolves CVE-2025-69644.

### Change



### cos-113-18244-582-47

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.161](https://cos.googlesource.com/third_party/kernel/+/824daafa5f157963eea76b8fc10de1d2df43be70 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.582.47/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded sys-apps/file to v5.47-r1.

### Security

Fixed CVE-2024-26822 in the Linux kernel.

### Security

Fixed CVE-2025-69647 in binutils-libs.

### Security

Fixed CVE-2026-23243 in the Linux kernel.

### Security

Updated net-misc/curl to v8.19.0. This resolves CVE-2026-1965 and CVE-2026-3783.

### Security

Updated sys-libs/binutils-libs to 2.46.0. This resolves CVE-2025-69644.

---
## 2026-03-17

### Change



### cos-beta-129-19506-0-66

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.67](https://cos.googlesource.com/third_party/kernel/+/e2ad9be2a74b62aaf49320d42f7a9ca47132ad5e ) | v27.5.1 | v2.2.2 | [See List](https://storage.googleapis.com/cos-tools/19506.0.66/lakitu/gpu_driver_versions.textproto) |

### Change



### cos-dev-133-19619-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.76](https://cos.googlesource.com/third_party/kernel/+/8f01bd7cad431636ba9b859cd3fb0f169e55a58c ) | v27.5.1 | v2.2.1 | [See List](https://storage.googleapis.com/cos-tools/19619.0.0/lakitu/gpu_driver_versions.textproto) |

### Change

Added support for the Lustre 2.14.0\_p246 drivers.

### Change

Added support for the Lustre 2.14.0\_p246 drivers.

### Change

Fixed the "CrackArmor" vulnerability in the Linux kernel.

### Change

Fixed the "CrackArmor" vulnerability in the Linux kernel.

### Breaking

`/dev/hugepages` is now mounted with the `noexec` option.

### Breaking

`/dev/hugepages` is now mounted with the `noexec` option.

### Change

Updated cos-gpu-installer to v2.6.0.

### Breaking

`/run` is now mounted with the `noexec` option.

### Change

Updated the Linux kernel to v6.12.76.

### Change

Updated cos-gpu-installer to v2.6.0.

### Change

Upgraded CASFS to v0.1.2.

### Change

Upgraded CASFS to v0.1.2.

### Feature

Switched to using systemd-resolved stub resolver by default, which fixes DNS caching issues.

### Change

Upgraded app-containers/containerd to v2.2.2.

### Feature

Added support for larger ring sizes for the GVNIC driver in DQO-QPL mode.

### Change

Upgraded dev-libs/glib to v2.86.3. This fixes CVE-2025-14087, CVE-2025-14512 and CVE-2025-13601.

### Feature

Added support for larger ring sizes for the GVNIC driver in DQO-QPL mode.

### Fixed

Fixed a kernel bug which could cause traffic drops after NIC resets.

### Fixed

Updated cos-gpu-installer to v2.6.1.

### Fixed

Enabled buffer overflow detection for kernel str/mem functions.

### Fixed

Upgraded app-admin/sosreport to v4.11.0.

### Fixed

Fixed a kernel bug which could cause traffic drops after NIC resets.

### Fixed

Upgraded dev-util/gn to v2331.

### Fixed

Fixed performance and efficiency issues in TCPX through optimized netmem handling and scatter-gather list coalescing for large memory mappings.

### Fixed

Upgraded net-misc/socat to v1.8.1.1.

### Fixed

Upgraded sys-apps/acl to v2.3.2-r3.

### Fixed

Upgraded sys-apps/file to v5.47.

### Fixed

Updated cos-gpu-installer to v2.6.1.

### Fixed

Upgraded the galog version to v0.0.0-20250924170816-9dbf105986f4 in google-guest-agent to fix an issue with high CPU consumption.

### Fixed

Upgraded dev-utils/gdbus-codegen to v2.86.3.

### Security

Upgraded dev-libs/glib to v2.86.3. This fixes CVE-2025-14087, CVE-2025-14512 and CVE-2025-13601.

### Fixed

Upgraded app-admin/fluent-bit to v4.2.3.1.

### Fixed

Upgraded app-admin/sosreport to v4.11.0.

### Fixed

Upgraded dev-util/gdbus-codegen to v2.86.3.

### Fixed

Upgraded the galog version to v0.0.0-20250924170816-9dbf105986f4 in google-guest-agent to fix an issue with high CPU consumption.

### Security

Fixed CVE-2026-23229 in the Linux kernel.

### Security

Fixed CVE-2026-23230 in the Linux kernel.

### Security

Fixed CVE-2026-23240 in the Linux kernel.

### Security

Fixed a packet header clobbering issue in the IDPF driver occurring when SWIOTLB and header split are enabled.

### Security

Fixed KCTF-71e99ee in the Linux kernel.

### Change



### cos-121-18867-381-35

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.122](https://cos.googlesource.com/third_party/kernel/+/c11b19e08b7dec3a166539d526b69fca5d0056e1 ) | v27.5.1 | v2.0.7 | [See List](https://storage.googleapis.com/cos-tools/18867.381.35/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-38162 in the Linux kernel.

### Security

Fixed CVE-2025-38201 in the Linux kernel.

### Security

Fixed CVE-2026-23102 in the Linux kernel.

### Change



### cos-117-18613-534-36

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.123](https://cos.googlesource.com/third_party/kernel/+/530d6a57e6fea7de26a9600dd43f981ade00d33e ) | v24.0.9 | v1.7.29 | [See List](https://storage.googleapis.com/cos-tools/18613.534.36/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-38162 in the Linux kernel.

### Security

Fixed CVE-2025-38162 in the Linux kernel.

### Change



### cos-113-18244-582-42

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.161](https://cos.googlesource.com/third_party/kernel/+/debd483161918f36c7d50ad90146fafe073f6a8f ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.582.42/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-23054 in the Linux kernel.

### Security

Fixed KCTF-71e99ee in the Linux kernel.

---
## 2026-03-14

### Change



### cos-125-19216-220-57

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.68](https://cos.googlesource.com/third_party/kernel/+/92c9f3ce0777cb6759e4c8a66adac2583c5ba3a8 ) | v27.5.1 | v2.1.5 | [See List](https://storage.googleapis.com/cos-tools/19216.220.57/lakitu/gpu_driver_versions.textproto) |

### Change

Fixed the "CrackArmor" vulnerability in the Linux kernel.

### Fixed

Downgraded ek-cpu-balloon driver to version 1.1.0 to address efficiency daemon issues.

---
## 2026-03-10

### Change



### cos-113-18244-582-40

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.161](https://cos.googlesource.com/third_party/kernel/+/da5dc8347ba20698e2b8e3a27f2f4b5783e11c98 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.582.40/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded sys-apps/file to v5.47.

### Security

Fixed CVE-2023-53421 in the Linux kernel.

### Security

Fixed CVE-2025-13601, CVE-2025-14512, CVE-2025-14087 in
dev-libs/glib.

### Security

Fixed CVE-2025-22026 in the Linux kernel.

### Security

Fixed CVE-2025-37920 in the Linux kernel.

### Security

Fixed CVE-2025-38201 in the Linux kernel.

### Security

Fixed CVE-2025-38591 in the Linux kernel.

### Security

Fixed CVE-2025-40251 in the Linux kernel.

### Security

Fixed CVE-2025-71089 in the Linux kernel.

### Security

Fixed CVE-2026-23176 in the Linux kernel.

### Security

Fixed CVE-2026-23216 in the Linux kernel.

### Change



### cos-117-18613-534-35

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.123](https://cos.googlesource.com/third_party/kernel/+/810772cc40b9bc07245d9d7059e7f2d697995adf ) | v24.0.9 | v1.7.29 | [See List](https://storage.googleapis.com/cos-tools/18613.534.35/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded net-misc/socat to v1.8.1.1.

### Fixed

Upgraded sys-apps/file to v5.47.

### Security

Fixed CVE-2025-22026 in the Linux kernel.

### Security

Fixed CVE-2025-38201 in the Linux kernel.

### Security

Fixed CVE-2025-38234 in the Linux kernel.

### Security

Fixed CVE-2026-23100 in the Linux kernel.

### Security

Fixed CVE-2026-23216 in the Linux kernel.

### Security

Fixed CVE-2026-23229 in the Linux kernel.

### Security

Fixed CVE-2026-23230 in the Linux kernel.

### Security

Upgraded dev-libs/glib to v2.86.3 and gdbus-codegen to v2.86.3. This fixes
CVE-2025-14087, CVE-2025-14512 and CVE-2025-13601.

### Change



### cos-121-18867-381-30

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.122](https://cos.googlesource.com/third_party/kernel/+/894f17dcc8a978b3bd6e85e3cfe41e97d55a87d8 ) | v27.5.1 | v2.0.7 | [See List](https://storage.googleapis.com/cos-tools/18867.381.30/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded app-admin/sosreport to v4.11.0.

### Fixed

Upgraded net-misc/socat to v1.8.1.1.

### Fixed

Upgraded sys-apps/file to v5.47.

### Security

Fixed CVE-2025-38234 in the Linux kernel.

### Security

Fixed CVE-2026-23100 in the Linux kernel.

---
## 2026-03-08

### Change



### cos-125-19216-220-43

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.68](https://cos.googlesource.com/third_party/kernel/+/7eb31713b3fb44138b65643ab9d3037e22d29e47 ) | v27.5.1 | v2.1.5 | [See List](https://storage.googleapis.com/cos-tools/19216.220.43/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded app-admin/node-problem-detector to v0.8.25.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250714 376068 -> 188034 250715 376068

### Change

Updated cos-gpu-installer to v2.6.0.

---
## 2026-03-07

### Change



### cos-125-19216-220-39

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.68](https://cos.googlesource.com/third_party/kernel/+/7eb31713b3fb44138b65643ab9d3037e22d29e47 ) | v27.5.1 | v2.1.5 | [See List](https://storage.googleapis.com/cos-tools/19216.220.39/lakitu/gpu_driver_versions.textproto) |

### Fixed

Fixed a kernel bug which could cause traffic drops after NIC resets.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250715 376068 -> 188034 250714 376068

---
## 2026-03-06

### Change



### cos-125-19216-220-38

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.68](https://cos.googlesource.com/third_party/kernel/+/7eb31713b3fb44138b65643ab9d3037e22d29e47 ) | v27.5.1 | v2.1.5 | [See List](https://storage.googleapis.com/cos-tools/19216.220.38/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-23100 in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250715 376068 -> 188034 250714 376068

---
## 2026-03-04

### Change



### cos-113-18244-582-29

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.161](https://cos.googlesource.com/third_party/kernel/+/2f3d82e8d18f259f62bd81421e80cfb19aa2a822 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.582.29/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-23198 in the Linux kernel.

### Security

Fixed CVE-2026-23086 in the Linux kernel.

### Security

Fixed CVE-2026-23205 in the Linux kernel.

### Security

Fixed CVE-2026-23212 in the Linux kernel.

### Security

Fixed CVE-2026-23145 in the Linux kernel.

### Fixed

Upgraded net-dns/c-ares to v1.31.0.

### Security

Fixed CVE-2026-23193 in the Linux kernel.

### Fixed

Upgraded net-misc/socat to v1.8.1.1.

### Security

Fixed CVE-2026-23124 in the Linux kernel.

### Change

Fixed an issue where most platforms would use only half of the available GVNIC TX queues.

### Security

Fixed CVE-2025-58187 in dev-lang/go.

### Security

Fixed CVE-2025-60753 in libarchive.

### Security

Fixed CVE-2026-23156 in the Linux kernel.

### Security

Fixed KCTF-e3f000f in the Linux kernel.

### Security

Fixed CVE-2025-6075 in python.

### Security

Upgraded net-misc/curl to version 8.18.0. This fixes CVE-2025-10966, CVE-2025-13034, CVE-2025-14017, CVE-2025-14524, CVE-2025-14819, CVE-2025-15079, and CVE-2025-15224.

### Security

Fixed CVE-2026-23168 in the Linux kernel.

### Fixed

Upgraded sys-apps/less to v692.

### Security

Fixed CVE-2026-23119 in the Linux kernel.

### Security

Fixed CVE-2026-23112 in the Linux kernel.

### Security

Fixed CVE-2025-61732 in dev-lang/go.

### Change



### cos-125-19216-220-34

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.68](https://cos.googlesource.com/third_party/kernel/+/8ae4fb3efb4e9b9c6276d3c9247c7a123a73fca6 ) | v27.5.1 | v2.1.5 | [See List](https://storage.googleapis.com/cos-tools/19216.220.34/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-23204 in the Linux kernel.

### Security

Upgraded dev-libs/glib to v2.86.3. This fixes
CVE-2025-14087, CVE-2025-14512 and CVE-2025-13601.

### Security

Fixed CVE-2026-23229 in the Linux kernel.

### Fixed

Upgraded the galog version to v0.0.0-20250924170816-9dbf105986f4 in google-guest-agent to fix an issue with high CPU consumption.

### Security

Fixed CVE-2026-23230 in the Linux kernel.

### Change

Added support for the Lustre 2.14.0\_p246 drivers.

### Fixed

Upgraded dev-util/gdbus-codegen to v2.86.3.

### Change



### cos-121-18867-381-24

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.122](https://cos.googlesource.com/third_party/kernel/+/8182b8864d9e39f8ec1bd6d96a4e6b2380412f26 ) | v27.5.1 | v2.0.7 | [See List](https://storage.googleapis.com/cos-tools/18867.381.24/lakitu/gpu_driver_versions.textproto) |

### Security

Upgraded dev-libs/glib to v2.86.3. This fixes
CVE-2025-14087, CVE-2025-14512 and CVE-2025-13601.

### Change

Fixed an issue where most platforms would use only half of the available GVNIC TX queues.

### Security

Fixed CVE-2026-23229 in the Linux kernel.

### Security

Fixed CVE-2026-23216 in the Linux kernel.

### Security

Fixed CVE-2026-23230 in the Linux kernel.

### Fixed

Upgraded dev-util/gdbus-codegen to v2.86.3.

### Security

Fixed CVE-2025-58187 in dev-lang/go.

### Change



### cos-117-18613-534-24

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.123](https://cos.googlesource.com/third_party/kernel/+/c6a9ce222e73689842f21f4e17890d16e03cd17b ) | v24.0.9 | v1.7.29 | [See List](https://storage.googleapis.com/cos-tools/18613.534.24/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed KCTF-e3f000f in the Linux kernel.

### Change

Added support for the Lustre 2.14.0\_p246 drivers.

### Change

Fixed an issue where most platforms would use only half of the available GVNIC TX queues.

### Security

Fixed CVE-2025-61732 in dev-lang/go.

### Security

Fixed CVE-2025-58187 in dev-lang/go.

---
## 2026-02-27

### Change



### cos-121-18867-381-14

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.122](https://cos.googlesource.com/third_party/kernel/+/c68efb7356143c761a7b8f1e048e0236ecb23d94 ) | v27.5.1 | v2.0.7 | [See List](https://storage.googleapis.com/cos-tools/18867.381.14/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-23193 in the Linux kernel.

### Security

Fixed CVE-2026-23200 in the Linux kernel.

### Change

Added support for the Lustre 2.14.0\_p246 drivers.

### Security

Fixed CVE-2026-23204 in the Linux kernel.

### Security

Fixed CVE-2026-23205 in the Linux kernel.

### Security

Fixed CVE-2026-23176 in the Linux kernel.

### Security

Fixed CVE-2026-23179 in the Linux kernel.

### Security

Fixed CVE-2026-23198 in the Linux kernel.

### Security

Fixed CVE-2025-60753 in libarchive.

### Security

Fixed KCTF-e3f000f in the Linux kernel.

### Security

Fixed CVE-2026-23112 in the Linux kernel.

### Security

Fixed CVE-2026-23212 in the Linux kernel.

---
## 2026-02-24

### Change



### cos-beta-129-19506-0-32

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.67](https://cos.googlesource.com/third_party/kernel/+/db611b456979827c0f71190bd2fd9868cec57510 ) | v27.5.1 | v2.2.0 | [See List](https://storage.googleapis.com/cos-tools/19506.0.32/lakitu/gpu_driver_versions.textproto) |

### Change



### cos-dev-133-19566-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.74](https://cos.googlesource.com/third_party/kernel/+/ec8a48be0774f726990a93e2afead08ee16b3f2c ) | v27.5.1 | v2.2.1 | [See List](https://storage.googleapis.com/cos-tools/19566.0.0/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-23154 in the Linux kernel.

### Security

Fixed CVE-2026-23124 in the Linux kernel.

### Security

Fixed CVE-2026-23193 in the Linux kernel.

### Security

Fixed CVE-2026-23113 in the Linux kernel.

### Security

Fixed CVE-2025-68358 in the Linux kernel.

### Security

Fixed CVE-2026-23161 in the Linux kernel.

### Security

Fixed CVE-2026-23216 in the Linux kernel.

### Feature

Added support for 590.44.01 and 590.48.01 NVIDIA driver for NVIDIA\_RTX\_PRO\_6000

### Security

Fixed CVE-2026-23198 in the Linux kernel.

### Security

Fixed CVE-2026-23148 in the Linux kernel.

### Security

Fixed CVE-2026-23212 in the Linux kernel.

### Security

Fixed CVE-2025-71225 in the Linux kernel.

### Security

Fixed CVE-2026-23159 in the Linux kernel.

### Security

Fixed CVE-2025-15281 and CVE-2026-0861 in sys-libs/glibc.

### Security

Fixed CVE-2026-23177 in the Linux kernel.

### Security

Fixed CVE-2026-23112 in the Linux kernel.

### Security

Fixed CVE-2026-23179 in the Linux kernel.

### Security

Fixed CVE-2026-23215 in the Linux kernel.

### Security

Fixed KCTF-e3f000f in the Linux kernel.

### Security

Fixed CVE-2026-23204 in the Linux kernel.

### Security

Fixed CVE-2026-23119 in the Linux kernel.

### Security

Fixed CVE-2026-23200 in the Linux kernel.

### Change

Upgraded net-misc/curl to version 8.18.0. This fixes CVE-2025-13034, CVE-2025-14017, CVE-2025-14524, CVE-2025-14819, CVE-2025-15079, and CVE-2025-15224.

### Security

Fixed CVE-2026-23173 in the Linux kernel.

### Security

Fixed CVE-2026-23214 in the Linux kernel.

### Security

Fixed CVE-2026-23199 in the Linux kernel.

### Security

Fixed CVE-2026-23156 in the Linux kernel.

### Security

Fixed CVE-2025-68365 in the Linux kernel.

### Security

Fixed CVE-2026-23205 in the Linux kernel.

### Security

Fixed CVE-2025-68725 in the Linux kernel.

### Security

Fixed CVE-2026-23219 in the Linux kernel.

### Fixed

Added support for NVIDIA driver v580.126.09-grid for NVIDIA\_RTX\_PRO\_6000 GPU type.

### Security

Fixed CVE-2026-23168 in the Linux kernel.

### Feature

Added support for NVIDIA driver v535.288.01, v570.211.01 and v580.126.09.

### Fixed

Upgraded dev-db/sqlite to v3.51.2.

### Fixed

Upgraded app-admin/oslogin to v20260128.00.

### Change

Upgraded containerd to v2.2.1.

### Fixed

Upgraded sys-apps/gentoo-functions to v1.7.6.

### Fixed

Upgraded sys-apps/less to v692.

### Fixed

Upgraded app-admin/google-guest-agent to v20260121.00.

### Fixed

Upgraded app-admin/oslogin to v20260129.00.

### Security

Updated dev-libs/openssl to v3.5.5. This resolves CVE-2025-15467.

### Fixed

Upgraded net-libs/libnetfilter\_conntrack to v1.1.1.

### Security

Fixed CVE-2026-0915 in sys-apps/glibc.

### Security

Fixed KCTF-f8db647 in the Linux kernel.

### Feature

Added support for 590.44.01 and 590.48.01 NVIDIA driver for NVIDIA\_RTX\_PRO\_6000

### Security

Upgraded net-misc/curl to version 8.18.0. This fixes CVE-2025-13034, CVE-2025-14017, CVE-2025-14524, CVE-2025-14819, CVE-2025-15079, and CVE-2025-15224.

### Security

Fixed KCTF-e3f000f in the Linux kernel.

### Fixed

Upgraded sys-process/procps to v4.0.6.

### Security

Updated dev-libs/libxml2 to version 2.14.6. This resolves CVE-2025-6021.

### Security

Fixed CVE-2025-15281 and CVE-2026-0861 in sys-libs/glibc.

### Change

Made it so that /run is mounted as noexec.

### Change

Updated the Linux kernel to v6.12.74.

### Security

Fixed CVE-2025-40147 in the Linux kernel.

### Fixed

Added support for NVIDIA driver v580.126.09-grid for NVIDIA\_RTX\_PRO\_6000 GPU type.

### Fixed

Upgraded net-misc/socat to v1.8.1.0-r1.

### Fixed

Upgraded net-misc/rsync to v3.4.1-r2.

### Fixed

Enabled buffer overflow detection for kernel str/mem functions.

### Change



### cos-125-19216-220-24

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.68](https://cos.googlesource.com/third_party/kernel/+/53881952835848fbf440de93baf50cf22f1e4785 ) | v27.5.1 | v2.1.5 | [See List](https://storage.googleapis.com/cos-tools/19216.220.24/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-23215 in the Linux kernel.

### Security

Fixed CVE-2026-23154 in the Linux kernel.

### Security

Fixed KCTF-f41c5d1 in the Linux kernel.

### Security

Fixed CVE-2026-23161 in the Linux kernel.

### Feature

Added support for 590.44.01 and 590.48.01 NVIDIA driver for NVIDIA\_RTX\_PRO\_6000

### Security

Fixed CVE-2026-23212 in the Linux kernel.

### Security

Fixed CVE-2026-23148 in the Linux kernel.

### Security

Fixed CVE-2026-23159 in the Linux kernel.

### Security

Fixed CVE-2026-23199 in the Linux kernel.

### Security

Fixed CVE-2025-71225 in the Linux kernel.

### Security

Fixed CVE-2025-15281 and CVE-2026-0861 in sys-libs/glibc.

### Security

Upgraded net-misc/curl to version 8.18.0. This fixes CVE-2025-10148, CVE-2025-10966, CVE-2025-13034, CVE-2025-14017, CVE-2025-14524, CVE-2025-14819, CVE-2025-15079, and CVE-2025-15224.

### Security

Fixed CVE-2025-47912, CVE-2025-58185, CVE-2025-58187, CVE-2025-58188, CVE-2025-58189, CVE-2025-61723, CVE-2025-61724, CVE-2025-61726, and CVE-2025-61728 in dev-lang/go.

### Fixed

Upgraded sys-apps/less to v692.

### Security

Fixed CVE-2026-23219 in the Linux kernel.

### Security

Fixed CVE-2026-23193 in the Linux kernel.

### Fixed

Upgraded net-misc/socat to v1.8.1.1.

### Security

Fixed CVE-2026-23214 in the Linux kernel.

### Change

Fixed CVE-2026-23177 in the Linux kernel.

### Fixed

Upgraded net-misc/rsync to v3.4.1-r2.

### Security

Fixed CVE-2026-23198 in the Linux kernel.

### Security

Fixed CVE-2026-23200 in the Linux kernel.

### Security

Fixed CVE-2026-23112 in the Linux kernel.

### Security

Fixed CVE-2026-23173 in the Linux kernel.

### Security

Fixed CVE-2026-23216 in the Linux kernel.

### Security

Fixed CVE-2026-23156 in the Linux kernel.

### Fixed

Upgraded app-admin/sosreport to v4.11.0.

### Security

Fixed CVE-2025-60753 in libarchive.

### Security

Fixed CVE-2026-23205 in the Linux kernel.

### Security

Fixed CVE-2026-23179 in the Linux kernel.

### Fixed

Added support for NVIDIA driver v580.126.09-grid for NVIDIA\_RTX\_PRO\_6000 GPU type.

### Security

Fixed KCTF-e3f000f in the Linux kernel.

### Security

Fixed CVE-2026-23168 in the Linux kernel.

### Change



### cos-113-18244-582-11

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.161](https://cos.googlesource.com/third_party/kernel/+/5c4d6d97af15aedf3768f1e1cef2cdb5a5735ccc ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.582.11/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-23025 in the Linux kernel.

### Security

Fixed CVE-2025-15281 and CVE-2026-0861 in sys-libs/glibc.

### Security

Fixed CVE-2023-54285 in the Linux kernel.

### Security

Fixed CVE-2025-38232 in the Linux kernel.

### Security

Fixed CVE-2026-23010 in the Linux kernel.

### Security

Fixed CVE-2026-23102 in the Linux kernel.

### Security

Fixed CVE-2026-23107 in the Linux kernel.

### Security

Fixed KCTF-f8db647 in the Linux kernel.

### Security

Fixed CVE-2026-23001 in the Linux kernel.

### Security

Fixed CVE-2026-23099 in the Linux kernel.

### Security

Fixed CVE-2026-22998 in the Linux kernel.

### Security

Fixed CVE-2026-23005 in the Linux kernel.

### Security

Fixed CVE-2025-68725 in the Linux kernel.

### Security

Fixed CVE-2026-23011 in the Linux kernel.

### Security

Fixed CVE-2026-23097 in the Linux kernel.

### Security

Fixed CVE-2026-22999 in the Linux kernel.

### Security

Fixed CVE-2026-23085 in the Linux kernel.

### Security

Fixed CVE-2026-23103 in the Linux kernel.

### Security

Fixed CVE-2026-23038 in the Linux kernel.

### Security

Fixed KCTF-f41c5d1 in the Linux kernel.

### Security

Fixed CVE-2026-23095 in the Linux kernel.

### Security

Fixed CVE-2026-23003 in the Linux kernel.

### Security

Fixed CVE-2026-23105 in the Linux kernel.

### Security

Fixed CVE-2026-23069 in the Linux kernel.

### Security

Fixed CVE-2026-23110 in the Linux kernel.

### Change



### cos-117-18613-534-15

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.123](https://cos.googlesource.com/third_party/kernel/+/62eaa6fec6fa6b8cc2b4146e32ae7139de26e9a4 ) | v24.0.9 | v1.7.29 | [See List](https://storage.googleapis.com/cos-tools/18613.534.15/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-23204 in the Linux kernel.

### Security

Fixed CVE-2026-23209 in the Linux kernel.

### Security

Upgraded net-misc/curl to version 8.18.0. This fixes CVE-2025-10148, CVE-2025-10966, CVE-2025-13034, CVE-2025-14017, CVE-2025-14524, CVE-2025-14819, CVE-2025-15079, and CVE-2025-15224.

### Security

Fixed CVE-2026-23205 in the Linux kernel.

### Security

Fixed CVE-2025-15281 and CVE-2026-0861 in sys-libs/glibc.

### Fixed

Upgraded net-misc/socat to v1.8.1.0-r1.

### Security

Fixed CVE-2026-23193 in the Linux kernel.

### Security

Fixed CVE-2026-23179 in the Linux kernel.

### Security

Fixed CVE-2026-23200 in the Linux kernel.

### Security

Fixed CVE-2025-6075 in python.

### Security

Fixed CVE-2026-23176 in the Linux kernel.

### Security

Fixed CVE-2025-60753 in libarchive.

### Security

Fixed KCTF-f41c5d1 in the Linux kernel.

### Security

Fixed CVE-2026-23198 in the Linux kernel.

### Fixed

Upgraded sys-apps/less to v692.

### Security

Fixed CVE-2026-23112 in the Linux kernel.

### Change



### cos-121-18867-381-1

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.122](https://cos.googlesource.com/third_party/kernel/+/648b5918d64d7a9788baa271ec7cb32d9b73c857 ) | v27.5.1 | v2.0.7 | [See List](https://storage.googleapis.com/cos-tools/18867.381.1/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-23159 in the Linux kernel.

### Security

Upgraded net-misc/curl to version 8.18.0. This fixes CVE-2025-10148, CVE-2025-10966, CVE-2025-13034, CVE-2025-14017, CVE-2025-14524, CVE-2025-14819, CVE-2025-15079, and CVE-2025-15224.

### Fixed

Upgraded net-misc/socat to v1.8.1.0-r1.

### Security

Fixed CVE-2026-23168 in the Linux kernel.

### Security

Fixed CVE-2026-23156 in the Linux kernel.

### Fixed

Upgraded sys-apps/less to v692.

---
## 2026-02-20

### Change



### cos-beta-129-19506-0-17

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.67](https://cos.googlesource.com/third_party/kernel/+/6a94838554b0bb000df16504d3a1e893f6822085 ) | v27.5.1 | v2.2.0 | [See List](https://storage.googleapis.com/cos-tools/19506.0.17/lakitu/gpu_driver_versions.textproto) |

### Fixed

Updated kubelet and kubectl to v1.35.0.

### Security

Fixed CVE-2025-47914 and CVE-2025-58181 in dev-go/crypto.

### Fixed

Upgraded dev-db/sqlite to v3.51.1.

### Fixed

Reverted a containerd change which reduced the default soft file descriptor limit for processes in containers to 1024.

### Fixed

Upgraded sys-process/procps to v4.0.5-r3.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.5.

### Feature

Added support for the Lustre 2.14.0\_p224 drivers.

### Security

Fixed CVE-2025-11494 in binutils-libs.

### Fixed

Reduced gcr\_wait\_online retry gap.

### Feature

Disabled DNSSEC by default for COS TPU VMs.

### Security

Fixed CVE-2025-11081, CVE-2025-11082 and CVE-2025-11083 in sys-libs/binutils-libs.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250714 376068 -> 188034 250715 376068

### Security

Fixed CVE-2025-61727 in dev-lang/go.

### Fixed

Updated net-misc/chrony to v4.8.

### Fixed

Upgraded net-misc/openssh to 10.0\_p1.

### Fixed

Upgraded dev-lang/go to v1.23.11.

### Fixed

Upgraded chromeos-base/minijail to v18-r168.

### Fixed

Removed an artifact registry ping that would delay multi-user.target indefinitely for machines with no external IP address.

### Security

Upgraded net-misc/netplan to 1.1.2. This fixes
CVE-2022-4968.

### Fixed

Fixed an issue in app-containers/runc that caused runc to
use more file descriptors than intended.

### Security

Upgraded urllib3 to version 1.26.18. This fixes CVE-2021-33503, CVE-2023-43804, and CVE-2023-45803.

### Fixed

Enabled multiport support for CX-8 devices.

### Security

Added support for Nvidia driver version 535.261.03. This fixes CVE-2025-23286 and CVE-2025-23279.

### Fixed

Made the google-guest-agent more resilient to network link
flakes.

### Feature

Enabled hardware optimized SHA256 algorithms for x86 machines with SSSE3 and AVX/AVX2 instructions and ARM64 machines with SHA-NI and ARMv8 Crypto Extensions.

### Fixed

Upgraded sys-apps/hwdata to v0.400.

### Security

Fixed CVE-2025-11412 in binutils-libs.

### Fixed

Upgraded chromeos-base/google-breakpad to v2026.01.16.201758-r268.

### Feature

Enabled KVM for COS ARM64.

### Security

Upgraded vim & vim-core to version 9.1.1652. This fixes
CVE-2025-53905, CVE-2025-53906, CVE-2025-9390.

### Feature

Added support for NVIDIA driver v535.288.01, v570.211.01 and v580.126.09.

### Change

Updated CONFIG\_BLK\_DEV\_LOOP\_MIN\_COUNT to 0. This allows
unlimited loop devices.

### Feature

Fixed a bug in cos-extensions which would cause GB200 and GB300 devices not to be detected in one code path, which would result in Imex channels not being created by default.

### Feature

Enabled HTCP TCP congestion control algorithm as a module.

### Fixed

Fixed an issue where the cpuidle driver selected for some
machine types would cause inflated reports of high CPU usage.

### Security

Fixed CVE-2025-11495 in binutils-libs.

### Fixed

upgraded net-fs/cifs-utils to v7.4.

### Fixed

Upgraded chromeos-base/chromeos-common-script to v0.0.1-r668.

### Change

Updated dev-libs/openssl to v3.5.4.

### Security

Fixed KCTF-abad3d0 in the Linux kernel.

### Fixed

Upgraded net-libs/libtirpc to v1.3.7-r2.

### Fixed

Upgraded dev-python/coverage to v7.10.7.

### Security

Upgraded open-vm-tools to 13.0.5. This fixes CVE-2025-41244 in anthos variant.

### Feature

Added CPU balloon support for ARM CPUs.

### Feature

Added GB300 support to cos-extensions.

### Feature

Added patches to handle IDPF tx timeouts.

### Feature

Added support for CASFS (Content Addressable Storage File System) as a kernel module.

### Fixed

Upgraded sys-apps/pv to v1.10.1.

### Fixed

Updated cos-gpu-installer to v2.5.10.

### Feature

Added GDRCopy kernel module for NVIDIA drivers.

### Feature

Enabled the google-guest-agent's network management functionality.

### Security

Fixed KCTF-2397e92 in the Linux kernel.

### Security

Updated dev-libs/libxml2 to version 2.14.6. This resolves CVE-2025-6021.

### Security

Fixed KCTF-01d3c84 in the Linux kernel.

### Fixed

Upgraded sys-apps/pv to v1.10.3.

### Feature

Added IPv6 support for machines using the IDPF driver.

### Security

Fixed CVE-2025-13837 in dev-lang/python.

### Fixed

Upgraded app-admin/sudo to v1.9.17\_p2.

### Feature

Configured the cos-gpu-installer to use R580 drivers as the
default GPU drivers.

### Security

Updated sys-apps/coreutils to v9.5. This resolves
CVE-2024-0684.

### Security

Fixed CVE-2025-40212 in the Linux kernel.

### Fixed

Upgraded net-misc/wget to v1.25.0-r1.

### Fixed

Fixed bcache latency spikes.

### Fixed

Upgraded dev-libs/expat to v2.7.3.

### Fixed

Upgraded net-libs/gnutls to v3.8.11.

### Feature

Enabled Software Watchdog as a module.

### Change

Upgraded dev-util/cmake from 3.26.4 to 3.31.9.

### Fixed

Upgraded dev-libs/openssl to 3.5.1.

### Security

Fixed CVE-2025-31133, CVE-2025-52565, and CVE-2025-52881 in
app-containers/runc.

### Security

Added support for Nvidia driver version 570.172.08. This fixes CVE-2025-23279.

### Security

Fixed CVE-2025-40147 in the Linux kernel.

### Fixed

Upgraded sys-libs/libseccomp to v2.6.0-r3.

### Security

Fixed CVE-2025-13836 in dev-lang/python.

### Security

Fixed CVE-2025-6052 in dev-libs/glib.

### Fixed

Added support for NVIDIA driver v535.274.02 and v570.195.03.

### Fixed

Upgraded sys-apps/dmidecode to v3.7.

### Fixed

Upgraded net-misc/socat to v1.8.1.0-r1.

### Change

Added kernel support for bare-metal on the NVIDIA Grace platform.

### Fixed

Fixed a bug where setting MTU above 9000 on ARM systems with a 64k page size would cause IDPF networking to fail.

### Fixed

Upgraded sys-apps/nvme-cli from version 1.6-r1 to version 2.16, added package sys-libs/libnvme.

### Fixed

Reverted a containerd change which reduced the default soft file descriptor limit for processes in containers to 1024.

### Feature

Enabled dynamic vlan configuration for non-primary NICs.

### Fixed

Upgraded sys-apps/pv to v1.10.2.

### Fixed

Upgraded net-misc/rsync to v3.4.1-r2.

### Fixed

Updated sys-libs/readline to v8.3.

### Fixed

Upgraded app-admin/node-problem-detector to v0.8.25.

### Change

Changed the mount options for /mnt/disks to noexec.

### Fixed

Add support for NVIDIA MFT Tools v4.33.0.

### Fixed

Upgraded net-nds/rpcbind to v1.2.8.

### Security

Fixed KCTF-50da4b9 in the Linux kernel.

### Fixed

Partially fixed an issue where excessive contention among writeback kworkers when switching a large number of inodes between cgroups could lead to system unresponsiveness.

### Fixed

Upgraded sys-apps/pv to v1.9.42.

### Fixed

Upgraded app-crypt/mit-krb5 from version 1.20.1 to version 1.22.1.

### Fixed

Upgraded dev-db/sqlite to v3.50.3.

### Fixed

Added support for the Lustre 2.14.0\_p216 drivers.

### Feature

Enabled the Btrfs kernel module.

### Fixed

Upgraded chromeos-base/session\_manager-client to v0.0.1-r2833.

### Fixed

Upgraded dev-lang/go to v1.23.12.

### Fixed

Updated golang.org/x/oauth2, golang.org/x/net, golang.org/x/crypto, and github.com/golang-jwt/jwt/v5 in Docker.

### Fixed

Added binary auth-provider-gcp.

### Change

Upgraded dev-libs/libuv from 1.43.0 to 1.51.0-r1.

### Feature

Added guest support for paravirtualization of cpuids on ARM machines.

### Security

Upgraded sys-libs/binutils-libs to version 2.45. This fixes CVE-2025-8224,CVE-2025-8225 and CVE-2025-1153.

### Fixed

Upgraded sys-process/audit to 4.0.2-r1.

### Fixed

Fixed an issue where cpusets cgroups did not work with
cgroup v1 enabled.

### Feature

Removed the cloud-final.service dependency on multi-user.target which could delay cloud-init user-data scripts indefinitely when long-running startup scripts are used.

### Fixed

Upgraded chromeos-base/debugd-client to v0.0.1-r2737.

### Fixed

Upgraded chromeos-base/chromeos-common-script to v0.0.1-r671.

### Security

Updated dev-python/jinja to v3.1.6. This resolves
CVE-2024-56326, CVE-2024-56201 and CVE-2025-27516.

### Security

Fixed CVE-2025-11413 and CVE-2025-11414 in binutils-libs.

### Fixed

Upgraded sys-apps/makedumpfile to v1.7.8.

### Security

Upgraded dev-vcs/git to version 2.49.1. This fixes CVE-2025-48385, CVE-2025-27613, CVE-2025-27614, CVE-2025-48384, CVE-2025-46835.

### Fixed

Upgraded sys-apps/less to v692.

### Security

Updated dev-python/urllib3 to v2.5.0. This resolves
CVE-2025-50181.

### Fixed

Upgraded app-containers/docker-credential-gcr to v2.1.31

### Security

Fixed KCTF-f41c5d1 in the Linux kernel.

### Security

Fixed CVE-2026-21441 in dev-python/urllib3.

### Fixed

Upgraded chromeos-base/power\_manager-client to v0.0.1-r2972.

### Change

Applied ethtool ring length changes to a4x's first Diorite interface.

### Fixed

Upgraded sys-apps/pv to v1.9.44.

### Feature

Removed the futility program from the root file system.

### Fixed

Upgraded sys-apps/pv to v1.9.34.

### Fixed

Backported various TCPDirect networking fixes.

### Fixed

Upgraded app-admin/sosreport to v4.10.2.

### Feature

Enabled automatic loading of RDMA kernel modules when CX-8 devices are detected.

### Fixed

Upgraded dev-libs/nss to 3.117 and dev-libs/nspr to 4.37.

### Security

Fixed KCTF-134121b in the Linux kernel.

### Fixed

Fixed a kernel bug which caused boot to fail for n4 machine types.

### Fixed

Upgraded sys-process/lsof to v4.99.5.

### Fixed

Upgraded net-misc/curl from 8.12.1 to 8.17.0.

### Change

Updated the Linux kernel to v6.12.67.

### Change

Upgraded dev-libs/json-c from 0.16-r1 to 0.18.0.

### Security

Fixed CVE-2025-12084 in dev-lang/python.

### Feature

Added TDX RTMR support.

### Fixed

Updated app-admin/node-problem-detector to 0.8.21.

### Fixed

Upgraded app-admin/oslogin to v20260116.00.

### Security

Upgraded dev-libs/glib to 2.82.5. This resolves
CVE-2024-52533.

### Fixed

Upgraded app-benchmarks/microbenchmarks to v0.0.1-r21.

### Feature

Added support for the fwctl subsystem and the Mellanox fwctl driver for ARM64.

### Fixed

Fixed a TCPX bug which would sometimes incorrectly report devices as being missing when route cache entries were missing or invalidated.

### Feature

Added support for NVIDIA GB300 devices.

### Fixed

Updated dev-python/requests to v2.32.4.

### Security

Fixed CVE-2025-40256 in the Linux kernel.

### Feature

Added support for zswap in the Linux kernel.

### Fixed

Upgraded sys-apps/file to v5.46-r3.

### Fixed

Installed app-misc/c\_rehash.

### Change

Updated app-containers/runc to v1.4.0.

### Fixed

Upgraded virtual/logger to v0-r2.

### Fixed

Upgraded dev-db/sqlite to v3.50.4.

### Security

Fixed KCTF-60e6489 in the Linux Kernel.

### Feature

Added support for NVIDIA MFT Tools on arm64.

### Fixed

Upgraded sys-apps/gentoo-functions to v1.7.4.

### Feature

Backported support for AMD SEV-SNP SVSM vTPM driver and
configfs-tsm addition for extended attestation protocol.

### Fixed

Upgraded google-guest-configs to v20260121.00.

### Feature

Added support for SCSI logging.

### Fixed

Upgraded sys-apps/kmod to v34.2.

### Fixed

Updated app-containers/cni-plugins to 1.7.1.

### Fixed

Upgraded sys-libs/libcap to v2.77.

### Feature

Added iRDMA support in the Linux kernel.

### Fixed

Updated app-admin/google-osconfig-agent to v20250522.00.

### Fixed

Upgraded app-shells/bash to v5.3.

### Change

Updated app-containers/containerd to v2.2.0.

### Feature

Added ConnectX-8 RDMA support.

### Security

Fixed KCTF-6bb73db in the Linux Kernel.

### Fixed

Updated the dump capture kernel to v6.12.52.

### Security

Fixed CVE-2025-8058 in glibc.

### Change

Added support for A4X-Max NICs.

### Fixed

Upgraded dev-libs/libxslt to version 1.1.43-r1.

### Fixed

Updated golang.org/x/crypto, golang.org/x/net, and
golang.org/x/oauth2 in kubelet and kubectl.

### Fixed

Upgraded net-dns/c-ares to v1.34.6.

### Security

Fixed KCTF-f8db647 in the Linux kernel.

### Change

Enabled Coherent Driver Memory Management by default when installing GPU drivers on GB2000.

### Fixed

Upgraded sys-auth/pambase to v20251104.

### Fixed

Updated app-containers/cri-tools to 1.32.0.

### Security

Fixed KCTF-b441cf3 in the Linux kernel.

### Fixed

Upgraded chromeos-base/shill-client to v0.0.1-r4879.

### Security

Fixed CVE-2025-61729 in dev-lang/go.

### Security

Fixed CVE-2025-66471 and CVE-2025-66418 in dev-python/urllib3.

### Fixed

Made CX-8 NIC naming order deterministic.

### Fixed

Updated toolbox container image tag to v20251002.

### Fixed

Upgraded app-containers/cni-plugins to v1.9.0.

### Feature

Added support for NVIDIA driver v580.105.08 and set it as the default version for all GPU types.

### Fixed

Upgraded app-admin/fluent-bit to v4.2.2.

### Fixed

Upgraded app-emulation/cloud-init to v25.1.4.

---
## 2026-02-19

### Change



### cos-117-18613-534-2

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.123](https://cos.googlesource.com/third_party/kernel/+/55925dbc98fdf4fb587279b50d8bf5691279f7a5 ) | v24.0.9 | v1.7.29 | [See List](https://storage.googleapis.com/cos-tools/18613.534.2/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-23011 in the Linux kernel.

### Security

Fixed CVE-2026-23103 in the Linux kernel.

### Security

Fixed CVE-2026-23005 in the Linux kernel.

### Feature

Added support for NVIDIA driver v535.288.01, v570.211.01 and v580.126.09.

### Security

Fixed CVE-2026-23069 in the Linux kernel.

### Security

Fixed CVE-2025-22121 in the Linux kernel.

### Security

Fixed CVE-2026-23097 in the Linux kernel.

### Fixed

Upgraded net-libs/libtirpc to v1.3.7.

### Security

Fixed CVE-2025-38232 in the Linux kernel.

### Security

Fixed CVE-2026-23025 in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: kernel.tainted: 4608 -> 4096

### Security

Fixed CVE-2026-23105 in the Linux kernel.

### Security

Fixed CVE-2026-23038 in the Linux kernel.

### Fixed

Upgraded sys-libs/libcap to v2.77.

### Security

Fixed CVE-2026-23001 in the Linux kernel.

### Security

Fixed CVE-2026-23010 in the Linux kernel.

### Security

Fixed CVE-2026-23110 in the Linux kernel.

### Security

Fixed CVE-2026-22998 in the Linux kernel.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.4.

### Announcement

This is an [LTS Refresh release.](https://docs.cloud.google.com/container-optimized-os/docs/concepts/versioning#lts_refresh_releases)

### Security

Fixed CVE-2026-23099 in the Linux kernel.

### Security

Fixed CVE-2026-23095 in the Linux kernel.

### Security

Fixed CVE-2026-23107 in the Linux kernel.

### Security

Fixed CVE-2026-23003 in the Linux kernel.

### Security

Fixed CVE-2025-68725 in the Linux kernel.

### Security

Fixed CVE-2026-23054 in the Linux kernel.

### Security

Fixed CVE-2026-23083 in the Linux kernel.

### Security

Fixed CVE-2026-22999 in the Linux kernel.

### Security

Updated dev-libs/libxml2 to version 2.14.6. This resolves CVE-2025-6021.

### Security

Fixed CVE-2026-23085 in the Linux kernel.

### Change



### cos-121-18867-294-134

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.122](https://cos.googlesource.com/third_party/kernel/+/fb58ee65b976db7511889e450eea774c01a7e705 ) | v27.5.1 | v2.0.7 | [See List](https://storage.googleapis.com/cos-tools/18867.294.134/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-37920 in the Linux kernel.

### Security

Fixed CVE-2026-23011 in the Linux kernel.

### Security

Fixed CVE-2026-23099 in the Linux kernel.

### Security

Updated dev-libs/libxml2 to version 2.14.6. This resolves CVE-2025-6021.

### Security

Fixed CVE-2026-23083 in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: kernel.tainted: 4608 -> 4096

### Security

Fixed CVE-2026-22998 in the Linux kernel.

### Security

Fixed CVE-2026-23069 in the Linux kernel.

### Security

Fixed CVE-2026-22999 in the Linux kernel.

### Security

Fixed CVE-2026-23003 in the Linux kernel.

### Security

Fixed CVE-2026-23001 in the Linux kernel.

### Security

Fixed CVE-2025-38232 in the Linux kernel.

### Security

Fixed KCTF-f8db647 in the Linux kernel.

### Security

Fixed CVE-2026-23005 in the Linux kernel.

### Announcement

This is an [LTS Refresh release.](https://docs.cloud.google.com/container-optimized-os/docs/concepts/versioning#lts_refresh_releases)

### Security

Fixed CVE-2026-23038 in the Linux kernel.

### Security

Fixed CVE-2026-23105 in the Linux kernel.

### Security

Fixed CVE-2026-23095 in the Linux kernel.

### Security

Fixed CVE-2025-68725 in the Linux kernel.

### Security

Fixed CVE-2026-23010 in the Linux kernel.

### Security

Fixed CVE-2026-23097 in the Linux kernel.

### Security

Fixed CVE-2024-57994 in the Linux kernel.

### Security

Fixed CVE-2026-23103 in the Linux kernel.

### Security

Fixed KCTF-f41c5d1 in the Linux kernel.

### Security

Fixed CVE-2026-23085 in the Linux kernel.

### Change



### cos-125-19216-220-9

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.68](https://cos.googlesource.com/third_party/kernel/+/0f7fdc11309c4368bee6047b0946cf23a718ec27 ) | v27.5.1 | v2.1.5 | [See List](https://storage.googleapis.com/cos-tools/19216.220.9/lakitu/gpu_driver_versions.textproto) |

### Feature

Added CPU balloon support for Arm CPUs.

### Fixed

Upgraded google-guest-configs to v20260121.00.

### Fixed

Upgraded net-nds/rpcbind to v1.2.8.

### Fixed

Upgraded sys-auth/pambase to v20251104.

### Security

Fixed KCTF-f8db647 in the Linux kernel.

### Fixed

Upgraded sys-libs/libcap to v2.77.

### Announcement

This is an [LTS Refresh release.](https://docs.cloud.google.com/container-optimized-os/docs/concepts/versioning#lts_refresh_releases)

### Fixed

Upgraded sys-apps/gentoo-functions to v1.7.4.

### Fixed

Upgraded net-misc/socat to v1.8.1.0-r1.

### Change

Runtime sysctl changes:

* Changed: kernel.tainted: 4608 -> 4096

### Fixed

Upgraded dev-libs/expat to v2.7.3.

### Fixed

Upgraded app-containers/docker-registry-test to v2.8.3.

### Feature

Added guest support for paravirtualization of cpuids on Arm machines.

### Fixed

Upgraded net-libs/libtirpc to v1.3.7.

---
## 2026-02-10

### Fixed

Upgraded sys-libs/libcap to v2.77.

### Security

Updated dev-libs/libxml2 to version 2.14.6. This resolves CVE-2025-6021.

### Fixed

Upgraded app-admin/google-guest-configs to v20251014.00.

### Change



### cos-113-18244-582-2

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.161](https://cos.googlesource.com/third_party/kernel/+/da4d584d21d831be3c46b5c3d188cae522848c2e ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.582.2/lakitu/gpu_driver_versions.textproto) |

### Announcement

This is an [LTS Refresh release.](https://docs.cloud.google.com/container-optimized-os/docs/concepts/versioning#lts_refresh_releases)

### Fixed

Upgraded net-libs/libtirpc to v1.3.7.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.4.

### Change



### cos-125-19216-104-149

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.55](https://cos.googlesource.com/third_party/kernel/+/1b1e2b01ac575e6ecc5a3a83615620cc2fd27c45 ) | v27.5.1 | v2.1.5 | [See List](https://storage.googleapis.com/cos-tools/19216.104.149/lakitu/gpu_driver_versions.textproto) |

### Feature

Added support for NVIDIA driver v535.288.01, v570.211.01 and v580.126.09.

### Feature

Enabled TC Traffic Police as a module.

### Security

Fixed CVE-2026-23023 in the Linux kernel.

### Security

Fixed CVE-2025-71183 in the Linux kernel.

### Fixed

Fixed TCPX performance issues.

### Security

Fixed CVE-2026-23038 in the Linux kernel.

### Feature

Added support for NVIDIA driver v535.288.01, v570.211.01 and v580.126.09.

### Security

Fixed CVE-2024-57982 in the Linux kernel.

### Security

Fixed CVE-2024-49968 in the Linux kernel.

### Change



### cos-121-18867-294-116

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.113](https://cos.googlesource.com/third_party/kernel/+/46f5bcaacd71195ddc14cf9fd99c7908891efae7 ) | v27.5.1 | v2.0.7 | [See List](https://storage.googleapis.com/cos-tools/18867.294.116/lakitu/gpu_driver_versions.textproto) |

---
## 2026-02-03

### Change



### cos-dev-129-19506-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.67](https://cos.googlesource.com/third_party/kernel/+/1c4b37fda000c09fb986f28b1dcc4a063cfe47bc ) | v27.5.1 | v2.2.0 | [See List](https://storage.googleapis.com/cos-tools/19506.0.0/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded chromeos-base/power\_manager-client to v0.0.1-r2972.

### Fixed

Upgraded net-libs/gnutls to v3.8.11.

### Fixed

Upgraded sys-apps/dmidecode to v3.7.

### Fixed

Upgraded chromeos-base/session\_manager-client to v0.0.1-r2833.

### Security

Fixed KCTF-50da4b9 in the Linux kernel.

### Feature

Removed the futility program from the root file system.

### Security

Fixed CVE-2025-61729 in dev-lang/go.

### Fixed

Upgraded app-crypt/mit-krb5 from version 1.20.1 to version 1.22.1.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250715 376068 -> 188034 250714 376068

### Security

Fixed CVE-2025-61727 in dev-lang/go.

### Change

Upgrade dev-libs/json-c from 0.16-r1 to 0.18.0.

### Fixed

Added binary auth-provider-gcp.

### Change

Updated app-containers/runc to v1.4.0.

### Fixed

Upgraded app-admin/fluent-bit to v4.2.2.

### Fixed

Upgraded sys-apps/nvme-cli from version 1.6-r1 to version 2.16, added package sys-libs/libnvme.

### Fixed

Updated cos-gpu-installer to v2.5.10.

### Fixed

Upgraded sys-apps/less to v691.

### Fixed

Upgraded app-admin/google-guest-configs to v20260112.00.

### Fixed

Upgraded app-containers/docker-credential-gcr to v2.1.31

### Fixed

Upgraded chromeos-base/google-breakpad to v2026.01.12.054131-r266.

### Fixed

Upgraded app-containers/cni-plugins to v1.9.0.

### Fixed

Upgraded app-shells/bash to v5.3.

### Security

Fixed CVE-2025-13837 in dev-lang/python.

### Fixed

Upgraded dev-db/sqlite to v3.51.1.

### Security

Fixed CVE-2025-66471 and CVE-2025-66418 in dev-python/urllib3.

### Feature

Added support for CASFS (Content Addressable Storage File System) as a kernel module.

### Fixed

Upgraded chromeos-base/chromeos-common-script to v0.0.1-r671.

### Fixed

Upgraded google-guest-configs to v20260121.00.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.5.

### Fixed

Updated kubelet and kubectl to v1.35.0.

### Change

Made it so that /mnt/disks is mounted as noexec.

### Fixed

Upgraded sys-apps/pv to v1.10.3.

### Change

Updated dev-libs/openssl to v3.5.4.

### Fixed

Upgraded chromeos-base/debugd-client to v0.0.1-r2737.

### Fixed

Upgraded app-admin/sosreport to v4.10.2.

### Security

Fixed CVE-2025-12084 in dev-lang/python.

### Fixed

Updated sys-libs/readline to v8.3.

### Change

Upgrade dev-libs/libuv from 1.43.0 to 1.51.0-r1.

### Security

Fixed KCTF-2397e92 in the Linux kernel.

### Change

Updated the Linux kernel to v6.12.67.

### Fixed

Upgraded app-admin/oslogin to v20260116.00.

### Fixed

Upgraded chromeos-base/google-breakpad to v2026.01.16.201758-r268.

### Change

Updated CONFIG\_BLK\_DEV\_LOOP\_MIN\_COUNT to 0. This allows
unlimited loop devices.

### Fixed

Upgraded sys-apps/kmod to v34.2.

### Fixed

Upgraded net-misc/socat to v1.8.1.0.

### Change

Updated app-containers/containerd to v2.2.0.

### Security

Fixed CVE-2026-21441 in dev-python/urllib3.

### Fixed

Upgraded net-dns/c-ares to v1.34.6.

### Fixed

Upgraded sys-libs/libseccomp to v2.6.0-r3.

### Fixed

Upgraded app-benchmarks/microbenchmarks to v0.0.1-r21.

### Security

Fixed CVE-2025-13836 in dev-lang/python.

### Fixed

Upgraded chromeos-base/google-breakpad to v2025.12.22.204548-r263.

### Change

Upgrade dev-util/cmake from 3.26.4 to 3.31.9.

### Change



### cos-125-19216-104-133

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.55](https://cos.googlesource.com/third_party/kernel/+/d79e2a3f722af5d20208d089d7da9b07124ea6a7 ) | v27.5.1 | v2.1.5 | [See List](https://storage.googleapis.com/cos-tools/19216.104.133/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-71148 in the Linux kernel.

### Security

Fixed CVE-2025-71151 in the Linux kernel.

### Security

Fixed CVE-2026-22994 in the Linux kernel.

### Security

Fixed CVE-2026-22979 in the Linux kernel.

### Security

Fixed CVE-2026-22998 in the Linux kernel.

### Security

Fixed CVE-2026-22980 in the Linux kernel.

### Security

Fixed CVE-2026-23011 in the Linux kernel.

### Security

Fixed CVE-2025-38591 in the Linux kernel.

### Security

Fixed CVE-2026-23005 in the Linux kernel.

### Security

Fixed CVE-2026-22976 in the Linux kernel.

### Security

Fixed CVE-2026-23010 in the Linux kernel.

### Security

Fixed KCTF-50da4b9 in the Linux kernel.

### Security

Fixed CVE-2025-71160 in the Linux kernel.

### Security

Fixed CVE-2025-71157 in the Linux kernel.

### Security

Fixed CVE-2026-22996 in the Linux kernel.

### Security

Fixed KCTF-2397e92 in the Linux kernel.

### Security

Fixed CVE-2026-23003 in the Linux kernel.

### Security

Fixed CVE-2026-22989 in the Linux kernel.

### Security

Fixed CVE-2025-40149 in the Linux kernel.

### Security

Fixed CVE-2026-22988 in the Linux kernel.

### Security

Fixed CVE-2026-23002 in the Linux kernel.

### Security

Fixed CVE-2025-71149 in the Linux kernel.

### Security

Fixed CVE-2026-22977 in the Linux kernel.

### Security

Fixed CVE-2026-22999 in the Linux kernel.

### Security

Fixed CVE-2026-23001 in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: kernel.tainted: 4096 -> 4608

### Security

Fixed CVE-2025-71156 in the Linux kernel.

### Security

Fixed CVE-2026-0915 in sys-apps/glibc.

### Security

Fixed CVE-2026-23000 in the Linux kernel.

### Change



### cos-121-18867-294-112

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.113](https://cos.googlesource.com/third_party/kernel/+/ae5e8e39e06320f6f9149d3e219c57bef0d7f151 ) | v27.5.1 | v2.0.7 | [See List](https://storage.googleapis.com/cos-tools/18867.294.112/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-71148 in the Linux kernel.

### Security

Fixed KCTF-2397e92 in the Linux kernel.

### Security

Fixed CVE-2025-71151 in the Linux kernel.

### Feature

Enabled TC Traffic Police as a module.

### Security

Fixed CVE-2026-22994 in the Linux kernel.

### Security

Fixed CVE-2026-22988 in the Linux kernel.

### Security

Fixed CVE-2025-71160 in the Linux kernel.

### Security

Fixed CVE-2026-22976 in the Linux kernel.

### Security

Fixed CVE-2026-22979 in the Linux kernel.

### Security

Fixed CVE-2026-22980 in the Linux kernel.

### Security

Fixed CVE-2025-71149 in the Linux kernel.

### Security

Fixed CVE-2026-22977 in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: kernel.tainted: 4096 -> 4608

### Security

Fixed KCTF-50da4b9 in the Linux kernel.

### Security

Fixed CVE-2025-22111 in the Linux kernel.

### Security

Fixed CVE-2026-0915 in sys-apps/glibc.

### Change



### cos-117-18613-439-120

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.111](https://cos.googlesource.com/third_party/kernel/+/1587565bad32343ed4bfeb5fd619967ed3db343a ) | v24.0.9 | v1.7.29 | [See List](https://storage.googleapis.com/cos-tools/18613.439.120/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-71151 in the Linux kernel.

### Security

Fixed CVE-2026-22977 in the Linux kernel.

### Security

Fixed CVE-2026-22979 in the Linux kernel.

### Security

Fixed CVE-2026-22980 in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: kernel.tainted: 4096 -> 4608

### Security

Fixed KCTF-50da4b9 in the Linux kernel.

### Security

Fixed KCTF-2397e92 in the Linux kernel.

### Security

Fixed CVE-2026-0915 in sys-apps/glibc.

### Security

Fixed CVE-2026-22994 in the Linux kernel.

### Security

Fixed CVE-2025-71148 in the Linux kernel.

### Security

Fixed CVE-2026-22988 in the Linux kernel.

### Security

Fixed CVE-2026-22976 in the Linux kernel.

### Security

Fixed CVE-2025-71149 in the Linux kernel.

### Security

Fixed CVE-2025-71160 in the Linux kernel.

### Change



### cos-113-18244-521-98

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.155](https://cos.googlesource.com/third_party/kernel/+/ddebac76ba109e1bec46dd70ce8260528fc79065 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.521.98/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-0915 in sys-apps/glibc.

### Security

Fixed CVE-2026-22988 in the Linux kernel.

### Fixed

Upgraded sys-apps/less to v691.

### Security

Fixed KCTF-50da4b9 in the Linux kernel.

### Security

Fixed KCTF-2397e92 in the Linux kernel.

### Security

Fixed CVE-2026-22977 in the Linux kernel.

### Security

Fixed CVE-2026-22979 in the Linux kernel.

### Security

Fixed CVE-2024-49968 in the Linux kernel.

### Security

Fixed CVE-2026-22994 in the Linux kernel.

### Security

Fixed CVE-2026-22980 in the Linux kernel.

### Security

Fixed CVE-2025-71149 in the Linux kernel.

### Security

Fixed CVE-2026-22976 in the Linux kernel.

---
## 2026-01-28

### Change



### cos-117-18613-439-108

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.111](https://cos.googlesource.com/third_party/kernel/+/50c02274e65e7795a63e00fc825404e1c33caad8 ) | v24.0.9 | v1.7.29 | [See List](https://storage.googleapis.com/cos-tools/18613.439.108/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-22111 in the Linux kernel.

### Security

Updated dev-libs/openssl to v3.0.19. This resolves CVE-2025-15467.

### Security

Fixed CVE-2025-71084 in the Linux kernel.

### Security

Fixed CVE-2025-68259 in the Linux kernel.

### Security

Fixed CVE-2025-71118 in the Linux kernel.

### Security

Fixed CVE-2025-68261 in the Linux kernel.

### Security

Fixed CVE-2025-71131 in the Linux kernel.

### Security

Fixed CVE-2025-13836 in dev-lang/python.

### Security

Fixed CVE-2025-68814 in the Linux kernel.

### Security

Fixed CVE-2025-68816 in the Linux kernel.

### Security

Fixed CVE-2025-38129 in the Linux kernel.

### Security

Fixed CVE-2025-71077 in the Linux kernel.

### Security

Fixed CVE-2025-71125 in the Linux kernel.

### Security

Fixed CVE-2025-38022 in the Linux kernel.

### Security

Fixed CVE-2025-68821 in the Linux kernel.

### Fixed

Upgraded sys-apps/less to v691.

### Security

Fixed CVE-2025-68744 in the Linux kernel.

### Security

Fixed CVE-2026-21441 in dev-python/urllib3.

### Security

Fixed CVE-2024-57982 in the Linux kernel.

### Security

Fixed CVE-2025-71068 in the Linux kernel.

### Security

Fixed CVE-2025-71098 in the Linux kernel.

### Security

Fixed CVE-2025-13837 in dev-lang/python.

### Security

Fixed CVE-2025-71113 in the Linux kernel.

### Security

Fixed CVE-2025-68794 in the Linux kernel.

### Fixed

Installed app-misc/c\_rehash, which was unintentionally removed after the dev-libs/openssl update.

### Security

Fixed CVE-2025-71104 in the Linux kernel.

### Security

Fixed CVE-2025-68798 in the Linux kernel.

### Security

Fixed CVE-2025-68788 in the Linux kernel.

### Security

Fixed CVE-2025-68813 in the Linux kernel.

### Security

Fixed CVE-2025-68780 in the Linux kernel.

### Security

Fixed CVE-2025-68265 in the Linux kernel.

### Security

Fixed CVE-2025-68764 in the Linux kernel.

### Security

Fixed CVE-2025-68756 in the Linux kernel.

### Security

Fixed CVE-2025-68803 in the Linux kernel.

### Security

Fixed CVE-2025-68795 in the Linux kernel.

### Security

Fixed CVE-2025-68264 in the Linux kernel.

### Security

Fixed CVE-2025-71089 in the Linux kernel.

### Security

Fixed CVE-2025-68349 in the Linux kernel.

### Security

Fixed CVE-2025-71123 in the Linux kernel.

### Security

Fixed CVE-2025-68740 in the Linux kernel.

### Security

Fixed CVE-2025-71096 in the Linux kernel.

### Security

Fixed CVE-2025-71102 in the Linux kernel.

### Security

Fixed CVE-2024-49968 in the Linux kernel.

### Security

Fixed CVE-2025-71120 in the Linux kernel.

### Security

Fixed CVE-2025-68820 in the Linux kernel.

### Security

Fixed CVE-2025-68363 in the Linux kernel.

### Security

Fixed CVE-2025-68782 in the Linux kernel.

### Security

Fixed CVE-2025-68724 in the Linux kernel.

### Security

Fixed CVE-2025-68775 in the Linux kernel.

### Security

Fixed CVE-2025-68337 in the Linux kernel.

### Security

Fixed CVE-2025-71097 in the Linux kernel.

### Change



### cos-121-18867-294-100

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.113](https://cos.googlesource.com/third_party/kernel/+/7c8659e7ea01e6439fb9c0ebec1014543bf25250 ) | v27.5.1 | v2.0.7 | [See List](https://storage.googleapis.com/cos-tools/18867.294.100/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-68814 in the Linux kernel.

### Security

Fixed CVE-2025-68740 in the Linux kernel.

### Fixed

Upgraded sys-apps/less to v691.

### Security

Fixed CVE-2025-68337 in the Linux kernel.

### Security

Fixed CVE-2025-71068 in the Linux kernel.

### Security

Fixed CVE-2025-71120 in the Linux kernel.

### Security

Fixed CVE-2025-68780 in the Linux kernel.

### Security

Fixed CVE-2025-68821 in the Linux kernel.

### Security

Fixed CVE-2025-71097 in the Linux kernel.

### Security

Fixed CVE-2025-68259 in the Linux kernel.

### Security

Fixed CVE-2025-68363 in the Linux kernel.

### Security

Updated dev-libs/openssl to v3.0.19. This resolves CVE-2025-15467.

### Security

Fixed CVE-2025-71118 in the Linux kernel.

### Security

Fixed CVE-2025-68775 in the Linux kernel.

### Security

Fixed CVE-2025-68820 in the Linux kernel.

### Security

Fixed CVE-2025-68724 in the Linux kernel.

### Security

Fixed CVE-2025-68756 in the Linux kernel.

### Security

Fixed CVE-2025-13837 in dev-lang/python.

### Security

Fixed CVE-2025-68744 in the Linux kernel.

### Security

Fixed CVE-2025-71104 in the Linux kernel.

### Security

Fixed CVE-2025-71077 in the Linux kernel.

### Fixed

Installed app-misc/c\_rehash, which was unintentionally removed after the dev-libs/openssl update.

### Security

Fixed CVE-2025-68816 in the Linux kernel.

### Security

Fixed CVE-2025-13836 in dev-lang/python.

### Security

Fixed CVE-2025-71125 in the Linux kernel.

### Security

Fixed CVE-2025-71102 in the Linux kernel.

### Security

Fixed CVE-2025-68349 in the Linux kernel.

### Security

Fixed CVE-2025-71084 in the Linux kernel.

### Security

Fixed CVE-2025-68264 in the Linux kernel.

### Security

Fixed CVE-2025-68798 in the Linux kernel.

### Security

Fixed CVE-2025-71123 in the Linux kernel.

### Security

Fixed CVE-2025-68795 in the Linux kernel.

### Security

Fixed CVE-2025-71131 in the Linux kernel.

### Security

Fixed CVE-2025-38022 in the Linux kernel.

### Security

Fixed CVE-2026-21441 in dev-python/urllib3.

### Security

Fixed CVE-2025-68782 in the Linux kernel.

### Security

Fixed CVE-2025-71098 in the Linux kernel.

### Security

Fixed CVE-2025-68265 in the Linux kernel.

### Security

Fixed CVE-2025-68794 in the Linux kernel.

### Fixed

Upgraded app-admin/sosreport to v4.10.2.

### Security

Fixed CVE-2025-68261 in the Linux kernel.

### Security

Fixed CVE-2025-71089 in the Linux kernel.

### Security

Fixed CVE-2025-68788 in the Linux kernel.

### Security

Fixed CVE-2025-38129 in the Linux kernel.

### Security

Fixed CVE-2025-71096 in the Linux kernel.

### Security

Fixed CVE-2025-71113 in the Linux kernel.

### Security

Fixed CVE-2025-68764 in the Linux kernel.

### Security

Fixed CVE-2025-68813 in the Linux kernel.

### Change



### cos-113-18244-521-88

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.155](https://cos.googlesource.com/third_party/kernel/+/cf2b03d70c085364cc03f0b8a1f770b054cce832 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.521.88/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2026-21441 in dev-python/urllib3.

### Security

Fixed CVE-2025-68816 in the Linux kernel.

### Security

Fixed CVE-2025-68795 in the Linux kernel.

### Security

Fixed CVE-2025-71125 in the Linux kernel.

### Security

Fixed CVE-2025-13836 in dev-lang/python.

### Security

Fixed CVE-2025-71113 in the Linux kernel.

### Security

Fixed CVE-2025-13837 in dev-lang/python.

### Security

Fixed CVE-2025-71118 in the Linux kernel.

### Security

Fixed CVE-2025-71102 in the Linux kernel.

### Fixed

Installed app-misc/c\_rehash, which was unintentionally removed after the dev-libs/openssl update.

### Security

Fixed CVE-2025-71131 in the Linux kernel.

### Security

Fixed CVE-2025-71123 in the Linux kernel.

### Security

Updated dev-libs/openssl to v3.0.19. This resolves CVE-2025-15467.

### Security

Fixed CVE-2025-71120 in the Linux kernel.

### Security

Fixed CVE-2025-71104 in the Linux kernel.

### Change



### cos-125-19216-104-126

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.55](https://cos.googlesource.com/third_party/kernel/+/46c2d01887bed5038cc2b8bbd801ae2f7985e7f0 ) | v27.5.1 | v2.1.5 | [See List](https://storage.googleapis.com/cos-tools/19216.104.126/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded sys-apps/less to v691.

### Security

Fixed CVE-2025-13836 in dev-lang/python.

### Security

Updated dev-libs/openssl to v3.5.5. This resolves CVE-2025-15467.

### Security

Fixed CVE-2026-21441 in dev-python/urllib3.

### Fixed

Upgraded app-admin/sosreport to v4.10.2.

---
## 2026-01-23

### Change



### cos-125-19216-104-117

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.55](https://cos.googlesource.com/third_party/kernel/+/fc34d54f830a07ff0b7ee3b4f6273acf2d6099de ) | v27.5.1 | v2.1.5 | [See List](https://storage.googleapis.com/cos-tools/19216.104.117/lakitu/gpu_driver_versions.textproto) |

### Fixed

Fixed a performance issue in TCPX.

### Security

Fixed CVE-2025-71141 in the Linux kernel.

### Security

Fixed CVE-2025-13837 in dev-lang/python.

---
## 2026-01-20

### Change



### cos-125-19216-104-113

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.55](https://cos.googlesource.com/third_party/kernel/+/c3275d29487cb867b01fadabaae9e498686a1ad3 ) | v27.5.1 | v2.1.5 | [See List](https://storage.googleapis.com/cos-tools/19216.104.113/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-68810 in the Linux kernel.

### Security

Fixed CVE-2025-71098 in the Linux kernel.

### Security

Fixed CVE-2025-68261 in the Linux kernel.

### Security

Fixed CVE-2025-68259 in the Linux kernel.

### Change

Applied ethtool ring length changes to a4x's first Diorite interface.

### Security

Fixed CVE-2025-71113 in the Linux kernel.

### Security

Fixed CVE-2025-68816 in the Linux kernel.

### Security

Fixed CVE-2025-68372 in the Linux kernel.

### Security

Fixed CVE-2025-71067 in the Linux kernel.

### Security

Fixed CVE-2025-71068 in the Linux kernel.

### Security

Fixed CVE-2025-68374 in the Linux kernel.

### Security

Fixed CVE-2025-71104 in the Linux kernel.

### Security

Fixed CVE-2025-68778 in the Linux kernel.

### Security

Applied urllib3 patch for CVE-2024-37891.

### Security

Fixed CVE-2025-68206 in the Linux kernel.

### Feature

Enabled guest support for NVIDIA virtual command queues (CMDQV).

### Security

Fixed CVE-2025-68775 in the Linux kernel.

### Security

Fixed CVE-2025-61727 in dev-lang/go.

### Security

Fixed CVE-2025-68363 in the Linux kernel.

### Security

Fixed CVE-2025-71131 in the Linux kernel.

### Security

Fixed CVE-2025-71072 in the Linux kernel.

### Security

Fixed CVE-2025-61729 in dev-lang/go.

### Security

Fixed CVE-2025-71089 in the Linux kernel.

### Security

Fixed CVE-2025-68801 in the Linux kernel.

### Fixed

Updated cos-gpu-installer to v2.5.10.

### Security

Fixed CVE-2025-68814 in the Linux kernel.

### Security

Fixed CVE-2025-71118 in the Linux kernel.

### Security

Fixed CVE-2025-68803 in the Linux kernel.

### Security

Fixed CVE-2025-68740 in the Linux kernel.

### Security

Fixed CVE-2025-68782 in the Linux kernel.

### Security

Fixed CVE-2025-68366 in the Linux kernel.

### Security

Fixed CVE-2025-68780 in the Linux kernel.

### Security

Fixed CVE-2025-68349 in the Linux kernel.

### Security

Fixed CVE-2025-71097 in the Linux kernel.

### Security

Fixed CVE-2025-71125 in the Linux kernel.

### Security

Fixed CVE-2025-68369 in the Linux kernel.

### Security

Fixed CVE-2025-68265 in the Linux kernel.

### Security

Fixed CVE-2025-12084 in dev-lang/python.

### Security

Fixed CVE-2025-68744 in the Linux kernel.

### Security

Fixed CVE-2025-71134 in the Linux kernel.

### Security

Fixed CVE-2025-68724 in the Linux kernel.

### Security

Fixed CVE-2025-68794 in the Linux kernel.

### Security

Fixed CVE-2025-68821 in the Linux kernel.

### Security

Fixed CVE-2025-68727 in the Linux kernel.

### Security

Fixed CVE-2025-71080 in the Linux kernel.

### Security

Fixed CVE-2025-22111 in the Linux kernel.

### Security

Fixed CVE-2025-71096 in the Linux kernel.

### Security

Fixed CVE-2025-71135 in the Linux kernel.

### Security

Fixed CVE-2025-68795 in the Linux kernel.

### Fixed

Updated dev-libs/openssl to v3.5.4.

### Security

Fixed CVE-2025-68820 in the Linux kernel.

### Security

Fixed CVE-2025-71123 in the Linux kernel.

### Security

Fixed CVE-2025-68264 in the Linux kernel.

### Security

Fixed CVE-2025-38234 in the Linux kernel.

### Security

Fixed CVE-2025-71077 in the Linux kernel.

### Security

Fixed CVE-2025-68788 in the Linux kernel.

### Security

Fixed CVE-2025-68728 in the Linux kernel.

### Security

Fixed CVE-2025-68811 in the Linux kernel.

### Security

Fixed CVE-2025-68348 in the Linux kernel.

### Security

Fixed CVE-2025-68800 in the Linux kernel.

### Security

Fixed CVE-2025-71102 in the Linux kernel.

### Security

Fixed CVE-2025-68813 in the Linux kernel.

### Security

Fixed CVE-2025-71120 in the Linux kernel.

### Security

Fixed CVE-2025-68337 in the Linux kernel.

### Security

Fixed CVE-2025-68742 in the Linux kernel.

### Security

Fixed CVE-2025-71084 in the Linux kernel.

### Security

Fixed CVE-2025-40325 in the Linux kernel.

### Security

Fixed CVE-2025-68798 in the Linux kernel.

### Change



### cos-113-18244-521-74

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.155](https://cos.googlesource.com/third_party/kernel/+/06ffda9ccf58dca3b8a10277998fdd686fd701f4 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.521.74/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-71096 in the Linux kernel.

### Security

Fixed CVE-2025-61727 in dev-lang/go.

### Security

Applied urllib3 patch for CVE-2024-37891.

### Security

Fixed CVE-2025-68782 in the Linux kernel.

### Security

Fixed CVE-2025-68813 in the Linux kernel.

### Security

Fixed CVE-2025-61729 in dev-lang/go.

### Security

Fixed CVE-2025-68788 in the Linux kernel.

### Security

Fixed CVE-2025-68780 in the Linux kernel.

### Security

Fixed CVE-2025-68264 in the Linux kernel.

### Security

Fixed CVE-2025-68821 in the Linux kernel.

### Security

Fixed CVE-2025-22111 in the Linux kernel.

### Security

Fixed CVE-2025-71084 in the Linux kernel.

### Security

Fixed CVE-2025-71077 in the Linux kernel.

### Security

Fixed CVE-2025-68740 in the Linux kernel.

### Security

Fixed CVE-2025-68803 in the Linux kernel.

### Security

Fixed CVE-2025-68814 in the Linux kernel.

### Security

Fixed CVE-2025-71098 in the Linux kernel.

### Security

Fixed CVE-2025-12084 in dev-lang/python.

### Security

Fixed CVE-2025-68798 in the Linux kernel.

### Security

Fixed CVE-2025-68261 in the Linux kernel.

### Security

Fixed CVE-2025-38022 in the Linux kernel.

### Security

Fixed CVE-2025-71097 in the Linux kernel.

### Security

Fixed CVE-2025-68724 in the Linux kernel.

### Security

Fixed CVE-2025-68349 in the Linux kernel.

### Security

Fixed CVE-2025-38129 in the Linux kernel.

### Security

Fixed CVE-2025-68363 in the Linux kernel.

### Security

Fixed CVE-2025-68337 in the Linux kernel.

### Fixed

Updated dev-libs/openssl to v3.0.18

### Security

Fixed CVE-2025-68820 in the Linux kernel.

### Change



### cos-117-18613-439-92

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.111](https://cos.googlesource.com/third_party/kernel/+/6d08f5d4ac61d058c2507b97ca2101b22c79a8c1 ) | v24.0.9 | v1.7.29 | [See List](https://storage.googleapis.com/cos-tools/18613.439.92/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-40350 in the Linux kernel.

### Security

Fixed CVE-2025-61727 in dev-lang/go.

### Security

Applied urllib3 patch for CVE-2024-37891.

### Security

Fixed CVE-2025-61729 in dev-lang/go.

### Security

Fixed CVE-2025-40350 in the Linux kernel.

### Security

Fixed CVE-2025-12084 in dev-lang/python.

### Security

Fixed CVE-2025-40350 in the Linux kernel.

### Change



### cos-121-18867-294-88

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.113](https://cos.googlesource.com/third_party/kernel/+/97e2b5284efaa0c1d58fe37dd438d4f1e64a835f ) | v27.5.1 | v2.0.7 | [See List](https://storage.googleapis.com/cos-tools/18867.294.88/lakitu/gpu_driver_versions.textproto) |

### Security

Applied urllib3 patch for CVE-2024-37891.

### Security

Fixed CVE-2025-61729 in dev-lang/go.

### Change

Updated dev-libs/openssl to v3.0.18.

### Security

Fixed CVE-2025-12084 in dev-lang/python.

### Security

Fixed CVE-2025-61727 in dev-lang/go.

---
## 2026-01-14

### Change



### cos-125-19216-104-95

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.55](https://cos.googlesource.com/third_party/kernel/+/740cba961383c7ac618ea6c083b09027ec1c786b ) | v27.5.1 | v2.1.5 | [See List](https://storage.googleapis.com/cos-tools/19216.104.95/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-40350 in the Linux kernel.

### Security

Fixed CVE-2025-68764 in the Linux kernel.

### Security

Fixed CVE-2025-68758 in the Linux kernel.

### Security

Fixed CVE-2025-68766 in the Linux kernel.

### Security

Fixed CVE-2025-68763 in the Linux kernel.

### Security

Fixed CVE-2025-40350 in the Linux kernel.

### Security

Fixed CVE-2025-68756 in the Linux kernel.

### Security

Fixed CVE-2025-40350 in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250714 376068 -> 188034 250715 376068

### Security

Fixed CVE-2025-68329 in the Linux kernel.

### Change



### cos-121-18867-294-78

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.113](https://cos.googlesource.com/third_party/kernel/+/97e2b5284efaa0c1d58fe37dd438d4f1e64a835f ) | v27.5.1 | v2.0.7 | [See List](https://storage.googleapis.com/cos-tools/18867.294.78/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-40350 in the Linux kernel.

### Security

Fixed CVE-2025-40350 in the Linux kernel.

### Security

Fixed CVE-2025-40350 in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: net.ipv4.tcp\_mem: 94044 125392 188088 -> 94041 125391 188082
* Changed: net.ipv4.udp\_mem: 188088 250784 376176 -> 188085 250783 376170

### Change



### cos-117-18613-439-82

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.111](https://cos.googlesource.com/third_party/kernel/+/c1c785eede9ce8b473ad459859f5054d6e66af95 ) | v24.0.9 | v1.7.29 | [See List](https://storage.googleapis.com/cos-tools/18613.439.82/lakitu/gpu_driver_versions.textproto) |

### Fixed

Added bcache clock cache replacement policy.

---
## 2026-01-05

### Change



### cos-125-19216-104-89

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.55](https://cos.googlesource.com/third_party/kernel/+/d3f94ae8cf5edcf8f0b51e6d49a1715adc182c06 ) | v27.5.1 | v2.1.5 | [See List](https://storage.googleapis.com/cos-tools/19216.104.89/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-68208 in the Linux kernel.

### Security

Fixed CVE-2025-68317 in the Linux kernel.

### Security

Fixed CVE-2025-66471 and CVE-2025-66418 in dev-python/urllib3.

### Security

Fixed CVE-2025-68173 in the Linux kernel.

### Change

Updated app-admin/sosreport to v4.10.1. Enabled containerd stack dump by default.

### Security

Fixed CVE-2025-68292 in the Linux kernel.

### Security

Fixed CVE-2025-68183 in the Linux kernel.

### Security

Fixed CVE-2025-40360 in the Linux kernel.

### Security

Fixed CVE-2025-40348 in the Linux kernel.

### Security

Fixed CVE-2025-40361 in the Linux kernel.

### Security

Fixed CVE-2025-68200 in the Linux kernel.

### Security

Fixed CVE-2025-68219 in the Linux kernel.

### Security

Fixed CVE-2025-68324 in the Linux kernel.

### Security

Fixed CVE-2025-68188 in the Linux kernel.

### Security

Fixed CVE-2025-68185 in the Linux kernel.

### Security

Fixed CVE-2025-68213 in the Linux kernel.

### Security

Fixed CVE-2025-68295 in the Linux kernel.

### Fixed

Upgraded sys-apps/dmidecode to v3.7.

### Security

Fixed CVE-2025-68171 in the Linux kernel.

### Security

Fixed CVE-2025-68191 in the Linux kernel.

### Security

Fixed CVE-2025-68178 in the Linux kernel.

### Security

Fixed CVE-2025-68214 in the Linux kernel.

### Security

Fixed CVE-2025-68293 in the Linux kernel.

### Security

Fixed CVE-2025-68242 in the Linux kernel.

### Security

Fixed CVE-2025-68199 in the Linux kernel.

### Security

Fixed CVE-2025-68325 in the Linux kernel.

### Security

Fixed CVE-2025-68231 in the Linux kernel.

### Security

Fixed CVE-2025-68186 in the Linux kernel.

### Security

Fixed CVE-2025-68241 in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: fs.file-max: 811475 -> 811504
* Changed: net.ipv4.udp\_mem: 188034 250715 376068 -> 188034 250714 376068

### Security

Fixed CVE-2025-68229 in the Linux kernel.

### Security

Fixed CVE-2025-40359 in the Linux kernel.

### Fixed

Upgraded net-misc/socat to v1.8.1.0.

### Security

Fixed CVE-2025-40346 in the Linux kernel.

### Security

Fixed CVE-2025-68224 in the Linux kernel.

### Security

Fixed CVE-2025-68321 in the Linux kernel.

### Security

Fixed CVE-2025-40353 in the Linux kernel.

### Security

Fixed CVE-2025-68198 in the Linux kernel.

### Security

Fixed CVE-2025-68313 in the Linux kernel.

### Change



### cos-117-18613-439-81

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.111](https://cos.googlesource.com/third_party/kernel/+/c3c868d27f79927ba002a59d72ec102f9cfff5e9 ) | v24.0.9 | v1.7.29 | [See List](https://storage.googleapis.com/cos-tools/18613.439.81/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-68178 in the Linux kernel.

### Security

Fixed CVE-2025-68191 in the Linux kernel.

### Security

Fixed CVE-2025-68219 in the Linux kernel.

### Change

Updated app-admin/sosreport to v4.10.1. Enabled containerd stack dump by default.

### Security

Fixed CVE-2025-68171 in the Linux kernel.

### Security

Fixed CVE-2025-68224 in the Linux kernel.

### Security

Fixed CVE-2025-68200 in the Linux kernel.

### Security

Fixed CVE-2025-68241 in the Linux kernel.

### Security

Fixed CVE-2025-68229 in the Linux kernel.

### Security

Fixed CVE-2025-68198 in the Linux kernel.

### Security

Fixed CVE-2025-68295 in the Linux kernel.

### Security

Fixed CVE-2025-68183 in the Linux kernel.

### Fixed

Upgraded sys-apps/dmidecode to v3.7.

### Security

Fixed CVE-2025-66471 and CVE-2025-66418 in dev-python/urllib3.

### Security

Fixed CVE-2025-68321 in the Linux kernel.

### Security

Fixed CVE-2025-68231 in the Linux kernel.

### Security

Fixed CVE-2025-68185 in the Linux kernel.

### Security

Fixed CVE-2025-40361 in the Linux kernel.

### Security

Fixed CVE-2025-68214 in the Linux kernel.

### Security

Fixed CVE-2025-68208 in the Linux kernel.

### Fixed

Upgraded net-misc/socat to v1.8.1.0.

### Security

Fixed CVE-2025-40346 in the Linux kernel.

### Security

Fixed CVE-2025-40360 in the Linux kernel.

### Security

Fixed CVE-2025-68173 in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: fs.file-max: 811737 -> 811699

### Change



### cos-121-18867-294-76

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.113](https://cos.googlesource.com/third_party/kernel/+/681ebb10b5bb34ddcbfed4624beeca6417afe4b8 ) | v27.5.1 | v2.0.7 | [See List](https://storage.googleapis.com/cos-tools/18867.294.76/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-68178 in the Linux kernel.

### Security

Fixed CVE-2025-68191 in the Linux kernel.

### Security

Fixed CVE-2025-68219 in the Linux kernel.

### Change

Updated app-admin/sosreport to v4.10.1. Enabled containerd stack dump by default.

### Security

Fixed CVE-2025-68171 in the Linux kernel.

### Security

Fixed CVE-2025-68224 in the Linux kernel.

### Security

Fixed CVE-2025-68200 in the Linux kernel.

### Security

Fixed CVE-2025-68241 in the Linux kernel.

### Security

Fixed CVE-2025-68229 in the Linux kernel.

### Security

Fixed CVE-2025-68198 in the Linux kernel.

### Security

Fixed CVE-2025-68295 in the Linux kernel.

### Security

Fixed CVE-2025-68183 in the Linux kernel.

### Fixed

Upgraded sys-apps/dmidecode to v3.7.

### Security

Fixed CVE-2025-66471 and CVE-2025-66418 in dev-python/urllib3.

### Security

Fixed CVE-2025-68321 in the Linux kernel.

### Security

Fixed CVE-2025-68231 in the Linux kernel.

### Security

Fixed CVE-2025-68185 in the Linux kernel.

### Security

Fixed CVE-2025-40361 in the Linux kernel.

### Security

Fixed CVE-2025-68214 in the Linux kernel.

### Security

Fixed CVE-2025-68208 in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: fs.file-max: 811762 -> 811813
* Changed: net.ipv4.tcp\_mem: 94041 125391 188082 -> 94044 125392 188088
* Changed: net.ipv4.udp\_mem: 188085 250783 376170 -> 188088 250784 376176

### Fixed

Upgraded net-misc/socat to v1.8.1.0.

### Security

Fixed CVE-2025-40346 in the Linux kernel.

### Security

Fixed CVE-2025-40360 in the Linux kernel.

### Security

Fixed CVE-2025-68173 in the Linux kernel.

### Change



### cos-113-18244-521-65

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.155](https://cos.googlesource.com/third_party/kernel/+/4355a68c462538a57389ff1190ca36705c68afa3 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.521.65/lakitu/gpu_driver_versions.textproto) |

### Change

Runtime sysctl changes:

* Changed: fs.file-max: 812054 -> 812031

### Security

Fixed CVE-2025-68321 in the Linux kernel.

### Security

Fixed CVE-2025-68229 in the Linux kernel.

### Security

Fixed CVE-2025-68241 in the Linux kernel.

### Security

Fixed CVE-2025-68295 in the Linux kernel.

### Change

Updated app-admin/sosreport to v4.10.1. Enabled containerd stack dump by default.

### Security

Fixed CVE-2025-68191 in the Linux kernel.

### Security

Fixed CVE-2025-68224 in the Linux kernel.

### Security

Fixed CVE-2025-66471 and CVE-2025-66418 in dev-python/urllib3.

### Security

Fixed CVE-2025-68173 in the Linux kernel.

### Security

Fixed CVE-2025-68171 in the Linux kernel.

### Security

Fixed CVE-2025-40361 in the Linux kernel.

### Security

Fixed CVE-2025-68200 in the Linux kernel.

### Security

Fixed CVE-2025-68185 in the Linux kernel.

### Fixed

Upgraded sys-apps/dmidecode to v3.7.

### Security

Fixed CVE-2025-68231 in the Linux kernel.

### Fixed

Upgraded net-misc/socat to v1.8.1.0.

### Security

Fixed CVE-2025-40346 in the Linux kernel.

---
## 2025-12-16

### Change



### cos-dev-129-19437-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.61](https://cos.googlesource.com/third_party/kernel/+/840c821062a0030fc3846421ce7ad559f87a9e13 ) | v27.5.1 | v2.1.5 | [See List](https://storage.googleapis.com/cos-tools/19437.0.0/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-40256 in the Linux kernel.

### Fixed

Upgraded net-misc/curl from 8.12.1 to 8.17.0.

### Change

Runtime sysctl changes:

* Changed: fs.file-max: 811412 -> 811430

### Security

Fixed CVE-2025-47914 and CVE-2025-58181 in dev-go/crypto.

### Change

Applied ethtool ring length changes to a4x's first Diorite interface.

### Security

Updated containerd and containerd-test to v2.1.5. This
resolves CVE-2024-25621 and CVE-2025-64329.

### Feature

Added guest support for paravirtualization of cpuids on ARM machines.

### Change



### cos-117-18613-439-72

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.111](https://cos.googlesource.com/third_party/kernel/+/b331fe7b7073b7dbfc8e7b02ea9b60bdb30e0e94 ) | v24.0.9 | v1.7.29 | [See List](https://storage.googleapis.com/cos-tools/18613.439.72/lakitu/gpu_driver_versions.textproto) |

### Change

Runtime sysctl changes:

* Changed: fs.file-max: 811769 -> 811737

### Fixed

Backported upstream commit to reduce bcache gc latency.

### Security

Fixed KCTF-f05a4f9 in the Linux kernel.

### Change



### cos-121-18867-294-68

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.113](https://cos.googlesource.com/third_party/kernel/+/45b4334f3d9631c8409c84a9ba19b6ce5f27ccf8 ) | v27.5.1 | v2.0.7 | [See List](https://storage.googleapis.com/cos-tools/18867.294.68/lakitu/gpu_driver_versions.textproto) |

### Change

Runtime sysctl changes:

* Changed: fs.file-max: 811817 -> 811762

### Fixed

Backported upstream commit to reduce bcache gc latency.

### Security

Fixed KCTF-f05a4f9 in the Linux kernel.

### Change



### cos-125-19216-104-74

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.55](https://cos.googlesource.com/third_party/kernel/+/49d1312ab9c199f2057b78dfaca25ece0281535d ) | v27.5.1 | v2.1.5 | [See List](https://storage.googleapis.com/cos-tools/19216.104.74/lakitu/gpu_driver_versions.textproto) |

### Fixed

Backported upstream commit to reduce bcache gc latency.

### Security

Fixed KCTF-f05a4f9 in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: fs.file-max: 811448 -> 811475

### Change



### cos-113-18244-521-56

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.155](https://cos.googlesource.com/third_party/kernel/+/7d3601d80b2a8874f08ecf3f1cbf8404ec1bf82e ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.521.56/lakitu/gpu_driver_versions.textproto) |

### Change

Runtime sysctl changes:

* Changed: fs.file-max: 812044 -> 812054

### Security

Fixed KCTF-f05a4f9 in the Linux kernel.

---
## 2025-12-15

### Change



### cos-113-18244-521-55

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.155](https://cos.googlesource.com/third_party/kernel/+/ba73fa7fea97f67245b4aea7bfb5328dff53f188 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.521.55/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-47914 and CVE-2025-58181 in dev-go/crypto.

### Change

Runtime sysctl changes:

* Changed: fs.file-max: 812052 -> 812044

### Security

Fixed CVE-2025-40324 in the Linux kernel.

### Security

Fixed CVE-2025-40220 in the Linux kernel.

### Security

Fixed CVE-2024-25621 and CVE-2025-64329 in app-containers/containerd.

### Feature

Added support for NVIDIA drivers v580.95.05 and v580.105.08.

### Security

Fixed CVE-2025-38678 in the Linux kernel.

### Security

Fixed CVE-2025-40292 in the Linux kernel.

### Security

Fixed CVE-2025-38057 in the Linux kernel.

### Fixed

Fixed CVE-2025-40271 in the Linux kernel.

### Security

Fixed CVE-2025-40248 in the Linux kernel.

### Security

Fixed CVE-2025-40341 in the Linux kernel.

### Fixed

Fixed CVE-2025-40273 in the Linux kernel.

### Security

Fixed CVE-2025-40256 in the Linux kernel.

### Security

Fixed CVE-2025-40297 in the Linux kernel.

### Security

Fixed CVE-2025-40293 in the Linux kernel.

### Security

Fixed CVE-2025-40083 in the Linux kernel.

### Security

Fixed CVE-2025-40319 in the Linux kernel.

### Change



### cos-125-19216-104-72

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.55](https://cos.googlesource.com/third_party/kernel/+/e2523dd07b96cc75b0940a20895e40e1211f3d29 ) | v27.5.1 | v2.1.5 | [See List](https://storage.googleapis.com/cos-tools/19216.104.72/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-40297 in the Linux kernel.

### Security

Fixed CVE-2025-40320 in the Linux kernel.

### Security

Fixed CVE-2025-40292 in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: fs.file-max: 811449 -> 811448

### Security

Fixed CVE-2025-40238 in the Linux kernel.

### Security

Updated app-containers/containerd and app-containers/containerd-test to v2.1.5. This resolves CVE-2024-25621 and CVE-2025-64329.

### Security

Fixed CVE-2025-40328 in the Linux kernel.

### Security

Fixed CVE-2025-40231 in the Linux kernel.

### Security

Fixed CVE-2025-40303 in the Linux kernel.

### Security

Fixed CVE-2025-40319 in the Linux kernel.

### Security

Fixed CVE-2025-40341 in the Linux kernel.

### Security

Fixed CVE-2025-40256 in the Linux kernel.

### Security

Fixed CVE-2025-40324 in the Linux kernel.

### Security

Fixed CVE-2025-40313 in the Linux kernel.

### Security

Fixed CVE-2025-40305 in the Linux kernel.

### Security

Fixed CVE-2025-47914 and CVE-2025-58181 in dev-go/crypto.

### Security

Fixed CVE-2025-40248 in the Linux kernel.

### Change



### cos-121-18867-294-66

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.113](https://cos.googlesource.com/third_party/kernel/+/36348945ac1412fc8068ef396a5ad8693deda345 ) | v27.5.1 | v2.0.7 | [See List](https://storage.googleapis.com/cos-tools/18867.294.66/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-40220 in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: fs.file-max: 811799 -> 811817

### Security

Fixed CVE-2025-40231 in the Linux kernel.

### Security

Fixed CVE-2025-40319 in the Linux kernel.

### Security

Fixed CVE-2025-40292 in the Linux kernel.

### Security

Fixed CVE-2025-40324 in the Linux kernel.

### Security

Fixed CVE-2025-40293 in the Linux kernel.

### Security

Fixed CVE-2025-40328 in the Linux kernel.

### Security

Fixed CVE-2025-40341 in the Linux kernel.

### Security

Updated app-containers/containerd and app-containers/containerd-test to v2.0.7. This resolves CVE-2024-25621 and CVE-2025-64329.

### Security

Fixed CVE-2025-40297 in the Linux kernel.

### Change



### cos-117-18613-439-70

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.111](https://cos.googlesource.com/third_party/kernel/+/bf7aa68afdde1db3e28dd40212b7b39d3760a713 ) | v24.0.9 | v1.7.29 | [See List](https://storage.googleapis.com/cos-tools/18613.439.70/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-40341 in the Linux kernel.

### Security

Updated app-containers/containerd and app-containers/containerd-test to v1.7.29. This resolves CVE-2024-25621 and CVE-2025-64329.

### Change

Runtime sysctl changes:

* Changed: fs.file-max: 811701 -> 811769

### Security

Fixed CVE-2025-40328 in the Linux kernel.

---
## 2025-12-11

### Change



### cos-117-18613-439-65

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.111](https://cos.googlesource.com/third_party/kernel/+/4f012683a5c630e1785a292264ad2ee1d6133315 ) | v24.0.9 | v1.7.28 | [See List](https://storage.googleapis.com/cos-tools/18613.439.65/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-38678 in the Linux kernel.

### Security

Fixed CVE-2025-40272 in the Linux kernel.

### Security

Fixed CVE-2025-40104 in the Linux kernel.

### Security

Fixed CVE-2025-47914 and CVE-2025-58181 in dev-go/crypto.

### Feature

Added patches to handle IDPF tx timeouts.

### Security

Fixed CVE-2025-40248 in the Linux kernel.

### Security

Fixed CVE-2025-40320 in the Linux kernel.

### Fixed

Upgraded app-admin/google-guest-configs to v20251014.00.

### Security

Fixed CVE-2025-40273 in the Linux kernel.

### Security

Fixed CVE-2025-40271 in the Linux kernel.

### Security

Fixed CVE-2025-40319 in the Linux kernel.

### Security

Fixed CVE-2025-40251 in the Linux kernel.

### Security

Fixed CVE-2025-40231 in the Linux kernel.

### Security

Fixed CVE-2025-21868 in the Linux kernel.

### Security

Fixed CVE-2025-40250 in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: fs.file-max: 811788 -> 811701

### Security

Fixed CVE-2025-40220 in the Linux kernel.

### Security

Fixed CVE-2025-22103 in the Linux kernel.

### Security

Fixed CVE-2025-40324 in the Linux kernel.

### Security

Fixed CVE-2025-40293 in the Linux kernel.

### Security

Fixed CVE-2025-40297 in the Linux kernel.

### Security

Fixed CVE-2025-40292 in the Linux kernel.

### Security

Fixed CVE-2025-40268 in the Linux kernel.

### Security

Fixed CVE-2025-40256 in the Linux kernel.

### Security

Fixed CVE-2025-38057 in the Linux kernel.

---
## 2025-12-10

### Change



### cos-121-18867-294-60

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.113](https://cos.googlesource.com/third_party/kernel/+/74621904885c99caf3a3c486ca6e03c68c9044a8 ) | v27.5.1 | v2.0.6 | [See List](https://storage.googleapis.com/cos-tools/18867.294.60/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-21868 in the Linux kernel.

### Security

Fixed CVE-2025-40248 in the Linux kernel.

### Security

Fixed CVE-2025-40271 in the Linux kernel.

### Security

Fixed CVE-2025-40273 in the Linux kernel.

### Security

Fixed CVE-2025-38057 in the Linux kernel.

### Security

Fixed CVE-2025-40266 in the Linux kernel.

### Feature

Applied critical tx timeout patch series to fix idpf bug.

### Security

Fixed CVE-2025-22103 in the Linux kernel.

### Security

Fixed CVE-2025-40251 in the Linux kernel.

### Security

Fixed CVE-2025-40268 in the Linux kernel.

### Security

Fixed CVE-2025-40256 in the Linux kernel.

### Security

Fixed CVE-2025-40320 in the Linux kernel.

### Security

Fixed CVE-2025-47914 and CVE-2025-58181 in dev-go/crypto.

### Security

Fixed CVE-2025-38678 in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: fs.file-max: 811755 -> 811799

### Fixed

Upgraded app-admin/google-guest-configs to v20251014.00.

### Security

Fixed CVE-2025-40250 in the Linux kernel.

### Security

Fixed CVE-2025-40272 in the Linux kernel.

### Change



### cos-125-19216-104-61

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.55](https://cos.googlesource.com/third_party/kernel/+/e90029a23eafe4fcb53799d708139b1a8c5e8151 ) | v27.5.1 | v2.1.4 | [See List](https://storage.googleapis.com/cos-tools/19216.104.61/lakitu/gpu_driver_versions.textproto) |

### Change

Runtime sysctl changes:

* Changed: fs.file-max: 811530 -> 811449

### Security

Fixed CVE-2025-40268 in the Linux kernel.

### Security

Fixed CVE-2025-40271 in the Linux kernel.

### Feature

Added patches to handle IDPF tx timeouts.

### Security

Fixed CVE-2025-40251 in the Linux kernel.

### Fixed

Upgraded app-admin/google-guest-configs to v20251014.00.

### Security

Fixed CVE-2025-40209 in the Linux kernel.

### Security

Fixed CVE-2025-40272 in the Linux kernel.

### Security

Fixed CVE-2025-40266 in the Linux kernel.

### Feature

Enabled automatic loading of RDMA kernel modules when CX-8 devices are detected.

### Security

Fixed CVE-2025-40230 in the Linux kernel.

### Security

Fixed CVE-2025-40235 in the Linux kernel.

### Security

Fixed CVE-2025-38678 in the Linux kernel.

### Security

Fixed CVE-2025-40273 in the Linux kernel.

### Security

Fixed CVE-2025-40250 in the Linux kernel.

### Change



### cos-dev-129-19424-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.61](https://cos.googlesource.com/third_party/kernel/+/0103e6b2132977fa0ecab1c6dee86bf2ca4c3346 ) | v27.5.1 | v2.1.4 | [See List](https://storage.googleapis.com/cos-tools/19424.0.0/lakitu/gpu_driver_versions.textproto) |

### Feature

Added support for NVIDIA driver v580.105.08 and set it as the default version for all GPU types.

### Feature

Enabled automatic loading of RDMA kernel modules when CX-8 devices are detected.

### Fixed

upgraded net-fs/cifs-utils to v7.4.

### Change

Updated the Linux kernel to v6.12.61.

### Feature

Added patches to handle IDPF tx timeouts.

### Change

Runtime sysctl changes:

* Changed: fs.file-max: 811490 -> 811412

### Fixed

Upgraded app-admin/fluent-bit to v4.2.0.

### Change



### cos-113-18244-521-45

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.155](https://cos.googlesource.com/third_party/kernel/+/5b125bb5aacd10f8f7f133b6db42cb22237d4cdf ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.521.45/lakitu/gpu_driver_versions.textproto) |

### Change

Runtime sysctl changes:

* Changed: fs.file-max: 811999 -> 812052

### Security

Fixed CVE-2025-40231 in the Linux kernel.

### Fixed

Upgraded app-admin/google-guest-configs to v20251014.00.

---
## 2025-12-04

### Change



### cos-113-18244-521-41

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.155](https://cos.googlesource.com/third_party/kernel/+/2fccd796b687dd10fc40c794fafefdcc3af48570 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.521.41/lakitu/gpu_driver_versions.textproto) |

### Change

Runtime sysctl changes:

* Changed: fs.file-max: 812031 -> 811999

### Fixed

Made the google-guest-agent more resilient to network link
flakes.

### Security

Updated vim & vim-core to version 9.1.1652. This fixes
CVE-2025-53905, CVE-2025-53906, CVE-2025-9390.

---
## 2025-12-03

### Change



### cos-dev-129-19407-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.57](https://cos.googlesource.com/third_party/kernel/+/7822213a1b8dcb569af2c00a17864a88564f013c ) | v27.5.1 | v2.1.4 | [See List](https://storage.googleapis.com/cos-tools/19407.0.0/lakitu/gpu_driver_versions.textproto) |

### Security

Upgraded vim & vim-core to version 9.1.1652. This fixes
CVE-2025-53905, CVE-2025-53906, CVE-2025-9390.

### Security

Fixed CVE-2025-40212 in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: fs.file-max: 811538 -> 811490

### Fixed

Made the google-guest-agent more resilient to network link
flakes.

### Change



### cos-117-18613-439-49

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.111](https://cos.googlesource.com/third_party/kernel/+/9cc4ef0859f651ce461abf496563c71dd8ef2180 ) | v24.0.9 | v1.7.28 | [See List](https://storage.googleapis.com/cos-tools/18613.439.49/lakitu/gpu_driver_versions.textproto) |

### Security

Upgraded vim & vim-core to version 9.1.1652. This fixes
CVE-2025-53905, CVE-2025-53906, CVE-2025-9390.

### Feature

Added support for NVIDIA driver v580.105.08 and set it as the default version for NVIDIA\_RTX\_PRO\_6000, NVIDIA\_GB200, NVIDIA\_B200, and NVIDIA\_H200 GPU types.

### Fixed

Made the google-guest-agent more resilient to network link
flakes.

### Change

Runtime sysctl changes:

* Changed: fs.file-max: 811751 -> 811788

### Change



### cos-121-18867-294-42

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.113](https://cos.googlesource.com/third_party/kernel/+/461127aa41e30d4006acf6ce6888982d7a641182 ) | v27.5.1 | v2.0.6 | [See List](https://storage.googleapis.com/cos-tools/18867.294.42/lakitu/gpu_driver_versions.textproto) |

### Security

Upgraded vim & vim-core to version 9.1.1652. This fixes
CVE-2025-53905, CVE-2025-53906, CVE-2025-9390.

### Feature

Added support for NVIDIA driver v580.105.08 and set it as the default version for NVIDIA\_RTX\_PRO\_6000, NVIDIA\_GB200, NVIDIA\_B200, and NVIDIA\_H200 GPU types.

### Fixed

Made the google-guest-agent more resilient to network link
flakes.

### Change

Runtime sysctl changes:

* Changed: fs.file-max: 811812 -> 811755

### Change



### cos-125-19216-104-45

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.55](https://cos.googlesource.com/third_party/kernel/+/907f3d47b4cd729b87de8f40712f7f4d92c1e0ae ) | v27.5.1 | v2.1.4 | [See List](https://storage.googleapis.com/cos-tools/19216.104.45/lakitu/gpu_driver_versions.textproto) |

### Security

Upgraded vim & vim-core to version 9.1.1652. This fixes
CVE-2025-53905, CVE-2025-53906, CVE-2025-9390.

### Fixed

Made the google-guest-agent more resilient to network link
flakes.

### Change

Runtime sysctl changes:

* Changed: fs.file-max: 811428 -> 811530
* Changed: net.ipv4.udp\_mem: 188034 250714 376068 -> 188034 250715 376068

### Feature

Added support for NVIDIA driver v580.105.08 and set it as the default version for all GPU types.

---
## 2025-12-02

### Change



### cos-117-18613-439-45

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.111](https://cos.googlesource.com/third_party/kernel/+/9cc4ef0859f651ce461abf496563c71dd8ef2180 ) | v24.0.9 | v1.7.28 | [See List](https://storage.googleapis.com/cos-tools/18613.439.45/lakitu/gpu_driver_versions.textproto) |

### Fixed

Fixed an issue in app-containers/runc that caused runc to
use more file descriptors than intended.

### Security

Fixed CVE-2025-40196 in the Linux kernel.

### Security

Fixed CVE-2025-40201 in the Linux kernel.

### Security

Fixed CVE-2025-40160 in the Linux kernel.

### Security

Fixed CVE-2025-40179 in the Linux kernel.

### Security

Fixed CVE-2025-40190 in the Linux kernel.

### Security

Fixed CVE-2025-40194 in the Linux kernel.

### Security

Fixed CVE-2025-40176 in the Linux kernel.

### Fixed

Set the default NVIDIA driver version to v535.274.02 for GPU types which previously had a default major version of 535. This includes NVIDIA\_TESLA\_V100, NVIDIA\_TESLA\_A100, NVIDIA\_A100\_80GB, NVIDIA\_H100\_80GB, NVIDIA\_TESLA\_P100, NVIDIA\_L4, NVIDIA\_TESLA\_P4 and NVIDIA\_TESLA\_T4 GPU types.

### Security

Fixed CVE-2025-40183 in the Linux kernel.

### Security

Fixed CVE-2025-40178 in the Linux kernel.

### Security

Fixed CVE-2025-40200 in the Linux kernel.

### Security

Fixed CVE-2025-40198 in the Linux kernel.

### Fixed

Upgraded sys-apps/makedumpfile to v1.7.8.

### Security

Fixed CVE-2025-40186 in the Linux kernel.

### Security

Fixed CVE-2025-40206 in the Linux kernel.

### Security

Fixed CVE-2025-40129 in the Linux kernel.

### Security

Fixed CVE-2025-40125 in the Linux kernel.

### Security

Fixed CVE-2025-40173 in the Linux kernel.

### Security

Fixed CVE-2025-40169 in the Linux kernel.

### Security

Fixed KCTF-b441cf3 in the Linux kernel.

### Security

Fixed KCTF-60e6489 in the Linux Kernel.

### Security

Fixed CVE-2025-40153 in the Linux kernel.

### Security

Fixed CVE-2025-40167 in the Linux kernel.

### Security

Fixed CVE-2025-40123 in the Linux kernel.

### Change



### cos-113-18244-521-39

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.155](https://cos.googlesource.com/third_party/kernel/+/2fccd796b687dd10fc40c794fafefdcc3af48570 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.521.39/lakitu/gpu_driver_versions.textproto) |

### Fixed

Fixed an issue in app-containers/runc that caused runc to
use more file descriptors than intended.

### Security

Fixed CVE-2025-40179 in the Linux kernel.

### Security

Fixed CVE-2025-40201 in the Linux kernel.

### Security

Fixed CVE-2025-40125 in the Linux kernel.

### Security

Fixed KCTF-60e6489 in the Linux Kernel.

### Security

Fixed CVE-2025-40176 in the Linux kernel.

### Security

Fixed CVE-2025-40186 in the Linux kernel.

### Security

Fixed CVE-2025-40173 in the Linux kernel.

### Security

Fixed CVE-2025-40123 in the Linux kernel.

### Security

Fixed CVE-2025-40200 in the Linux kernel.

### Security

Fixed KCTF-b441cf3 in the Linux kernel.

### Security

Fixed CVE-2025-40183 in the Linux kernel.

### Security

Fixed CVE-2025-40167 in the Linux kernel.

### Security

Fixed CVE-2025-40194 in the Linux kernel.

### Security

Fixed CVE-2025-40178 in the Linux kernel.

### Security

Fixed CVE-2025-40190 in the Linux kernel.

### Security

Fixed CVE-2025-40198 in the Linux kernel.

### Security

Fixed CVE-2025-40153 in the Linux kernel.

### Change



### cos-dev-129-19403-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.57](https://cos.googlesource.com/third_party/kernel/+/eb1853b46753585bf11d1ec589437af7463bf85d ) | v27.5.1 | v2.1.4 | [See List](https://storage.googleapis.com/cos-tools/19403.0.0/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded net-libs/libtirpc to v1.3.7-r2.

### Security

Fixed KCTF-60e6489 in the Linux Kernel.

### Fixed

Upgraded sys-apps/pv to v1.10.2.

### Fixed

Upgraded sys-process/procps to v4.0.5-r3.

### Fixed

Upgraded sys-apps/pv to v1.10.1.

### Feature

Enabled Software Watchdog as a module.

### Security

Fixed KCTF-b441cf3 in the Linux kernel.

### Fixed

Fixed an issue in app-containers/runc that caused runc to
use more file descriptors than intended.

### Feature

Enabled KVM for COS ARM64.

### Fixed

Upgraded net-misc/rsync to v3.4.1-r1.

### Fixed

Upgraded net-misc/wget to v1.25.0-r1.

### Change



### cos-121-18867-294-38

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.113](https://cos.googlesource.com/third_party/kernel/+/461127aa41e30d4006acf6ce6888982d7a641182 ) | v27.5.1 | v2.0.6 | [See List](https://storage.googleapis.com/cos-tools/18867.294.38/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed KCTF-b441cf3 in the Linux kernel.

### Security

Fixed CVE-2025-40176 in the Linux kernel.

### Security

Fixed CVE-2025-40198 in the Linux kernel.

### Security

Fixed CVE-2025-40196 in the Linux kernel.

### Security

Fixed KCTF-60e6489 in the Linux Kernel.

### Feature

Enabled KVM for COS ARM64.

### Security

Fixed CVE-2025-40173 in the Linux kernel.

### Fixed

Fixed an issue in app-containers/runc that caused runc to
use more file descriptors than intended.

### Fixed

Set the default NVIDIA driver version to v535.274.02 for GPU types which previously had a default major version of 535. This includes NVIDIA\_TESLA\_V100, NVIDIA\_TESLA\_A100, NVIDIA\_A100\_80GB, NVIDIA\_H100\_80GB, NVIDIA\_TESLA\_P100, NVIDIA\_L4, NVIDIA\_TESLA\_P4 and NVIDIA\_TESLA\_T4 GPU types.

### Security

Fixed CVE-2025-40167 in the Linux kernel.

### Change



### cos-125-19216-104-39

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.55](https://cos.googlesource.com/third_party/kernel/+/cb6e9768e9e55a0b6bba71db534b817294b0a3e5 ) | v27.5.1 | v2.1.4 | [See List](https://storage.googleapis.com/cos-tools/19216.104.39/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed KCTF-b441cf3 in the Linux kernel.

### Fixed

Upgraded net-misc/rsync to v3.4.1-r1.

### Security

Fixed CVE-2025-40212 in the Linux kernel.

### Change

Runtime sysctl changes:

* Changed: fs.file-max: 811512 -> 811428
* Changed: net.ipv4.udp\_mem: 188034 250715 376068 -> 188034 250714 376068

### Feature

Enabled Software Watchdog as a module.

### Fixed

Fixed an issue in app-containers/runc that caused runc to
use more file descriptors than intended.

### Feature

Enabled KVM for COS ARM64.

### Security

Fixed CVE-2025-22105 in the Linux kernel.

### Security

Fixed KCTF-60e6489 in the Linux Kernel.

---
## 2025-11-17

### cos-dev-129-19386-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.57](https://cos.googlesource.com/third_party/kernel/+/413862f701596dfab09c84e125397b3b845ce69a ) | v27.5.1 | v2.1.4 | [See List](https://storage.googleapis.com/cos-tools/19386.0.0/lakitu/gpu_driver_versions.textproto) |

### Fixed

Updated the OS Login package to version 20251022.00.

### Feature

Added support for the Lustre 2.14.0\_p224 drivers.

### Fixed

Updated the Google OS Config Agent package to version 20250522.00.

### Changed

Updated app-containers/runc to v1.3.3.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811473 -> 811420

### cos-113-18244-521-23

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.155](https://cos.googlesource.com/third_party/kernel/+/dccb9898113653219d0460cefd449aaddc8bb0b5 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.521.23/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-40109 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812054 -> 812007

### Security

Fixed CVE-2025-40040 in the Linux kernel.

### Changed

Updated app-containers/runc to v1.2.8.

### cos-117-18613-439-28

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.111](https://cos.googlesource.com/third_party/kernel/+/abdaaf3810727d7eca8e16a38c8c07011061c021 ) | v24.0.9 | v1.7.28 | [See List](https://storage.googleapis.com/cos-tools/18613.439.28/lakitu/gpu_driver_versions.textproto) |

### Feature

Added support for the Lustre 2.14.0\_p224 drivers.

### Fixed

Backported an upstream commit to fix high CPU usage when
trying to find suitable blocks in ext4 fs.

### Changed

Updated app-containers/runc to v1.2.8.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811751 -> 811818

### cos-121-18867-294-25

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.113](https://cos.googlesource.com/third_party/kernel/+/f0525bbb36b011008aab643b94ed1c0a0a074c9a ) | v27.5.1 | v2.0.6 | [See List](https://storage.googleapis.com/cos-tools/18867.294.25/lakitu/gpu_driver_versions.textproto) |

### Feature

Added support for the Lustre 2.14.0\_p224 drivers.

### Fixed

Backported an upstream commit to fix high CPU usage when
trying to find suitable blocks in ext4 fs.

### Changed

Updated app-containers/runc to v1.2.8.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811813 -> 811764

### cos-125-19216-104-25

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.55](https://cos.googlesource.com/third_party/kernel/+/25173adb441e4e80597a30870c7d83ef1aca88e3 ) | v27.5.1 | v2.1.4 | [See List](https://storage.googleapis.com/cos-tools/19216.104.25/lakitu/gpu_driver_versions.textproto) |

### Fixed

Backported various TCPDirect networking fixes.

### Fixed

Backported various TCPDirect networking fixes.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811458 -> 811512

---
## 2025-11-14

### cos-125-19216-104-23

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.55](https://cos.googlesource.com/third_party/kernel/+/cdbc4880641e7defb4cb9dfd3de70b19dc1531b7 ) | v27.5.1 | v2.1.4 | [See List](https://storage.googleapis.com/cos-tools/19216.104.23/lakitu/gpu_driver_versions.textproto) |

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811489 -> 811458

### Changed

Updated app-containers/runc to v1.3.3.

### Fixed

Fixed a bug where setting MTU above 9000 on ARM systems with a 64k page size would cause IDPF networking to fail.

---
## 2025-11-11

### cos-dev-129-19370-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.57](https://cos.googlesource.com/third_party/kernel/+/c3056f1c3c4cadcbfa78777829fd19407ddc9e62 ) | v27.5.1 | v2.1.4 | [See List](https://storage.googleapis.com/cos-tools/19370.0.0/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded dev-python/coverage to v7.10.7.

### Fixed

Updated net-misc/chrony to v4.8.

### Fixed

Upgraded app-emulation/cloud-init to v25.1.4.

### Fixed

Upgraded sys-process/audit to 4.0.2-r1.

### Fixed

Enabled multiport support for CX-8 devices.

### Changed

Updated app-admin/sosreport to v4.10.1. Enabled containerd stack dump by default.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811384 -> 811473

### Fixed

Upgraded sys-apps/makedumpfile to v1.7.8.

### Changed

Updated the Linux kernel to v6.12.57.

### Feature

Enabled HTCP TCP congestion control algorithm as a module.

### Fixed

Upgraded dev-libs/nss to 3.117 and dev-libs/nspr to 4.37.

### Fixed

Fixed bcache latency spikes.

### Changed

Updated app-containers/containerd to v2.1.4.

### Fixed

Upgraded net-libs/gnutls to v3.8.10 and dev-libs/nettle to 3.10.2.

### Fixed

Upgraded sys-auth/pambase to v20251104.

### Fixed

Upgraded chromeos-base/google-breakpad to v2025.10.31.183851-r257.

### Feature

Added support for SCSI logging.

### Fixed

Fixed a bug where setting MTU above 9000 on ARM systems with a 64k page size would cause IDPF networking to fail.

### Fixed

Upgraded sys-libs/libcap to v2.77.

### Security

Fixed CVE-2025-31133, CVE-2025-52565, and CVE-2025-52881 in
app-containers/runc.

### Changed

Updated app-containers/runc to v1.3.2.

### Fixed

Updated app-containers/cri-tools to 1.32.0.

### Fixed

Made CX-8 NIC naming order deterministic.

### cos-125-19216-104-17

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.55](https://cos.googlesource.com/third_party/kernel/+/13ec0b222243e837d814745f08d4dc0a950c2cae ) | v27.5.1 | v2.1.4 | [See List](https://storage.googleapis.com/cos-tools/19216.104.17/lakitu/gpu_driver_versions.textproto) |

### Fixed

Enabled multiport support for CX-8 devices.

### Security

Fixed CVE-2025-40083 in the Linux kernel.

### Feature

Added support for the Lustre 2.14.0\_p224 drivers.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811455 -> 811489
* Changed: net.ipv4.udp\_mem: 188034 250714 376068 -> 188034 250715 376068

### Fixed

Upgraded sys-apps/makedumpfile to v1.7.8.

### Feature

Enabled HTCP TCP congestion control algorithm as a module.

### Fixed

Fixed a race condition where unmounting file systems monitored by inotify or fanotify could result in kernel crash.

### Changed

Updated app-containers/containerd to v2.1.4.

### Security

Fixed CVE-2025-21833 in the Linux kernel.

### Feature

Added support for SCSI logging.

### Fixed

Made CX-8 NIC naming order deterministic.

### cos-113-18244-521-16

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.155](https://cos.googlesource.com/third_party/kernel/+/0117e0608187f5d5d59bf6e2988f85d525f5804c ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.521.16/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-40070 in the Linux kernel.

### Fixed

Upgraded sys-apps/makedumpfile to v1.7.8.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812016 -> 812054

### Security

Fixed CVE-2025-40103 in the Linux kernel.

### Security

Fixed CVE-2025-40105 in the Linux kernel.

### Security

Fixed CVE-2025-40099 in the Linux kernel.

### Security

Fixed CVE-2025-40078 in the Linux kernel.

### cos-121-18867-294-17

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.113](https://cos.googlesource.com/third_party/kernel/+/252528959f435be8e041c5ee345086497e3458fb ) | v27.5.1 | v2.0.6 | [See List](https://storage.googleapis.com/cos-tools/18867.294.17/lakitu/gpu_driver_versions.textproto) |

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811792 -> 811813

### Security

Fixed CVE-2025-40083 in the Linux kernel.

### Fixed

Upgraded sys-apps/makedumpfile to v1.7.8.

### Fixed

Fixed a race condition where unmounting file systems monitored by inotify or fanotify could result in kernel crash.

### Fixed

Upgraded sys-apps/pv to v1.9.44.

### Security

Fixed CVE-2025-40078 in the Linux kernel.

### cos-117-18613-439-22

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.111](https://cos.googlesource.com/third_party/kernel/+/5262602406665b6083011415598c3b19ed26e392 ) | v24.0.9 | v1.7.28 | [See List](https://storage.googleapis.com/cos-tools/18613.439.22/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-40083 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811733 -> 811751

### Fixed

Fixed a race condition where unmounting file systems monitored by inotify or fanotify could result in kernel crash.

### Security

Fixed CVE-2025-40042 in the Linux kernel.

---
## 2025-11-07

### cos-117-18613-439-16

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.111](https://cos.googlesource.com/third_party/kernel/+/0ed8bd0d9c0b687b26f66a72743fa7f3f6f8088c ) | v24.0.9 | v1.7.28 | [See List](https://storage.googleapis.com/cos-tools/18613.439.16/lakitu/gpu_driver_versions.textproto) |

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811728 -> 811733

### Security

Fixed CVE-2025-40105 in the Linux kernel.

### Security

Fixed CVE-2025-40052 in the Linux kernel.

### Security

Fixed CVE-2025-40049 in the Linux kernel.

### Security

Fixed CVE-2025-40099 in the Linux kernel.

### Security

Fixed CVE-2025-40103 in the Linux kernel.

### Fixed

Fixed bcache latency spikes.

### Security

Fixed CVE-2025-40035 in the Linux kernel.

### Security

Fixed CVE-2025-31133, CVE-2025-52565, and CVE-2025-52881 in
app-containers/runc.

### Security

Fixed CVE-2025-40040 in the Linux kernel.

### Security

Fixed CVE-2025-40044 in the Linux kernel.

### cos-113-18244-521-11

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.155](https://cos.googlesource.com/third_party/kernel/+/75b1ce1ac39b0f103f0777f2199218595c927472 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.521.11/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-40049 in the Linux kernel.

### Security

Fixed CVE-2025-40027 in the Linux kernel.

### Security

Fixed CVE-2025-40026 in the Linux kernel.

### Security

Fixed CVE-2025-40035 in the Linux kernel.

### Security

Fixed CVE-2025-31133, CVE-2025-52565, and CVE-2025-52881 in
app-containers/runc.

### Security

Fixed CVE-2025-40042 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812007 -> 812016

### Security

Fixed CVE-2025-40044 in the Linux kernel.

### cos-121-18867-294-12

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.113](https://cos.googlesource.com/third_party/kernel/+/10660c0131fbccaab609fca4aad9a134ebe20adc ) | v27.5.1 | v2.0.6 | [See List](https://storage.googleapis.com/cos-tools/18867.294.12/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-40105 in the Linux kernel.

### Security

Fixed CVE-2025-40099 in the Linux kernel.

### Security

Fixed CVE-2025-40103 in the Linux kernel.

### Fixed

Fixed bcache latency spikes.

### Security

Fixed CVE-2025-31133, CVE-2025-52565, and CVE-2025-52881 in
app-containers/runc.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811785 -> 811792

### Security

Fixed CVE-2025-40040 in the Linux kernel.

### cos-125-19216-104-5

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.55](https://cos.googlesource.com/third_party/kernel/+/a87c94f53218718f1811c39c2e1a802d36f5e634 ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19216.104.5/lakitu/gpu_driver_versions.textproto) |

### Fixed

Fixed bcache latency spikes.

### Security

Fixed CVE-2025-31133, CVE-2025-52565, and CVE-2025-52881 in
app-containers/runc.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811499 -> 811455

---
## 2025-11-05

### cos-117-18613-439-16

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.111](https://cos.googlesource.com/third_party/kernel/+/0ed8bd0d9c0b687b26f66a72743fa7f3f6f8088c ) | v24.0.9 | v1.7.28 | [See List](https://storage.googleapis.com/cos-tools/18613.439.16/lakitu/gpu_driver_versions.textproto) |

### Fixed

Fixed bcache latency spikes.

### Security

Fixed CVE-2025-31133, CVE-2025-52565, and CVE-2025-52881 in
app-containers/runc. There are known reliability issues in these fixes that will be addressed in subsequent releases.

### Security

Fixed CVE-2025-40103 in the Linux kernel.

### Security

Fixed CVE-2025-40105 in the Linux kernel.

### Security

Fixed CVE-2025-40099 in the Linux kernel.

### Security

Fixed CVE-2025-40052 in the Linux kernel.

### Security

Fixed CVE-2025-40040 in the Linux kernel.

### Security

Fixed CVE-2025-40035 in the Linux kernel.

### Security

Fixed CVE-2025-40044 in the Linux kernel.

### Security

Fixed CVE-2025-40049 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811728 -> 811733

### cos-113-18244-521-11

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.155](https://cos.googlesource.com/third_party/kernel/+/75b1ce1ac39b0f103f0777f2199218595c927472 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.521.11/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-31133, CVE-2025-52565, and CVE-2025-52881 in
app-containers/runc. There are known reliability issues in these fixes that will be addressed in subsequent releases.

### Security

Fixed CVE-2025-40042 in the Linux kernel.

### Security

Fixed CVE-2025-40049 in the Linux kernel.

### Security

Fixed CVE-2025-40044 in the Linux kernel.

### Security

Fixed CVE-2025-40027 in the Linux kernel.

### Security

Fixed CVE-2025-40035 in the Linux kernel.

### Security

Fixed CVE-2025-40026 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812007 -> 812016

### cos-121-18867-294-12

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.113](https://cos.googlesource.com/third_party/kernel/+/10660c0131fbccaab609fca4aad9a134ebe20adc ) | v27.5.1 | v2.0.6 | [See List](https://storage.googleapis.com/cos-tools/18867.294.12/lakitu/gpu_driver_versions.textproto) |

### Fixed

Fixed bcache latency spikes.

### Security

Fixed CVE-2025-31133, CVE-2025-52565, and CVE-2025-52881 in
app-containers/runc. There are known reliability issues in these fixes that will be addressed in subsequent releases.

### Security

Fixed CVE-2025-40103 in the Linux kernel.

### Security

Fixed CVE-2025-40105 in the Linux kernel.

### Security

Fixed CVE-2025-40099 in the Linux kernel.

### Security

Fixed CVE-2025-40040 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811785 -> 811792

### cos-125-19216-104-5

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.55](https://cos.googlesource.com/third_party/kernel/+/a87c94f53218718f1811c39c2e1a802d36f5e634 ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19216.104.5/lakitu/gpu_driver_versions.textproto) |

### Fixed

Fixed bcache latency spikes.

### Security

Fixed CVE-2025-31133, CVE-2025-52565, and CVE-2025-52881 in
app-containers/runc. There are known reliability issues in these fixes that will be addressed in subsequent releases.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811499 -> 811455

---
## 2025-11-03

### cos-125-19216-104-3

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.55](https://cos.googlesource.com/third_party/kernel/+/1abebf8624cc7d4e8a9bb2bccff8f0dc031fd549 ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19216.104.3/lakitu/gpu_driver_versions.textproto) |

### Announcement

This is an LTS refresh release.

### Feature

Fixed a bug in cos-extensions which would cause GB200 and GB300 devices not to be detected in one code path, which would result in Imex channels not being created by default.

### Fixed

Upgraded dev-lang/go to v1.23.12.

### Fixed

Fixed a TCPX bug which would sometimes incorrectly report devices as being missing when route cache entries were missing or invalidated.

### Security

Fixed CVE-2025-40006 in the Linux kernel.

### Security

Fixed CVE-2025-40009 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811500 -> 811499
* Changed: net.ipv4.udp\_mem: 188034 250715 376068 -> 188034 250714 376068

### cos-117-18613-439-12

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.111](https://cos.googlesource.com/third_party/kernel/+/027b2ab39b4dc72a0bdecc401f67fa816446d703 ) | v24.0.9 | v1.7.28 | [See List](https://storage.googleapis.com/cos-tools/18613.439.12/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-40070 in the Linux kernel.

### Security

Fixed CVE-2025-40038 in the Linux kernel.

### Security

Fixed CVE-2025-40078 in the Linux kernel.

### Security

Fixed CVE-2025-38073 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811785 -> 811728

### cos-dev-129-19350-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.55](https://cos.googlesource.com/third_party/kernel/+/38ea339c697dd371bf1ca35bb23ca1bf49b19a82 ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19350.0.0/lakitu/gpu_driver_versions.textproto) |

### Changed

Updated the Linux kernel to v6.12.55.

### Feature

Fixed a bug in cos-extensions which would cause GB200 and GB300 devices not to be detected in one code path, which would result in Imex channels not being created by default.

### Fixed

Fixed a TCPX bug which would sometimes incorrectly report devices as being missing when route cache entries were missing or invalidated.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811495 -> 811384

### cos-121-18867-294-8

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.113](https://cos.googlesource.com/third_party/kernel/+/ff0e042c1b1498588b5d036a61f7d61af2c7bf48 ) | v27.5.1 | v2.0.6 | [See List](https://storage.googleapis.com/cos-tools/18867.294.8/lakitu/gpu_driver_versions.textproto) |

### Fixed

Added support for NVIDIA driver v535.274.02 and v570.195.03.

### Security

Fixed CVE-2025-11413,11414 in binutils-libs.

### Security

Fixed CVE-2025-38073 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811835 -> 811785

### cos-113-18244-521-8

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.155](https://cos.googlesource.com/third_party/kernel/+/f6bca56e79efabbe59c0c87c7f5bffc7c98a8358 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.521.8/lakitu/gpu_driver_versions.textproto) |

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812040 -> 812007

---
## 2025-10-27

### cos-121-18867-294-2

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.113](https://cos.googlesource.com/third_party/kernel/+/51d5c624a0a37c8501fb3a2ed66f0a2dee6ac48a ) | v27.5.1 | v2.0.6 | [See List](https://storage.googleapis.com/cos-tools/18867.294.2/lakitu/gpu_driver_versions.textproto) |

### Announcement

This is an [LTS Refresh release](https://cloud.google.com/container-optimized-os/docs/concepts/versioning#lts_refresh_releases).

### Changed

Updated app-containers/runc to v1.2.7.

### Fixed

Reduced gcr\_wait\_online retry gap.

### Fixed

Upgraded sys-auth/pambase to v20250906.

### Fixed

Upgraded app-admin/google-guest-configs to v20250805.00.

### Fixed

Upgraded dev-lang/go to v1.23.12.

### Fixed

Upgraded sys-apps/hwdata to v0.400.

### Fixed

Upgraded sys-apps/pv to v1.9.42.

### Fixed

Upgraded sys-apps/less to v685.

### Fixed

Upgraded dev-libs/expat to v2.7.3.

### Fixed

Upgraded app-admin/sudo to v1.9.17\_p2.

### Fixed

Upgraded dev-db/sqlite to v3.50.3.

### Security

Fixed CVE-2025-11494 in binutils-libs.

### Security

Fixed CVE-2025-11495 in binutils-libs.

### Security

Fixed CVE-2025-11412 in binutils-libs.

### cos-113-18244-521-7

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.155](https://cos.googlesource.com/third_party/kernel/+/f6bca56e79efabbe59c0c87c7f5bffc7c98a8358 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.521.7/lakitu/gpu_driver_versions.textproto) |

### Announcement

This is an [LTS Refresh release](https://cloud.google.com/container-optimized-os/docs/concepts/versioning#lts_refresh_releases).

### Changed

Updated app-containers/runc to v1.2.7.

### Fixed

Added support for NVIDIA driver v535.274.02 and v570.195.03. Updated default driver version to v535.274.02 for devices using 535 as the default driver. Updated the default driver version to v570.195.03 for NVIDIA\_H200.

### Fixed

Upgraded app-admin/google-guest-configs to v20250805.00.

### Fixed

Upgraded net-nds/rpcbind to v1.2.8.

### Fixed

Upgraded sys-apps/less to v685.

### Fixed

Upgraded sys-apps/hwdata to v0.400.

### Fixed

Upgraded dev-db/sqlite to v3.50.3.

### Fixed

Upgraded app-admin/sudo to v1.9.17\_p2.

### Security

Fixed CVE-2025-11413 and CVE-2025-11414 in binutils-libs.

### Security

Fixed CVE-2025-11494 in binutils-libs.

### Security

Fixed CVE-2025-11495 in binutils-libs.

### Security

Fixed CVE-2025-11412 in binutils-libs.

### Security

Fixed CVE-2025-39998 in the Linux kernel.

### Security

Fixed CVE-2025-39996 in the Linux kernel.

### cos-dev-129-19340-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.54](https://cos.googlesource.com/third_party/kernel/+/cfe88d85f71d7502f55ff3e7ceebcb6c65f8b5bb ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19340.0.0/lakitu/gpu_driver_versions.textproto) |

### Changed

Updated cos-gpu-installer to v2.5.9. This adds support for installing drivers for GB 300 devices.

### Changed

Updated the Linux kernel to v6.12.54.

### Feature

Added GB300 support to cos-extensions.

### Fixed

Added support for NVIDIA driver v535.274.02 and v570.195.03.

### Fixed

Upgraded chromeos-base/google-breakpad to v2025.10.16.221019-r255.

### Fixed

Upgraded sys-apps/less to v685.

### Fixed

Upgraded sys-apps/pv to v1.9.44.

### Security

Fixed CVE-2025-11413 and CVE-2025-11414 in binutils-libs.

### cos-117-18613-439-9

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.111](https://cos.googlesource.com/third_party/kernel/+/4c5be9a246727bd6ede85b46b5df0625cb5ee48e ) | v24.0.9 | v1.7.28 | [See List](https://storage.googleapis.com/cos-tools/18613.439.9/lakitu/gpu_driver_versions.textproto) |

### Changed

Updated app-containers/runc to v1.2.7.

### Fixed

Added support for NVIDIA driver v535.274.02 and v570.195.03.

### Fixed

Upgraded sys-apps/hwdata to v0.400.

### Fixed

Upgraded sys-apps/less to v685.

### Security

Fixed CVE-2025-11413 and CVE-2025-11414 in binutils-libs.

### Security

Fixed CVE-2025-11494 in binutils-libs.

### Security

Fixed CVE-2025-11495 in binutils-libs.

### Security

Fixed CVE-2025-11412 in binutils-libs.

### cos-125-19216-0-115

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.46](https://cos.googlesource.com/third_party/kernel/+/6bf8e7e2ed9d2fd0a8381ab1bd6e659b24b01807 ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19216.0.115/lakitu/gpu_driver_versions.textproto) |

### Changed

Updated cos-gpu-installer to v2.5.9. This adds support for installing drivers for GB 300 devices.

### Feature

Added GB300 support to cos-extensions.

### Fixed

Added support for NVIDIA driver v535.274.02 and v570.195.03.

### Fixed

Upgraded sys-apps/pv to v1.9.44.

### Security

Fixed CVE-2025-11413, CVE-2025-11414 in binutils-libs.

---
## 2025-10-24

### cos-125-19216-0-110

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.46](https://cos.googlesource.com/third_party/kernel/+/6bf8e7e2ed9d2fd0a8381ab1bd6e659b24b01807 ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19216.0.110/lakitu/gpu_driver_versions.textproto) |

### Changed

Updated cos-gpu-installer to v2.5.8.

### Changed

Added support for A4X-Max NICs.

### Changed

Updated app-containers/runc to v1.2.7.

### Feature

Added support for NVIDIA GB300 devices.

### Fixed

Reduced gcr\_wait\_online retry gap.

### Fixed

Upgraded sys-apps/less to v685.

### Fixed

Upgraded sys-apps/pv to v1.9.42.

### Fixed

Upgraded sys-apps/hwdata to v0.400.

### Security

Fixed CVE-2025-11494 in binutils-libs.

### Security

Fixed CVE-2025-11495 in binutils-libs.

### Security

Fixed CVE-2025-11412 in binutils-libs.

### Changed

Runtime sysctl changes:

* Changed: net.ipv4.udp\_mem: 188034 250714 376068 -> 188034 250715 376068

### cos-dev-129-19334-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.53](https://cos.googlesource.com/third_party/kernel/+/873f2db84b5c40b7a0efab7db35eff2471f51e16 ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19334.0.0/lakitu/gpu_driver_versions.textproto) |

### Changed

Updated cos-gpu-installer to v2.5.8.

### Changed

Added support for A4X-Max NICs.

### Changed

Updated app-containers/runc to v1.2.7.

### Feature

Added support for NVIDIA GB300 devices.

### Fixed

Upgraded sys-auth/pambase to v20251013.

### Fixed

Upgraded app-admin/google-guest-configs to v20251014.00.

### Fixed

Upgraded sys-apps/hwdata to v0.400.

### Fixed

Upgraded sys-apps/pv to v1.9.42.

### Security

Fixed CVE-2025-11494 in binutils-libs.

### Security

Fixed CVE-2025-11495 in binutils-libs.

### Security

Fixed CVE-2025-11412 in binutils-libs.

---
## 2025-10-20

### cos-117-18613-439-2

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.111](https://cos.googlesource.com/third_party/kernel/+/4c5be9a246727bd6ede85b46b5df0625cb5ee48e ) | v24.0.9 | v1.7.28 | [See List](https://storage.googleapis.com/cos-tools/18613.439.2/lakitu/gpu_driver_versions.textproto) |

### Announcement

This is an [LTS Refresh release](https://cloud.google.com/container-optimized-os/docs/concepts/versioning#lts_refresh_releases).

### Fixed

Reduced gcr\_wait\_online retry gap.

### Fixed

Added task information collection to sosreports.

### Fixed

Updated golang.org/x/crypto, golang.org/x/net, and
golang.org/x/oauth2 in kubelet and kubectl.

### Fixed

Upgraded app-admin/google-guest-configs to v20250805.00.

### Fixed

Upgraded dev-lang/go to v1.23.12.

### Fixed

Upgraded sys-apps/gentoo-functions to v1.7.4.

### Fixed

Upgraded net-nds/rpcbind to v1.2.8.

### Fixed

Upgraded dev-libs/expat to v2.7.3.

### Fixed

Upgraded app-admin/sudo to v1.9.17\_p2.

### Fixed

Upgraded dev-db/sqlite to v3.50.3.

### Security

Fixed CVE-2025-41244 in app-emulation/open-vm-tools.

### Security

Fixed KCTF-6bb73db in the Linux Kernel.

### Security

Fixed KCTF-cd8ae32 in the Linux kernel.

### Security

Fixed CVE-2025-39961 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811830 -> 811764

### cos-121-18867-199-105

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.105](https://cos.googlesource.com/third_party/kernel/+/0fa56c0469c8f8bfc8ec24e71a3ae959d3b750d3 ) | v27.5.1 | v2.0.6 | [See List](https://storage.googleapis.com/cos-tools/18867.199.105/lakitu/gpu_driver_versions.textproto) |

### Fixed

Added task information collection to sosreports.

### Fixed

Updated golang.org/x/crypto, golang.org/x/net, and
golang.org/x/oauth2 in kubelet and kubectl.

### Security

Fixed CVE-2025-39970 in the Linux kernel.

### Security

Fixed CVE-2025-39975 in the Linux kernel.

### Security

Fixed CVE-2025-39968 in the Linux kernel.

### Security

Fixed CVE-2025-39998 in the Linux kernel.

### Security

Fixed CVE-2025-39971 in the Linux kernel.

### Security

Fixed CVE-2025-39972 in the Linux kernel.

### Security

Fixed CVE-2025-39969 in the Linux kernel.

### Security

Fixed CVE-2025-39980 in the Linux kernel.

### Security

Fixed CVE-2025-39977 in the Linux kernel.

### Security

Fixed KCTF-6bb73db in the Linux Kernel.

### Security

Fixed CVE-2025-39961 in the Linux kernel.

### Security

Fixed KCTF-cd8ae32 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811792 -> 811798

### cos-125-19216-0-100

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.46](https://cos.googlesource.com/third_party/kernel/+/6bf8e7e2ed9d2fd0a8381ab1bd6e659b24b01807 ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19216.0.100/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-39992 in the Linux kernel.

### Security

Fixed CVE-2025-39990 in the Linux kernel.

### Security

Fixed CVE-2025-39998 in the Linux kernel.

### Security

Fixed CVE-2025-38322 in the Linux kernel.

### Security

Fixed CVE-2025-39977 in the Linux kernel.

### Security

Fixed CVE-2025-39973 in the Linux kernel.

### Security

Fixed CVE-2025-39969 in the Linux kernel.

### Security

Fixed CVE-2025-39940 in the Linux kernel.

### Security

Fixed CVE-2025-39971 in the Linux kernel.

### Security

Fixed CVE-2025-39972 in the Linux kernel.

### Security

Fixed CVE-2025-39975 in the Linux kernel.

### Security

Fixed CVE-2025-39980 in the Linux kernel.

### Security

Fixed CVE-2025-39984 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811534 -> 811421
* Changed: net.ipv4.udp\_mem: 188034 250715 376068 -> 188034 250714 376068

### cos-dev-129-19326-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.53](https://cos.googlesource.com/third_party/kernel/+/873f2db84b5c40b7a0efab7db35eff2471f51e16 ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19326.0.0/lakitu/gpu_driver_versions.textproto) |

### Changed

Updated the Linux kernel to v6.12.53.

### Fixed

Reduced gcr\_wait\_online retry gap.

### Fixed

Updated the dump capture kernel to v6.12.52.

### Fixed

Updated golang.org/x/crypto, golang.org/x/net, and
golang.org/x/oauth2 in kubelet and kubectl.

### Security

Fixed KCTF-6bb73db in the Linux Kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811438 -> 811426

### cos-113-18244-448-79

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.151](https://cos.googlesource.com/third_party/kernel/+/231e818dc133cd66210c238e1b21898bf6ffc3c6 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.448.79/lakitu/gpu_driver_versions.textproto) |

### Fixed

Reduced gcr\_wait\_online retry gap.

### Fixed

Added task information collection to sosreports.

### Security

Fixed CVE-2025-41244 in app-emulation/open-vm-tools.

### Security

Fixed CVE-2025-39977 in the Linux kernel.

### Security

Fixed CVE-2025-39980 in the Linux kernel.

### Security

Fixed KCTF-6bb73db in the Linux Kernel.

---
## 2025-10-17

### cos-125-19216-0-94

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.46](https://cos.googlesource.com/third_party/kernel/+/50e2212a52072ff4b0d0c40457be44291865fa70 ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19216.0.94/lakitu/gpu_driver_versions.textproto) |

### Fixed

Updated the dump capture kernel to v6.12.52.

### Fixed

Added task information collection to sosreports.

### Fixed

Updated golang.org/x/crypto, golang.org/x/net, and
golang.org/x/oauth2 in kubelet and kubectl.

### Security

Fixed CVE-2025-41244 in app-emulation/open-vm-tools.

### Security

Fixed KCTF-6bb73db in the Linux Kernel.

### Security

Fixed CVE-2025-39963 in the Linux kernel.

### Security

Fixed CVE-2025-39965 in the Linux kernel.

### Security

Fixed CVE-2025-39961 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811514 -> 811534
* Changed: net.ipv4.udp\_mem: 188034 250714 376068 -> 188034 250715 376068

---
## 2025-10-13

### cos-dev-129-19319-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.50](https://cos.googlesource.com/third_party/kernel/+/3c1532a68eb1ef3c5e11dc5b860713612086c4ce ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19319.0.0/lakitu/gpu_driver_versions.textproto) |

### Changed

Updated the Linux kernel to v6.12.50.

### Feature

Added support for NVIDIA driver v580.95.05. Updated all latest driver version and default driver versions for NVIDIA\_GB200 and NVIDIA\_B200 to v580.95.05.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.4.

### Fixed

Updated toolbox container image tag to v20251002.

### Fixed

Upgraded chromeos-base/google-breakpad to v2025.10.06.205107-r254.

### Fixed

Upgraded dev-libs/expat to v2.7.3.

### Fixed

Upgraded sys-apps/hwdata to v0.399.

### Fixed

Upgraded net-libs/libtirpc to v1.3.7.

### Fixed

Partially fixed an issue where excessive contention among writeback kworkers when switching a large number of inodes between cgroups could lead to system unresponsiveness.

### Security

Upgraded open-vm-tools to 13.0.5. This fixes CVE-2025-41244 in anthos variant.

### Security

Fixed CVE-2025-11081, CVE-2025-11082 and CVE-2025-11083 in sys-libs/binutils-libs.

### Security

Updated dev-python/urllib3 to v2.5.0. This resolves
CVE-2025-50181.

### Security

Updated sys-apps/coreutils to v9.5. This resolves
CVE-2024-0684.

### Security

Fixed KCTF-134121b in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811493 -> 811438
* Changed: net.ipv4.udp\_mem: 188034 250714 376068 -> 188034 250715 376068

### cos-121-18867-199-98

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.105](https://cos.googlesource.com/third_party/kernel/+/45bce2b8e465ad477610e2c5d7562a63161c2e93 ) | v27.5.1 | v2.0.6 | [See List](https://storage.googleapis.com/cos-tools/18867.199.98/lakitu/gpu_driver_versions.textproto) |

### Feature

Added support for NVIDIA driver v580.95.05. Updated all latest driver version and default driver versions for NVIDIA\_GB200 and NVIDIA\_B200 to v580.95.05.

### Fixed

Upgraded app-admin/node-problem-detector to v0.8.22.

### Fixed

Updated toolbox container image tag to v20251002.

### Fixed

Upgraded sys-apps/hwdata to v0.399.

### Fixed

Partially fixed an issue where excessive contention among writeback kworkers when switching a large number of inodes between cgroups could lead to system unresponsiveness.

### Security

Fixed CVE-2025-41244 in app-emulation/open-vm-tools in
anthos variant.

### Security

Fixed CVE-2025-11081, CVE-2025-11082 and CVE-2025-11083 in sys-libs/binutils-libs.

### Security

Fixed CVE-2025-23143 in the Linux kernel.

### Security

Fixed CVE-2025-39947 in the Linux kernel.

### Security

Fixed KCTF-134121b in the Linux kernel.

### Security

Fixed CVE-2025-39931 in the Linux kernel.

### Security

Fixed CVE-2025-39953 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811724 -> 811792

### cos-125-19216-0-87

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.46](https://cos.googlesource.com/third_party/kernel/+/5ee1685d45ceceb19bdc81e90ae4e54c24ab561a ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19216.0.87/lakitu/gpu_driver_versions.textproto) |

### Feature

Added support for NVIDIA driver v580.95.05. Updated all latest driver version and default driver versions for NVIDIA\_GB200 and NVIDIA\_B200 to v580.95.05.

### Fixed

Upgraded app-admin/node-problem-detector to v0.8.22.

### Fixed

Upgraded sys-apps/hwdata to v0.399.

### Fixed

Partially fixed an issue where excessive contention among writeback kworkers when switching a large number of inodes between cgroups could lead to system unresponsiveness.

### Security

Fixed CVE-2025-11081, CVE-2025-11082 and CVE-2025-11083 in sys-libs/binutils-libs.

### Security

Fixed CVE-2025-39931 in the Linux kernel.

### Security

Fixed CVE-2025-39953 in the Linux kernel.

### Security

Fixed CVE-2025-39947 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811500 -> 811514

### cos-113-18244-448-73

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.151](https://cos.googlesource.com/third_party/kernel/+/5d50d9defad33f7338599079ca039107113994b5 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.448.73/lakitu/gpu_driver_versions.textproto) |

### Fixed

Updated toolbox container image tag to v20251002.

### Fixed

Upgraded sys-apps/hwdata to v0.399.

### Security

Fixed CVE-2025-11081, CVE-2025-11082 and CVE-2025-11083 in sys-libs/binutils-libs.

### Security

Fixed CVE-2025-23143 in the Linux kernel.

### Security

Fixed KCTF-134121b in the Linux kernel.

### Security

Fixed CVE-2025-39931 in the Linux kernel.

### Security

Fixed CVE-2025-39953 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811950 -> 812035

### cos-117-18613-339-97

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.105](https://cos.googlesource.com/third_party/kernel/+/66eb292ddbb8ce45011021bc66763a342024033e ) | v24.0.9 | v1.7.28 | [See List](https://storage.googleapis.com/cos-tools/18613.339.97/lakitu/gpu_driver_versions.textproto) |

### Feature

Added support for NVIDIA driver v580.95.05. Updated all latest driver version and default driver versions for NVIDIA\_GB200 and NVIDIA\_B200 to v580.95.05.

### Fixed

Upgraded app-admin/node-problem-detector to v0.8.22.

### Security

Fixed CVE-2025-11081, CVE-2025-11082 and CVE-2025-11083 in sys-libs/binutils-libs.

### Security

Fixed CVE-2025-23143 in the Linux kernel.

### Security

Fixed CVE-2025-39947 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811755 -> 811830

---
## 2025-10-09

### cos-117-18613-339-89

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.105](https://cos.googlesource.com/third_party/kernel/+/2ffcc1008ec07bc0d54abf1e34ffa84d16b697cb ) | v24.0.9 | v1.7.28 | [See List](https://storage.googleapis.com/cos-tools/18613.339.89/lakitu/gpu_driver_versions.textproto) |

### Fixed

Updated toolbox container image tag to v20251002.

### Fixed

Upgraded sys-apps/hwdata to v0.399.

### Fixed

Partially fixed the system not responding caused by excessive contention among writeback kworkers when switching a large number of inodes between cgroups.

### Security

Fixed KCTF-134121b in the Linux kernel.

### Security

Fixed CVE-2025-39953 in the Linux kernel.

### Security

Fixed CVE-2025-39931 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811788 -> 811755

### cos-125-19216-0-80

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.46](https://cos.googlesource.com/third_party/kernel/+/499c3487fad22aa2a6160db596030afb3de49edd ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19216.0.80/lakitu/gpu_driver_versions.textproto) |

### Announcement

Promoted Milestone 125 to stable.

### Security

Fixed KCTF-134121b in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811450 -> 811500
* Changed: net.ipv4.udp\_mem: 188034 250715 376068 -> 188034 250714 376068

### Changed

Updated toolbox container image tag to v20251002.

---
## 2025-10-06

### cos-beta-125-19216-0-76

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.46](https://cos.googlesource.com/third_party/kernel/+/63e0810f15dbfa9fb8126501f54ab3cfb234ca55 ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19216.0.76/lakitu/gpu_driver_versions.textproto) |

### Feature

Configured the cos-gpu-installer to use R580 drivers as the
default GPU drivers.

### Fixed

Add support for NVIDIA MFT Tools v4.33.0.

### Security

Updated dev-python/urllib3 to v1.26.18 and fixed CVE-2025-50181.

### Security

Updated dev-python/jinja to v3.1.6. This resolves
CVE-2024-56326, CVE-2024-56201 and CVE-2025-27516.

### Security

Fixed CVE-2025-39913 in the Linux kernel.

### Security

Fixed CVE-2025-39914 in the Linux kernel.

### Security

Fixed CVE-2025-39911 in the Linux kernel.

### Security

Fixed CVE-2025-39926 in the Linux kernel.

### Security

Fixed CVE-2025-39917 in the Linux kernel.

### Security

Fixed CVE-2025-22106 in the Linux kernel.

### Security

Fixed KCTF-1b34cbb in the Linux kernel.

### Security

Fixed CVE-2025-39886 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811504 -> 811450

### cos-121-18867-199-88

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.105](https://cos.googlesource.com/third_party/kernel/+/b1375912423c5d03f213ed57baff26d12a3d6d79 ) | v27.5.1 | v2.0.6 | [See List](https://storage.googleapis.com/cos-tools/18867.199.88/lakitu/gpu_driver_versions.textproto) |

### Fixed

Add support for NVIDIA MFT Tools v4.33.0.

### Security

Fixed CVE-2025-50181 in dev-python/urllib3.

### Security

Fixed CVE-2025-39914 in the Linux kernel.

### Security

Fixed CVE-2025-39913 in the Linux kernel.

### Security

Fixed CVE-2025-39911 in the Linux kernel.

### Security

Fixed CVE-2025-22106 in the Linux kernel.

### Security

Fixed KCTF-1b34cbb in the Linux kernel.

### Security

Fixed CVE-2025-39882 in the Linux kernel.

### Security

Fixed CVE-2025-39886 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811826 -> 811724

### cos-117-18613-339-84

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.105](https://cos.googlesource.com/third_party/kernel/+/82b411b602e6c923c1828944e6d849ba41f1eaa1 ) | v24.0.9 | v1.7.28 | [See List](https://storage.googleapis.com/cos-tools/18613.339.84/lakitu/gpu_driver_versions.textproto) |

### Fixed

Add support for NVIDIA MFT Tools v4.33.0.

### Security

Fixed CVE-2025-50181 in dev-python/urllib3.

### Security

Fixed CVE-2025-39914 in the Linux kernel.

### Security

Fixed CVE-2025-39913 in the Linux kernel.

### Security

Fixed CVE-2025-39911 in the Linux kernel.

### Security

Fixed CVE-2025-22106 in the Linux kernel.

### Security

Fixed KCTF-1b34cbb in the Linux kernel.

### Security

Fixed CVE-2025-39882 in the Linux kernel.

### Security

Fixed CVE-2025-39886 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811817 -> 811788

### cos-dev-129-19302-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.49](https://cos.googlesource.com/third_party/kernel/+/bca084acf36df7105bde6e24bdee99b4cc82df6b ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19302.0.0/lakitu/gpu_driver_versions.textproto) |

### Changed

Updated the Linux kernel to v6.12.49.

### Feature

Configured the cos-gpu-installer to use R580 drivers as the
default GPU drivers.

### Fixed

Add support for NVIDIA MFT Tools v4.33.0.

### Security

Updated dev-python/jinja to v3.1.6. This resolves
CVE-2024-56326, CVE-2024-56201 and CVE-2025-27516.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811490 -> 811493
* Changed: net.ipv4.udp\_mem: 188034 250715 376068 -> 188034 250714 376068

### cos-113-18244-448-63

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.151](https://cos.googlesource.com/third_party/kernel/+/9264165a8b85e3d390b9b1627029eb486d0b5a77 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.448.63/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-50181 in dev-python/urllib3.

### Security

Fixed CVE-2025-39914 in the Linux kernel.

### Security

Fixed CVE-2025-39913 in the Linux kernel.

### Security

Fixed KCTF-1b34cbb in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812039 -> 811950

---
## 2025-09-29

### cos-beta-125-19216-0-62

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.46](https://cos.googlesource.com/third_party/kernel/+/96bbdbf724fadf236b71f17314bc6e716a7e2031 ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19216.0.62/lakitu/gpu_driver_versions.textproto) |

### Fixed

Updated app-admin/node-problem-detector to v0.8.21.

### Fixed

Updated golang.org/x/oauth2, golang.org/x/net,
golang.org/x/crypto, and github.com/golang-jwt/jwt/v5 in Docker.

### Security

Fixed CVE-2025-39882 in the Linux kernel.

### Security

Fixed KCTF-0aeb54a in the Linux Kernel.

### Security

Fixed CVE-2025-39884 in the Linux kernel.

### Security

Fixed CVE-2025-40300 in the Linux kernel.

### Security

Fixed CVE-2025-39881 in the Linux kernel.

### Security

Fixed CVE-2025-39883 in the Linux kernel.

### cos-dev-129-19290-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.48](https://cos.googlesource.com/third_party/kernel/+/062ea04d39b48ae7b92268575cd91677e97dd59d ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19290.0.0/lakitu/gpu_driver_versions.textproto) |

### Changed

Updated the Linux kernel to v6.12.48.

### Feature

Added CPU balloon support for ARM CPUs.

### Feature

Added support for the fwctl subsystem and the Mellanox fwctl driver for ARM64.

### Fixed

Upgraded sys-auth/pambase to v20250906.

### Fixed

Upgraded app-admin/google-guest-configs to v20250913.00.

### Fixed

Upgraded dev-libs/expat to v2.7.2.

### Fixed

Updated golang.org/x/oauth2, golang.org/x/net, golang.org/x/crypto, and github.com/golang-jwt/jwt/v5 in Docker.

### cos-117-18613-339-77

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.105](https://cos.googlesource.com/third_party/kernel/+/38b7911a3e469f3db4aeeb6e29daae6617e47384 ) | v24.0.9 | v1.7.28 | [See List](https://storage.googleapis.com/cos-tools/18613.339.77/lakitu/gpu_driver_versions.textproto) |

### Fixed

Updated golang.org/x/crypto, golang.org/x/net,
golang.org/x/oauth2, and github.com/golang-jwt/jwt/v4 in Docker.

### Security

Updated dev-python/jinja to v3.1.6. This resolves
CVE-2024-56326, CVE-2024-56201 and CVE-2025-27516.

### Security

Fixed KCTF-0aeb54a in the Linux Kernel.

### Security

Fixed CVE-2025-39881 in the Linux kernel.

### Security

Fixed CVE-2025-39883 in the Linux kernel.

### Security

Fixed CVE-2025-40300 in the Linux kernel.

### cos-113-18244-448-58

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.151](https://cos.googlesource.com/third_party/kernel/+/cdea5873474cabb0b26402f65fdcc1df608af567 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.448.58/lakitu/gpu_driver_versions.textproto) |

### Fixed

Added support for NVIDIA driver v580.82.07.
Updated all latest driver version and default driver
versions for NVIDIA\_B200 to v580.82.07.

### Security

Updated dev-python/jinja to v3.1.6. This resolves
CVE-2024-56326, CVE-2024-56201 and CVE-2025-27516.

### Security

Fixed KCTF-0aeb54a in the Linux Kernel.

### Security

Fixed CVE-2025-39881 in the Linux kernel.

### Security

Fixed CVE-2025-39883 in the Linux kernel.

### Security

Fixed CVE-2025-40300 in the Linux kernel.

### cos-121-18867-199-80

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.105](https://cos.googlesource.com/third_party/kernel/+/0e0315b16868f789862900711ad3d92750ea17c5 ) | v27.5.1 | v2.0.6 | [See List](https://storage.googleapis.com/cos-tools/18867.199.80/lakitu/gpu_driver_versions.textproto) |

### Fixed

Updated golang.org/x/oauth2, golang.org/x/net,
golang.org/x/crypto, and github.com/golang-jwt/jwt/v5 in Docker.

### Security

Updated dev-python/jinja to v3.1.6. This resolves
CVE-2024-56326, CVE-2024-56201 and CVE-2025-27516.

### Security

Fixed KCTF-0aeb54a in the Linux Kernel.

### Security

Fixed CVE-2025-39881 in the Linux kernel.

### Security

Fixed CVE-2025-39883 in the Linux kernel.

### Security

Fixed CVE-2025-40300 in the Linux kernel.

---
## 2025-09-24

### cos-beta-125-19216-0-53

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.46](https://cos.googlesource.com/third_party/kernel/+/6963667c07329fd67fdfa97b2c039c916e93a348 ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19216.0.53/lakitu/gpu_driver_versions.textproto) |

### Changed

Updated cos-gpu-installer to v2.5.7.

### Feature

Added support for the fwctl subsystem and the Mellanox fwctl driver for ARM64.

### Fixed

Added support for NVIDIA driver v580.82.07.
Updated all latest driver version and default driver
versions for NVIDIA\_GB200 and NVIDIA\_B200 to v580.82.07.

### Fixed

Upgraded dev-libs/libxslt to version 1.1.43-r1.

### Fixed

Updated the Linux kernel to v6.12.46.

### Security

Upgraded dev-libs/libxml2 to version 2.13.9. This fixes
CVE-2025-9714.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811500 -> 811534

### Changed

Enabled Coherent Driver Memory Management by default when installing GPU drivers on GB2000.

### cos-117-18613-339-70

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.105](https://cos.googlesource.com/third_party/kernel/+/6132d6c35a2b10e178a2cc0eb1df4f55ed0bea3e ) | v24.0.9 | v1.7.28 | [See List](https://storage.googleapis.com/cos-tools/18613.339.70/lakitu/gpu_driver_versions.textproto) |

### Changed

Updated cos-gpu-installer to v2.5.7.

### Fixed

Updated golang.org/x/crypto in google-osconfig-agent to v0.31.0.

### Fixed

Added support for NVIDIA driver v580.82.07.
Updated all latest driver version and default driver
versions for NVIDIA\_GB200 and NVIDIA\_B200 to v580.82.07.

### Fixed

Upgraded dev-libs/libxslt to version 1.1.43-r1.

### Fixed

Updated the Linux kernel to v6.6.105.

### Security

Upgraded dev-libs/libxml2 to version 2.13.9. This fixes
CVE-2025-9714.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811774 -> 811794

### Changed

Enabled Coherent Driver Memory Management by default when installing GPU drivers on GB2000.

### cos-113-18244-448-50

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.151](https://cos.googlesource.com/third_party/kernel/+/cf1698d307efdf83b0d49811c6702f5c476d3347 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.448.50/lakitu/gpu_driver_versions.textproto) |

### Changed

Updated cos-gpu-installer to v2.5.7.

### Fixed

Updated golang.org/x/crypto in google-guest-agent to v0.31.0.

### Fixed

Updated golang.org/x/crypto in google-osconfig-agent to v0.31.0.

### Fixed

Upgraded dev-libs/libxslt to version 1.1.43-r1.

### Fixed

Updated the Linux kernel to v6.1.151.

### Security

Upgraded dev-libs/libxml2 to version 2.13.9. This fixes
CVE-2025-9714.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811983 -> 812054

### Changed

Enabled Coherent Driver Memory Management by default when installing GPU drivers on GB2000.

### cos-dev-129-19284-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.47](https://cos.googlesource.com/third_party/kernel/+/cae186e568245769d61ab1cff0f14366822276c7 ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19284.0.0/lakitu/gpu_driver_versions.textproto) |

### Changed

Updated cos-gpu-installer to v2.5.7.

### Changed

Updated the Linux kernel to v6.12.47.

### Fixed

Added support for NVIDIA driver v580.82.07.
Updated all latest driver version and default driver
versions for NVIDIA\_GB200 and NVIDIA\_B200 to v580.82.07.

### Fixed

Upgraded dev-libs/libxslt to version 1.1.43-r1.

### Security

Upgraded dev-libs/libxml2 to version 2.13.9. This fixes
CVE-2025-9714, CVE-2025-32415 and CVE-2025-32414.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811423 -> 811483
* Changed: net.ipv4.udp\_mem: 188034 250715 376068 -> 188034 250714 376068

### Changed

Enabled Coherent Driver Memory Management by default when installing GPU drivers on GB2000.

### cos-109-17800-570-50

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.151](https://cos.googlesource.com/third_party/kernel/+/a4114b18351d2a6e0d84a3c7b02e4513ced87fcf ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/17800.570.50/lakitu/gpu_driver_versions.textproto) |

### Changed

Updated cos-gpu-installer to v2.5.7.

### Fixed

Updated golang.org/x/crypto in google-osconfig-agent to v0.31.0.

### Fixed

Upgraded dev-libs/libxslt to version 1.1.43-r1.

### Fixed

Updated the Linux kernel to v6.1.151.

### Security

Upgraded dev-libs/libxml2 to version 2.13.9. This fixes
CVE-2025-9714.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812272 -> 812258

### Changed

Enabled Coherent Driver Memory Management by default when installing GPU drivers on GB2000.

### cos-121-18867-199-73

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.105](https://cos.googlesource.com/third_party/kernel/+/6b5ca3235d0b2ee0728b27431e9c285a91583f4c ) | v27.5.1 | v2.0.6 | [See List](https://storage.googleapis.com/cos-tools/18867.199.73/lakitu/gpu_driver_versions.textproto) |

### Changed

Updated cos-gpu-installer to v2.5.7.

### Fixed

Added support for NVIDIA driver v580.82.07. Updated all latest driver version and default driver versions for NVIDIA\_GB200 and NVIDIA\_B200 to v580.82.07.

### Fixed

Upgraded dev-libs/libxslt to version 1.1.43-r1.

### Security

Upgraded dev-libs/libxml2 to version 2.13.9. This fixes
CVE-2025-9714.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811710 -> 811752

### Changed

Enabled Coherent Driver Memory Management by default when installing GPU drivers on GB2000.

---
## 2025-09-16

### cos-121-18867-199-65

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.105](https://cos.googlesource.com/third_party/kernel/+/6b5ca3235d0b2ee0728b27431e9c285a91583f4c ) | v27.5.1 | v2.0.6 | [See List](https://storage.googleapis.com/cos-tools/18867.199.65/lakitu/gpu_driver_versions.textproto) |

### Feature

Added GDRCopy kernel module for NVIDIA drivers.

### Feature

Added support for NVIDIA MFT Tools on arm64.

### Fixed

Updated the Linux kernel to v6.6.105.

### Security

Fixed CVE-2025-39782 in the Linux kernel.

### Security

Fixed CVE-2025-38608 in the Linux kernel.

### Security

Fixed CVE-2025-38622 in the Linux kernel.

### Security

Fixed CVE-2025-38639 in the Linux kernel.

### Security

Fixed CVE-2025-38572 in the Linux kernel.

### Security

Fixed CVE-2025-38588 in the Linux kernel.

### Security

Fixed CVE-2025-38349 in the Linux kernel.

### Security

Fixed CVE-2025-38550 in the Linux kernel.

### Security

Fixed CVE-2025-38568 in the Linux kernel.

### Security

Fixed CVE-2025-38645 in the Linux kernel.

### Security

Fixed CVE-2025-38640 in the Linux kernel.

### Security

Fixed CVE-2025-38528 in the Linux kernel.

### Security

Fixed CVE-2025-38563 in the Linux kernel.

### Security

Fixed CVE-2025-38539 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811788 -> 811710

### cos-117-18613-339-65

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.97](https://cos.googlesource.com/third_party/kernel/+/125bc228c1f1f826079ca5f36f78bb09932bb486 ) | v24.0.9 | v1.7.28 | [See List](https://storage.googleapis.com/cos-tools/18613.339.65/lakitu/gpu_driver_versions.textproto) |

### Feature

Added GDRCopy kernel module for NVIDIA drivers.

### Feature

Added support for NVIDIA MFT Tools on arm64.

### Security

Fixed CVE-2025-38588 in the Linux kernel.

### Security

Fixed CVE-2025-38622 in the Linux kernel.

### Security

Fixed CVE-2025-38608 in the Linux kernel.

### Security

Fixed CVE-2025-38587 in the Linux kernel.

### Security

Fixed CVE-2025-38527 in the Linux kernel.

### Security

Fixed CVE-2025-38571 in the Linux kernel.

### Security

Fixed CVE-2025-38572 in the Linux kernel.

### Security

Fixed CVE-2025-38566 in the Linux kernel.

### Security

Fixed CVE-2025-38568 in the Linux kernel.

### Security

Fixed CVE-2025-38565 in the Linux kernel.

### Security

Fixed CVE-2025-38639 in the Linux kernel.

### Security

Fixed CVE-2025-38645 in the Linux kernel.

### Security

Fixed CVE-2025-38640 in the Linux kernel.

### Security

Fixed CVE-2025-38528 in the Linux kernel.

### Security

Fixed CVE-2025-38539 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811749 -> 811774

### cos-beta-125-19216-0-47

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.41](https://cos.googlesource.com/third_party/kernel/+/fcd7852f14840b42feeae954c5e2b8d5b3da6958 ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19216.0.47/lakitu/gpu_driver_versions.textproto) |

### Fixed

Fixed a kernel bug which caused boot to fail for n4 machine types.

### Feature

Added GDRCopy kernel module for NVIDIA drivers.

### Feature

Added support for NVIDIA MFT Tools on arm64.

### Security

Fixed CVE-2025-38640 in the Linux kernel.

### Security

Fixed CVE-2025-38614 in the Linux kernel.

### Security

Fixed CVE-2025-38587 in the Linux kernel.

### Security

Fixed CVE-2025-38588 in the Linux kernel.

### Security

Fixed CVE-2025-38572 in the Linux kernel.

### Security

Fixed CVE-2025-38622 in the Linux kernel.

### Security

Fixed CVE-2025-38608 in the Linux kernel.

### Security

Fixed CVE-2025-38565 in the Linux kernel.

### Security

Fixed CVE-2025-38645 in the Linux kernel.

### Security

Fixed CVE-2025-38571 in the Linux kernel.

### Security

Fixed CVE-2025-38568 in the Linux kernel.

### Security

Fixed CVE-2025-38639 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811507 -> 811500

### cos-113-18244-448-43

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.144](https://cos.googlesource.com/third_party/kernel/+/e585ffc1d4d502fa00b73b252e2d9076f070513d ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.448.43/lakitu/gpu_driver_versions.textproto) |

### Feature

Added GDRCopy kernel module for NVIDIA drivers.

### Feature

Added IPv6 support for machines using the IDPF driver.

### Security

Fixed CVE-2025-38608 in the Linux kernel.

### Security

Fixed CVE-2025-38639 in the Linux kernel.

### Security

Fixed CVE-2025-38572 in the Linux kernel.

### Security

Fixed CVE-2025-38553 in the Linux kernel.

### Security

Fixed CVE-2025-38550 in the Linux kernel.

### Security

Fixed CVE-2025-38588 in the Linux kernel.

### Security

Fixed CVE-2025-38587 in the Linux kernel.

### Security

Fixed CVE-2025-38527 in the Linux kernel.

### Security

Fixed CVE-2025-38622 in the Linux kernel.

### Security

Fixed CVE-2025-38528 in the Linux kernel.

### Security

Fixed CVE-2025-38563 in the Linux kernel.

### Security

Fixed CVE-2025-38565 in the Linux kernel.

### Security

Fixed CVE-2025-38539 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812017 -> 811983

### cos-109-17800-570-46

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.143](https://cos.googlesource.com/third_party/kernel/+/21a09914420b38facc9d5d41d6790e66c9786c31 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/17800.570.46/lakitu/gpu_driver_versions.textproto) |

### Feature

Added GDRCopy kernel module for NVIDIA drivers.

### Security

Fixed CVE-2025-38608 in the Linux kernel.

### Security

Fixed CVE-2025-38639 in the Linux kernel.

### Security

Fixed CVE-2025-38622 in the Linux kernel.

### Security

Fixed CVE-2025-38572 in the Linux kernel.

### Security

Fixed CVE-2025-38588 in the Linux kernel.

### Security

Fixed CVE-2025-38565 in the Linux kernel.

### Security

Fixed CVE-2025-38587 in the Linux kernel.

### Security

Fixed CVE-2025-38539 in the Linux kernel.

### Security

Fixed CVE-2025-38645 in the Linux kernel.

### Security

Fixed CVE-2025-38528 in the Linux kernel.

### Security

Fixed CVE-2025-38527 in the Linux kernel.

### Security

Fixed CVE-2025-38553 in the Linux kernel.

### Security

Fixed CVE-2025-38550 in the Linux kernel.

### Security

Fixed CVE-2025-38563 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812270 -> 812272

### cos-dev-129-19279-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.46](https://cos.googlesource.com/third_party/kernel/+/345ad6a408b0f8b808d2818aafac95e470de47c1 ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19279.0.0/lakitu/gpu_driver_versions.textproto) |

### Fixed

Fixed a kernel bug which caused boot to fail for n4 machine types.

### Changed

Updated the Linux kernel to v6.12.46.

### Feature

Added GDRCopy kernel module for NVIDIA drivers.

### Feature

Added support for NVIDIA MFT Tools on arm64.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811510 -> 811423

---
## 2025-09-08

### cos-dev-129-19271-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.43](https://cos.googlesource.com/third_party/kernel/+/e342d60a146658d84ddceee66940ed6686f19d93 ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19271.0.0/lakitu/gpu_driver_versions.textproto) |

### Changed

Added kernel support for bare-metal on the NVIDIA Grace platform.

### Changed

Updated the Linux kernel to v6.12.43.

### Feature

Added iRDMA support in the Linux kernel.

### Feature

Enabled dynamic vlan configuration for non-primary NICs.

### Feature

Added TDX RTMR support.

### Feature

Disabled DNSSEC by default for COS TPU VMs.

### Feature

Added IPv6 support for machines using the IDPF driver.

### Fixed

Upgraded sys-auth/pambase to v20250826.

### Fixed

Upgraded app-admin/google-guest-configs to v20250826.00.

### Fixed

Upgraded app-admin/google-guest-configs to v20250818.00.

### Fixed

Installed app-misc/c\_rehash.

### Fixed

Upgraded chromeos-base/google-breakpad to v2025.08.18.161925-r245.

### Fixed

Upgraded sys-apps/file to v5.46-r3.

### Fixed

Upgraded sys-apps/hwdata to v0.398.

### Fixed

Fixed an issue where cpusets cgroups did not work with
cgroup v1 enabled.

### Security

Fixed CVE-2025-6052 in dev-libs/glib.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811419 -> 811510

### cos-beta-125-19216-0-38

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.41](https://cos.googlesource.com/third_party/kernel/+/15fd269cbaf8aa5f8f789db43e9a49c81fc9f3ab ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19216.0.38/lakitu/gpu_driver_versions.textproto) |

### Feature

Added NVIDIA GPU driver's R580 branch. Updated the LATEST GPU driver label to version 580.65.06.

### Fixed

Disabled network management by the google-guest-agent.

### Security

Fixed CVE-2025-38676 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811504 -> 811507

### cos-117-18613-339-56

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.97](https://cos.googlesource.com/third_party/kernel/+/834e8ff60aef5342c81ec8c298c3f054111c4988 ) | v24.0.9 | v1.7.28 | [See List](https://storage.googleapis.com/cos-tools/18613.339.56/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-38351 in the Linux kernel.

### Security

Fixed CVE-2025-38676 in the Linux kernel.

### Security

Fixed CVE-2025-38322 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811812 -> 811749

### cos-113-18244-448-39

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.144](https://cos.googlesource.com/third_party/kernel/+/7415e491350efbbbae38329dd16ecd79204ebe04 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.448.39/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-38676 in the Linux kernel.

### Security

Fixed CVE-2025-38322 in the Linux kernel.

### Security

Fixed CVE-2024-58240 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812049 -> 812017

### cos-109-17800-570-43

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.143](https://cos.googlesource.com/third_party/kernel/+/251d4a8789b175c70dd0bc30d661571ca4535092 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/17800.570.43/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-38676 in the Linux kernel.

### Security

Fixed CVE-2025-38322 in the Linux kernel.

### Security

Fixed CVE-2024-58240 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812262 -> 812270

### cos-121-18867-199-56

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.97](https://cos.googlesource.com/third_party/kernel/+/a87b591aba20e05799cce15bd37bcaeb7adc682e ) | v27.5.1 | v2.0.6 | [See List](https://storage.googleapis.com/cos-tools/18867.199.56/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded sys-apps/file to v5.46-r3.

### Security

Fixed CVE-2025-38351 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811774 -> 811788

---
## 2025-09-02

### cos-beta-125-19216-0-33

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.41](https://cos.googlesource.com/third_party/kernel/+/63514cac0bb36911759fd907b87c654e5fed76d7 ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19216.0.33/lakitu/gpu_driver_versions.textproto) |

### Feature

Added iRDMA support in the Linux kernel.

### Feature

Enabled dynamic vlan configuration for non-primary NICs.

### Fixed

Added support for the Lustre 2.14.0\_p216 drivers.

### Fixed

Upgraded sys-apps/file to v5.46-r3.

### Fixed

Upgraded sys-apps/hwdata to v0.398.

### Security

Fixed CVE-2025-6052 in dev-libs/glib.

### Security

Fixed KCTF-aba0c94 in the Linux kernel.

### Security

Fixed KCTF-62708b9 in the Linux kernel.

### Security

Fixed KCTF-6db015f in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811541 -> 811504

### cos-117-18613-339-52

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.97](https://cos.googlesource.com/third_party/kernel/+/8336c891d963e19a50f4bd8fc085852b3153ec4d ) | v24.0.9 | v1.7.28 | [See List](https://storage.googleapis.com/cos-tools/18613.339.52/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded sys-apps/hwdata to v0.398.

### Fixed

Upgraded sys-apps/file to v5.46-r3.

### Security

Fixed CVE-2025-6052 in dev-libs/glib.

### Security

Fixed KCTF-aba0c94 in the Linux kernel.

### Security

Fixed KCTF-62708b9 in the Linux kernel.

### Security

Fixed KCTF-6db015f in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811728 -> 811812

### cos-121-18867-199-52

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.97](https://cos.googlesource.com/third_party/kernel/+/e6bcea4bc13acfe8bb9c88cc70784179495c68da ) | v27.5.1 | v2.0.6 | [See List](https://storage.googleapis.com/cos-tools/18867.199.52/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded sys-apps/hwdata to v0.398.

### Security

Fixed CVE-2025-6052 in dev-libs/glib.

### Security

Fixed KCTF-aba0c94 in the Linux kernel.

### Security

Fixed KCTF-62708b9 in the Linux kernel.

### Security

Fixed KCTF-6db015f in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811817 -> 811774

### cos-113-18244-448-36

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.144](https://cos.googlesource.com/third_party/kernel/+/f3d65b53d35602dba107732c8ff74246ec37c54c ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.448.36/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded sys-apps/file to v5.46-r3.

### Fixed

Upgraded sys-apps/hwdata to v0.398.

### Security

Fixed KCTF-62708b9 in the Linux kernel.

### Security

Fixed KCTF-aba0c94 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812035 -> 812049

### cos-109-17800-570-40

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.143](https://cos.googlesource.com/third_party/kernel/+/7ee6ea59a506ec4129b6bd62e046f8d180705344 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/17800.570.40/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed KCTF-62708b9 in the Linux kernel.

### Security

Fixed KCTF-aba0c94 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812214 -> 812262

---
## 2025-08-25

### cos-beta-125-19216-0-24

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.41](https://cos.googlesource.com/third_party/kernel/+/02d39c3c0c9c42945d7d727b09fd66a344ac6fb8 ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19216.0.24/lakitu/gpu_driver_versions.textproto) |

### Changed

Added kernel support for bare-metal on the NVIDIA Grace platform.

### Feature

Added TDX RTMR support.

### Feature

Removed the cloud-final.service dependency on multi-user.target which could delay cloud-init user-data scripts indefinitely when long-running startup scripts are used.

### Feature

Disabled DNSSEC by default for COS TPU VMs.

### Feature

Added IPv6 support for machines using the IDPF driver.

### Feature

Enabled the google-guest-agent's network management functionality.

### Feature

Added ConnectX-8 RDMA support.

### Fixed

Installed app-misc/c\_rehash.

### Fixed

Fixed an issue where cpusets cgroups did not work with
cgroup v1 enabled.

### Security

Fixed KCTF-abad3d0 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811484 -> 811541

### cos-121-18867-199-43

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.97](https://cos.googlesource.com/third_party/kernel/+/deeeb8e797576b7e1e58e75b8b6d20d26d3ea7ab ) | v27.5.1 | v2.0.6 | [See List](https://storage.googleapis.com/cos-tools/18867.199.43/lakitu/gpu_driver_versions.textproto) |

### Feature

Disabled DNSSEC by default for COS TPU VMs.

### Feature

Added IPv6 support for machines using the IDPF driver.

### Fixed

Added support for the Lustre 2.14.0\_p216 drivers.

### Security

Fixed KCTF-abad3d0 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811736 -> 811817

### cos-117-18613-339-44

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.97](https://cos.googlesource.com/third_party/kernel/+/dbb5daa347de068ce303416670bb9f859074ea88 ) | v24.0.9 | v1.7.28 | [See List](https://storage.googleapis.com/cos-tools/18613.339.44/lakitu/gpu_driver_versions.textproto) |

### Feature

Disabled DNSSEC by default for COS TPU VMs.

### Feature

Added IPv6 support for machines using the IDPF driver.

### Fixed

Added support for the Lustre 2.14.0\_p216 drivers.

### Security

Fixed KCTF-abad3d0 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811771 -> 811728

### cos-dev-129-19251-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.42](https://cos.googlesource.com/third_party/kernel/+/bb106cd2966ddeca447529bc878f7ec95ed4e9c2 ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19251.0.0/lakitu/gpu_driver_versions.textproto) |

### Fixed

Added support for the Lustre 2.14.0\_p216 drivers.

### Security

Fixed KCTF-abad3d0 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811494 -> 811419

### cos-113-18244-448-33

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.144](https://cos.googlesource.com/third_party/kernel/+/be0696379db5a3b49f401e243d019e6df00a0504 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.448.33/lakitu/gpu_driver_versions.textproto) |

### Feature

Disabled DNSSEC by default for COS TPU VMs.

### Security

Fixed KCTF-abad3d0 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812040 -> 812035

### cos-109-17800-570-37

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.143](https://cos.googlesource.com/third_party/kernel/+/69a4dc1bdd77106e675905e62d935738f80567d2 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/17800.570.37/lakitu/gpu_driver_versions.textproto) |

### Feature

Disabled DNSSEC by default for COS TPU VMs.

### Security

Fixed KCTF-abad3d0 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812258 -> 812214

---
## 2025-08-18

### cos-beta-125-19216-0-12

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.41](https://cos.googlesource.com/third_party/kernel/+/cb97b1d56434861bfcd63c64497d0b8580f58508 ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19216.0.12/lakitu/gpu_driver_versions.textproto) |

### Changed

Updated containerd to v2.1.3.

### Changed

Updated the NVIDIA GPU driver policy for New Feature Branch (NFB) drivers. The LATEST tag has been updated to point to the stable 570.133.20 Production Branch. The 575.57.08 NFB driver remains available for development and testing but must now be selected by its specific version number.Removed 575.57.08 NFB driver support for NVIDIA\_GB200 machine.

### Changed

Upgraded nvidia-container-toolkit to v1.17.8. This fixes CVE-2025-23266.

### Changed

Updated cos-gpu-installer to v2.5.5.

### Changed

Upgraded the Linux kernel to version 6.12.

### Changed

Upgrade dpdk-kmods to 9b182be2ee4b.

### Changed

Added support for 7th generation TPU devices.

### Changed

Patched a null ptr exception bug in NVIDIA 570.124.06 OSS driver.

### Changed

iptables-restore.service to start after ipset.service.

### Changed

Fixed an issue that resulted in missing grub boot measurements in some machine configurations.

### Changed

Updated Python to v3.11.

### Changed

Upgraded app-containers/docker to v27.5.1, Upgraded app-containers/docker-test to v27.5.1, Upgraded app-containers/docker-cli to v27.5.1.

### Changed

Updated the default tag of the GPU driver supporting the NVIDIA H200 GPU device to 570.86.15.

### Changed

Upgrade cloud-init to v24.4.1.

### Feature

Backported support for AMD SEV-SNP SVSM vTPM driver and
configfs-tsm addition for extended attestation protocol.

### Feature

Added ARM support for the Lustre v2.14.0 drivers.

### Feature

Added NVIDIA 570.133.20 vGPU driver.

### Feature

Added support for Nvidia driver version 575.57.08. Added support for NVIDIA\_RTX\_PRO\_6000 devices.

### Feature

Supported NVIDIA MFT Tools on COS.

### Feature

Injected IMEX channel char device for GB200 GPUs.

### Feature

Fixed an issue in containerd that potentially breaks metric collection.

### Feature

Fixed an issue in containerd that prevented some v2 shims from shutting down properly.

### Feature

Added support for NVIDIA GB200 GPU with 570.124.06 GPU driver. This driver version has been assigned the latest, default, and R570 tags for this GPU type.

### Feature

Add support for iRDMA devices.

### Feature

Updated cos-gpu-installer to v2.4.8: Add the -skip-nvidia-smi flag to disable the execution of nvidia-smi verification during gpu driver installation.

### Feature

Applied Intel patches to add iRDMA support in the Linux kernel.

### Fixed

Removed an artifact registry ping that would delay multi-user.target indefinitely for machines with no external IP address.

### Fixed

Reverted a containerd change which reduced the default soft file descriptor limit for processes in containers to 1024.

### Fixed

Upgraded app-admin/google-guest-configs to v20250718.00.

### Fixed

Added support for the Lustre 2.14.0\_p212 drivers.

### Fixed

Fixed docker MTU mismatch.

### Fixed

Increased kdump memory reservation.

### Fixed

Fixed issue where modinfo could not display module signatures.

### Fixed

Upgraded app-admin/google-guest-agent to v20250418.00.

### Fixed

Upgraded sys-apps/makedumpfile to v1.7.7.

### Fixed

Modified toolbox to use unified cgroup hierarchy mode instead of hybrid mode when possible.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.3.

### Fixed

Fixed EINTR error in app-container/cni-plugins.

### Fixed

Upgraded sys-auth/pambase to v20250228.

### Fixed

Disabled martian logging for ConnectX-7 network cards. These cards only communicate locally, but martian logging during communications with the host can lead to a race condition which causes GID table construction to sometimes fail.

### Fixed

Upgraded app-containers/runc to v1.2.5, Upgraded app-containers/runc-test to v1.2.5.

### Fixed

Upgraded app-admin/node-problem-detector to v0.8.20.

### Fixed

Upgraded app-admin/fluent-bit to v3.2.5.

### Fixed

Upgraded chromeos-base/google-breakpad to v2025.07.23.214511-r244.

### Fixed

Upgraded chromeos-base/minijail to v18-r168.

### Fixed

Upgraded dev-libs/openssl to 3.5.1.

### Fixed

Upgraded dev-lang/go to v1.23.11.

### Fixed

Upgraded chromeos-base/shill-client to v0.0.1-r4879.

### Fixed

Upgraded chromeos-base/chromeos-common-script to v0.0.1-r667.

### Fixed

Upgraded chromeos-base/session\_manager-client to v0.0.1-r2830.

### Fixed

Upgraded chromeos-base/power\_manager-client to v0.0.1-r2969.

### Fixed

Upgraded chromeos-base/debugd-client to v0.0.1-r2734.

### Fixed

Upgraded sys-apps/rootdev to v0.0.1-r51.

### Fixed

Upgraded sys-apps/dbus to v1.16.2-r197.

### Fixed

Upgraded app-benchmarks/microbenchmarks to v0.0.1-r20.

### Fixed

Upgraded chromeos-base/update\_engine-client to v0.0.1-r2480.

### Fixed

Updated dev-python/requests to v2.32.4.

### Fixed

Upgraded net-misc/openssh to 10.0\_p1.

### Fixed

Upgraded dev-db/sqlite to v3.50.3.

### Fixed

Upgraded virtual/logger to v0-r2.

### Fixed

Upgraded sys-apps/pv to v1.9.34.

### Fixed

Upgraded app-admin/sudo to v1.9.17\_p2.

### Fixed

Upgraded sys-process/lsof to v4.99.5.

### Fixed

Updated app-misc/jq to v1.8.1.

### Fixed

Upgraded sys-apps/less to v679.

### Fixed

Upgraded sys-process/procps to v4.0.5-r2.

### Fixed

Upgraded sys-libs/libcap to v2.76.

### Fixed

Upgraded sys-apps/ethtool to version 6.11.

### Fixed

Upgraded app-arch/gzip to v1.14.

### Fixed

Upgraded net-dns/libidn2 to v2.3.8.

### Fixed

Upgraded sys-apps/grep to v3.12.

### Fixed

Upgraded sys-apps/diffutils to v3.11-r2.

### Fixed

Upgraded net-nds/rpcbind to v1.2.7.

### Fixed

Upgraded net-misc/rsync to v3.4.1.

### Fixed

Upgraded dev-libs/nss to v3.110.

### Fixed

Upgraded sys-libs/libseccomp to v2.6.0-r2.

### Fixed

Upgraded dev-libs/expat to v2.7.1.

### Fixed

Upgraded app-arch/unzip to v6.0\_p29.

### Fixed

Upgraded sys-apps/acl to v2.3.2-r2.

### Fixed

Updated dev-python/s3transfer to v0.11.4.

### Fixed

Updated dev-python/botocore to v1.37.9.

### Fixed

Updated dev-python/python-dateutil to v2.9.0.

### Fixed

Upgraded sys-apps/which to v2.23.

### Fixed

Upgraded dev-libs/double-conversion to v3.3.1.

### Fixed

Upgraded net-misc/socat to v1.8.0.3.

### Fixed

Upgraded sys-apps/hwdata to v0.391.

### Fixed

Upgraded sysram to version 6.12-0.

### Security

Added support for Nvidia driver version 535.261.03. This fixes CVE-2025-23286 and CVE-2025-23279.

### Security

Added support for Nvidia driver version 570.172.08. This fixes CVE-2025-23279.

### Security

Upgraded net-misc/netplan to v1.1.2. This fixes
CVE-2022-4968.

### Security

Fixed CVE-2024-6174 and CVE-2024-11584 in cloud-init.

### Security

Fixed CVE-2025-47273 in dev-python/setuptools.

### Security

Updated systemd to v254.26. This resolves CVE-2025-4598.

### Security

Updated apparmor to v3.1.6. This fixes CVE-2016-1585.

### Security

Update NVIDIA GPU drivers to v535.247.01 for default/ R535
and v570.133.20 for latest/R570. This resolves CVE‑2025‑23244.

### Security

Fixed CVE-2025-8058 in glibc.

### Security

Upgraded dev-libs/glib to 2.82.5. This resolves
CVE-2024-52533.

### Security

Patched openssl to fix CVE-2023-50782 affecting
dev-python/crytography.

### Security

Updated dev-go/net in policy manager to v0.39.0. This fixes CVE-2025-22870.

### Security

Upgraded dev-go/crypto to v0.35.0. This fixes CVE-2025-22869.

### Security

Updated dev-go/oauth2 to v0.27.0. Fixes CVE-2025-22868.

### Security

Fixed CVE-2024-13176 in dev-libs/openssl.

### Security

Fixed CVE-2025-0395 in sys-libs/glibc.

### Security

Fixed CVE-2024-9287 in dev-lang/python.

### Security

Fixed CVE-2025-0840 in binutils.

### Security

Upgraded sys-libs/binutils-libs to version 2.45. This fixes CVE-2025-8224,CVE-2025-8225 and CVE-2025-1153.

### Security

Upgraded dev-vcs/git to version 2.49.1. This fixes CVE-2025-48385, CVE-2025-27613, CVE-2025-27614, CVE-2025-48384, CVE-2025-46835.

### Security

Fixed CVE-2024-26130 in dev-python/cryptography.

### Security

Updated app-editors/nano to v8.5. This resolves
CVE-2024-5742.

### Security

Upgraded vim, vim-core to
version 9.1.1500. This fixes CVE-2025-26603, CVE-2025-27423,
CVE-2025-29768, CVE-2025-1215, CVE-2025-24014, CVE-2025-22134.

### Security

Upgrade libarchive to v3.8.1. This fixes CVE-2025-5914.

### Security

Upgraded elfutils to v0.193. This fixes CVE-2025-1365, CVE-2025-1371, CVE-2025-1372, and CVE-2025-1377.

### Security

Fixed CVE-2024-23337 in app-misc/jq.

### Security

Upgraded net-misc/curl to v8.12.1. This fixes CVE-2025-0167.

### Security

Fixed CVE-2025-46836 in sys-apps/net-tools

### Security

Fixed CVE-20250-3198 in sys-libs/bintuils-libs.

### Security

Fix CVE-2025-32414, CVE-2025-32415 in dev-libs/libxml2.

### Security

Fixed CVE-2025-32728 in net-misc/openssh.

### Security

Fixed CVE-2024-53427 in app-misc/jq.

### Security

Fixed CVE-2025-31498 in net-dns/c-ares.

### Security

Fixed CVE-2024-48615 in app-arch/libarchive.

### Security

Upgraded net-misc/wget to v1.25.0. This fixes CVE-2024-10524.

### Security

Upgraded dev-libs/libxml2 to v1.12.10. Fixes CVE-2025-27113.

### Changed

Runtime sysctl changes:

* Added: kernel.apparmor\_restrict\_unprivileged\_unconfined: 0
* Added: kernel.core\_file\_note\_size\_limit: 4194304
* Added: kernel.core\_sort\_vma: 0
* Added: net.ipv4.fib\_multipath\_hash\_seed: 0
* Added: net.ipv4.tcp\_pingpong\_thresh: 1
* Added: net.ipv6.conf.all.ra\_honor\_pio\_life: 0
* Added: net.ipv6.conf.all.ra\_honor\_pio\_pflag: 0
* Added: net.ipv6.conf.all.regen\_min\_advance: 2
* Added: net.ipv6.conf.default.ra\_honor\_pio\_life: 0
* Added: net.ipv6.conf.default.ra\_honor\_pio\_pflag: 0
* Added: net.ipv6.conf.default.regen\_min\_advance: 2
* Added: net.ipv6.conf.docker0.ra\_honor\_pio\_life: 0
* Added: net.ipv6.conf.docker0.ra\_honor\_pio\_pflag: 0
* Added: net.ipv6.conf.docker0.regen\_min\_advance: 2
* Added: net.ipv6.conf.eth0.ra\_honor\_pio\_life: 0
* Added: net.ipv6.conf.eth0.ra\_honor\_pio\_pflag: 0
* Added: net.ipv6.conf.eth0.regen\_min\_advance: 2
* Added: net.ipv6.conf.lo.ra\_honor\_pio\_life: 0
* Added: net.ipv6.conf.lo.ra\_honor\_pio\_pflag: 0
* Added: net.ipv6.conf.lo.regen\_min\_advance: 2
* Added: vm.enable\_soft\_offline: 1
* Changed: fs.epoll.max\_user\_watches: 1809007 -> 1808517
* Changed: fs.fanotify.max\_user\_marks: 67544 -> 68412
* Changed: fs.file-max: 811774 -> 811484
* Changed: fs.inotify.max\_user\_watches: 63425 -> 64189
* Changed: kernel.threads-max: 63487 -> 63178
* Changed: net.ipv4.tcp\_mem: 94041 125391 188082 -> 94017 125357 188034
* Changed: net.ipv4.udp\_mem: 188085 250783 376170 -> 188034 250715 376068
* Changed: user.max\_cgroup\_namespaces: 31743 -> 31589
* Changed: user.max\_fanotify\_marks: 67544 -> 68412
* Changed: user.max\_inotify\_watches: 63425 -> 64189
* Changed: user.max\_ipc\_namespaces: 31743 -> 31589
* Changed: user.max\_mnt\_namespaces: 31743 -> 31589
* Changed: user.max\_net\_namespaces: 31743 -> 31589
* Changed: user.max\_pid\_namespaces: 31743 -> 31589
* Changed: user.max\_time\_namespaces: 31743 -> 31589
* Changed: user.max\_user\_namespaces: 31743 -> 31589
* Changed: user.max\_uts\_namespaces: 31743 -> 31589
* Changed: vm.lowmem\_reserve\_ratio: 256 256 32 0 0 -> 256 256 32 0
* Deleted: kernel.sched\_child\_runs\_first: 0

### Feature

Enabled the Btrfs kernel module.

### cos-dev-129-19246-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.41](https://cos.googlesource.com/third_party/kernel/+/ef55a40bd2b3af2acd1197d83f203f892d717819 ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19246.0.0/lakitu/gpu_driver_versions.textproto) |

### Feature

Backported support for AMD SEV-SNP SVSM vTPM driver and
configfs-tsm addition for extended attestation protocol.

### Feature

Enabled the google-guest-agent's network management functionality.

### Feature

Added ConnectX-8 RDMA support.

### Fixed

Upgraded app-admin/google-guest-configs to v20250807.00.

### Fixed

Upgraded chromeos-base/chromeos-common-script to v0.0.1-r668.

### Fixed

Upgraded dev-lang/go to v1.23.12.

### Fixed

Upgraded dev-db/sqlite to v3.50.4.

### Fixed

Upgraded net-nds/rpcbind to v1.2.8.

### Fixed

Upgraded sys-apps/gentoo-functions to v1.7.4.

### Security

Upgraded sys-libs/binutils-libs to version 2.45. This fixes CVE-2025-8224,CVE-2025-8225 and CVE-2025-1153.

### Security

Fixed KCTF-01d3c84 in the Linux kernel.

### cos-113-18244-448-29

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.144](https://cos.googlesource.com/third_party/kernel/+/4a14d0356f04e4dc9ad84328ced11962da997611 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.448.29/lakitu/gpu_driver_versions.textproto) |

### Feature

Added NVIDIA GPU driver's R580 branch. Updated the LATEST GPU driver label to version 580.65.06.

### Security

Upgraded sys-libs/binutils-libs to version 2.45. This fixes CVE-2025-8224,CVE-2025-8225 and CVE-2025-1153.

### Security

Fixed KCTF-01d3c84 in the Linux kernel.

### Security

Fixed CVE-2025-38499 in the linux kernel.

### Feature

Added NVIDIA GPU driver's R580 branch. Updated the LATEST GPU driver label to version 580.65.06.

### Security

Upgraded sys-libs/binutils-libs to version 2.45. This fixes CVE-2025-8224,CVE-2025-8225 and CVE-2025-1153.

### Security

Fixed KCTF-01d3c84 in the Linux kernel.

### Security

Fixed CVE-2025-38499 in the linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812031 -> 812040

### cos-109-17800-570-33

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.143](https://cos.googlesource.com/third_party/kernel/+/32eebab8d4fc97eb69fe095c4737e578f395ea56 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/17800.570.33/lakitu/gpu_driver_versions.textproto) |

### Feature

Added NVIDIA GPU driver's R580 branch. Updated the LATEST GPU driver label to version 580.65.06.

### Security

Upgraded sys-libs/binutils-libs to version 2.45. This fixes CVE-2025-8224,CVE-2025-8225 and CVE-2025-1153.

### Security

Fixed KCTF-01d3c84 in the Linux kernel.

### Security

Fixed CVE-2025-38499 in the Linux kernel.

### Feature

Added NVIDIA GPU driver's R580 branch. Updated the LATEST GPU driver label to version 580.65.06.

### Security

Upgraded sys-libs/binutils-libs to version 2.45. This fixes CVE-2025-8224,CVE-2025-8225 and CVE-2025-1153.

### Security

Fixed KCTF-01d3c84 in the Linux kernel.

### Security

Fixed CVE-2025-38499 in the linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812266 -> 812258

### cos-121-18867-199-38

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.97](https://cos.googlesource.com/third_party/kernel/+/503b48dcd05d72cc3993836ba04c998694445289 ) | v27.5.1 | v2.0.6 | [See List](https://storage.googleapis.com/cos-tools/18867.199.38/lakitu/gpu_driver_versions.textproto) |

### Security

Upgraded sys-libs/binutils-libs to version 2.45. This fixes CVE-2025-8224,CVE-2025-8225 and CVE-2025-1153.

### Security

Fixed KCTF-01d3c84 in the Linux kernel.

### Security

Upgraded sys-libs/binutils-libs to version 2.45. This fixes CVE-2025-8224,CVE-2025-8225 and CVE-2025-1153.

### Security

Fixed KCTF-01d3c84 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811774 -> 811736

### cos-117-18613-339-39

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.97](https://cos.googlesource.com/third_party/kernel/+/4388aee252f712d6c58566a5e41a11c7e938827e ) | v24.0.9 | v1.7.28 | [See List](https://storage.googleapis.com/cos-tools/18613.339.39/lakitu/gpu_driver_versions.textproto) |

### Security

Upgraded sys-libs/binutils-libs to version 2.45. This fixes CVE-2025-8224,CVE-2025-8225 and CVE-2025-1153.

### Security

Fixed KCTF-01d3c84 in the Linux kernel.

### Security

Upgraded sys-libs/binutils-libs to version 2.45. This fixes CVE-2025-8224,CVE-2025-8225 and CVE-2025-1153.

### Security

Fixed KCTF-01d3c84 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811830 -> 811771

---
## 2025-08-14

### cos-121-18867-199-34

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.97](https://cos.googlesource.com/third_party/kernel/+/bfd3481379d56d24f2ab0fa617f940470828d303 ) | v27.5.1 | v2.0.6 | [See List](https://storage.googleapis.com/cos-tools/18867.199.34/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-38499 in the linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811817 -> 811774

### cos-117-18613-339-36

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.97](https://cos.googlesource.com/third_party/kernel/+/466a913740c9a1e7249f9f8efda9f3c9b32367b2 ) | v24.0.9 | v1.7.28 | [See List](https://storage.googleapis.com/cos-tools/18613.339.36/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed CVE-2025-38499 in the linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811765 -> 811830

---
## 2025-08-12

### cos-121-18867-199-28

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.97](https://cos.googlesource.com/third_party/kernel/+/0eae577cf6b3f6844e1328ed3d4643f7f44dfc19 ) | v27.5.1 | v2.0.6 | [See List](https://storage.googleapis.com/cos-tools/18867.199.28/lakitu/gpu_driver_versions.textproto) |

### Feature

Added NVIDIA GPU driver's R580 branch. Updated the LATEST GPU driver label to version 580.65.06.

### Feature

Removed the cloud-final.service dependency on multi-user.target which could delay cloud-init user-data scripts indefinitely when long-running startup scripts are used.

### Fixed

Updated app-admin/node-problem-detector to 0.8.21.

### Fixed

Updated app-containers/cni-plugins to 1.7.1.

### Fixed

Updated containerd to v2.0.6.

### Fixed

Removed an artifact registry ping that would delay multi-user.target indefinitely for machines with no external IP address.

### Fixed

Reverted a containerd change which reduced the default soft file descriptor limit for processes in containers to 1024.

### Fixed

LTS Refresh from main-R121 to release-R121

### Fixed

kubernetes 1.32.4-gke.200

### Fixed

Upgraded app-admin/google-guest-configs to v20250516.00.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.3.

### Fixed

LTS Refresh from main-R121 to release-R121

### Fixed

Upgraded dev-lang/go to v1.23.9.

### Fixed

Upgraded sys-apps/pv to v1.9.34.

### Fixed

Updated dev-python/requests to v2.32.4.

### Fixed

Upgraded virtual/logger to v0-r2.

### Fixed

LTS Refresh from main-R121 to release-R121

### Fixed

Upgraded sys-libs/libcap to v2.76.

### Fixed

Upgraded sys-process/procps to v4.0.5-r2.

### Fixed

Upgraded dev-db/sqlite to v3.50.1.

### Fixed

Upgraded sys-libs/libseccomp to v2.6.0-r2.

### Fixed

Upgraded app-arch/unzip to v6.0\_p29.

### Fixed

Upgraded dev-libs/expat to v2.7.1.

### Fixed

Upgraded net-nds/rpcbind to v1.2.7.

### Fixed

Upgraded app-arch/gzip to v1.14.

### Fixed

Fixed an issue where the cpuidle driver selected for some
machine types would cause inflated reports of high CPU usage.

### Fixed

LTS Refresh from main-R121-cos-6.6 to release-R121-cos-6.6

### Security

Added support for Nvidia driver version 535.261.03. This fixes CVE-2025-23286 and CVE-2025-23279.

### Security

Added support for Nvidia driver version 570.172.08. This fixes CVE-2025-23279.

### Security

Upgraded net-misc/netplan to 1.1.2. This fixes
CVE-2022-4968.

### Security

Fixed CVE-2025-8058 in glibc.

### Security

Upgraded dev-libs/glib to 2.82.5. This resolves
CVE-2024-52533.

### Security

Upgraded urllib3 to version 1.26.18. This fixes CVE-2021-33503, CVE-2023-43804, and CVE-2023-45803.

### Security

Upgraded dev-vcs/git to version 2.49.1. This fixes CVE-2025-48385, CVE-2025-27613, CVE-2025-27614, CVE-2025-48384, CVE-2025-46835.

### Security

Upgraded sqlite to v3.50.2. This resolves CVE-2025-6965.

### Security

Fixed KCTF-bfebdb8 in the kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811826 -> 811817

### cos-dev-129-19226-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.41](https://cos.googlesource.com/third_party/kernel/+/0c333f6a7b49b4a001ab23fca27c39d4f694ebcd ) | v27.5.1 | v2.1.3 | [See List](https://storage.googleapis.com/cos-tools/19226.0.0/lakitu/gpu_driver_versions.textproto) |

### Changed

Updated containerd to v2.1.3.

### Feature

Added NVIDIA GPU driver's R580 branch. Updated the LATEST GPU driver label to version 580.65.06.

### Feature

Removed the cloud-final.service dependency on multi-user.target which could delay cloud-init user-data scripts indefinitely when long-running startup scripts are used.

### Feature

Enabled hardware optimized SHA256 algorithms for x86 machines with SSSE3 and AVX/AVX2 instructions and ARM64 machines with SHA-NI and ARMv8 Crypto Extensions.

### Fixed

Updated app-admin/node-problem-detector to 0.8.21.

### Fixed

Updated app-containers/cni-plugins to 1.7.1.

### Fixed

Removed an artifact registry ping that would delay multi-user.target indefinitely for machines with no external IP address.

### Fixed

Reverted a containerd change which reduced the default soft file descriptor limit for processes in containers to 1024.

### Fixed

Upgraded app-admin/google-guest-configs to v20250718.00.

### Fixed

Upgraded chromeos-base/google-breakpad to v2025.07.23.214511-r244.

### Fixed

Upgraded chromeos-base/minijail to v18-r168.

### Fixed

Upgraded dev-libs/openssl to 3.5.1.

### Fixed

Upgraded dev-lang/go to v1.23.11.

### Fixed

Upgraded chromeos-base/shill-client to v0.0.1-r4879.

### Fixed

Updated dev-python/requests to v2.32.4.

### Fixed

Upgraded net-misc/openssh to 10.0\_p1.

### Fixed

Upgraded dev-db/sqlite to v3.50.3.

### Fixed

Upgraded virtual/logger to v0-r2.

### Fixed

Upgraded sys-apps/pv to v1.9.34.

### Fixed

Upgraded app-admin/sudo to v1.9.17\_p2.

### Fixed

Upgraded sys-process/lsof to v4.99.5.

### Fixed

Reverted a containerd change which reduced the default soft file descriptor limit for processes in containers to 1024.

### Fixed

Fixed an issue where the cpuidle driver selected for some
machine types would cause inflated reports of high CPU usage.

### Security

Added support for Nvidia driver version 535.261.03. This fixes CVE-2025-23286 and CVE-2025-23279.

### Security

Added support for Nvidia driver version 570.172.08. This fixes CVE-2025-23279.

### Security

Upgraded net-misc/netplan to 1.1.2. This fixes
CVE-2022-4968.

### Security

Fixed CVE-2025-8058 in glibc.

### Security

Upgraded dev-libs/glib to 2.82.5. This resolves
CVE-2024-52533.

### Security

Upgraded urllib3 to version 1.26.18. This fixes CVE-2021-33503, CVE-2023-43804, and CVE-2023-45803.

### Security

Upgraded dev-vcs/git to version 2.49.1. This fixes CVE-2025-48385, CVE-2025-27613, CVE-2025-27614, CVE-2025-48384, CVE-2025-46835.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811510 -> 811531

### Feature

Enabled the Btrfs kernel module.

### cos-117-18613-339-32

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.97](https://cos.googlesource.com/third_party/kernel/+/e7e2af87d8c4a74a002a0fe2313d4ce03aab53a2 ) | v24.0.9 | v1.7.28 | [See List](https://storage.googleapis.com/cos-tools/18613.339.32/lakitu/gpu_driver_versions.textproto) |

### Feature

Added NVIDIA GPU driver's R580 branch. Updated the LATEST GPU driver label to version 580.65.06.

### Fixed

Updated app-admin/node-problem-detector to 0.8.21.

### Fixed

Updated containerd to v1.7.28.

### Fixed

Updated dev-python/requests to v2.32.4.

### Fixed

Upgraded virtual/logger to v0-r2.

### Fixed

Fixed an issue where the cpuidle driver selected for some
machine types would cause inflated reports of high CPU usage.

### Security

Added support for Nvidia driver version 535.261.03. This fixes CVE-2025-23286 and CVE-2025-23279.

### Security

Added support for Nvidia driver version 570.172.08. This fixes CVE-2025-23279.

### Security

Upgraded net-misc/netplan to 1.1.2. This fixes
CVE-2022-4968.

### Security

Fixed CVE-2024-11584 in cloud-init.

### Security

Fixed CVE-2024-6174 in cloud-init.

### Security

Fixed CVE-2025-8058 in glibc.

### Security

Patched openssl to fix CVE-2023-50782 affecting
dev-python/crytography.

### Security

Upgraded dev-libs/glib to 2.82.5. This resolves
CVE-2024-52533.

### Security

Upgraded urllib3 to version 1.26.18. This fixes CVE-2021-33503, CVE-2023-43804, and CVE-2023-45803.

### Security

Upgraded dev-vcs/git to version 2.49.1. This fixes CVE-2025-48385, CVE-2025-27613, CVE-2025-27614, CVE-2025-48384, CVE-2025-46835.

### Security

Fixed KCTF-bfebdb8 in the kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811775 -> 811765

### cos-109-17800-570-26

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.143](https://cos.googlesource.com/third_party/kernel/+/81651b50f5aebbcc9a6cd461d69c2acaf246cbdc ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/17800.570.26/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded virtual/logger to v0-r2.

### Fixed

Updated dev-python/requests to v2.32.4.

### Fixed

Upgraded sys-process/lsof to v4.99.5.

### Security

Added support for Nvidia driver version 535.261.03. This fixes CVE-2025-23286 and CVE-2025-23279.

### Security

Added support for Nvidia driver version 570.172.08. This fixes CVE-2025-23279.

### Security

Upgraded net-misc/netplan to 1.1.2. This fixes
CVE-2022-4968.

### Security

Fixed CVE-2024-11584 in cloud-init.

### Security

Fixed CVE-2024-6174 in cloud-init.

### Security

Fixed CVE-2024-52533 in dev-libs/glib.

### Security

Patched openssl to fix CVE-2023-50782 affecting
dev-python/crytography.

### Security

Fixed CVE-2025-8058 in glibc.

### Security

Upgraded urllib3 to version 1.26.18. This fixes CVE-2021-33503, CVE-2023-43804, and CVE-2023-45803.

### Security

Upgraded dev-vcs/git to version 2.49.1. This fixes CVE-2025-48385, CVE-2025-27613, CVE-2025-27614, CVE-2025-48384, CVE-2025-46835.

### Security

Fixed KCTF-bfebdb8 in the kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812262 -> 812266

### cos-113-18244-448-22

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.144](https://cos.googlesource.com/third_party/kernel/+/e127a59f9a0efe8569de3ebdd6f9149a89b5a076 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.448.22/lakitu/gpu_driver_versions.textproto) |

### Fixed

Updated dev-python/requests to v2.32.4.

### Fixed

Upgraded virtual/logger to v0-r2.

### Fixed

Upgraded sys-process/lsof to v4.99.5.

### Security

Added support for Nvidia driver version 535.261.03. This fixes CVE-2025-23286 and CVE-2025-23279.

### Security

Added support for Nvidia driver version 570.172.08. This fixes CVE-2025-23279.

### Security

Upgraded net-misc/netplan to 1.1.2. This fixes
CVE-2022-4968.

### Security

Fixed CVE-2024-11584 in cloud-init.

### Security

Fixed CVE-2024-6174 in cloud-init.

### Security

Fixed CVE-2024-52533 in dev-libs/glib.

### Security

Fixed CVE-2025-8058 in glibc.

### Security

Upgraded urllib3 to version 1.26.18. This fixes CVE-2021-33503, CVE-2023-43804, and CVE-2023-45803.

### Security

Upgraded dev-vcs/git to version 2.49.1. This fixes CVE-2025-48385, CVE-2025-27613, CVE-2025-27614, CVE-2025-48384, CVE-2025-46835.

### Security

Fixed KCTF-bfebdb8 in the kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812027 -> 812031

---
## 2025-08-06

### cos-121-18867-199-19

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.97](https://cos.googlesource.com/third_party/kernel/+/18df8a39e6aba5e6b90c546050f17ccbe17296ef ) | v27.5.1 | v2.0.4 | [See List](https://storage.googleapis.com/cos-tools/18867.199.19/lakitu/gpu_driver_versions.textproto) |

### Announcement

This is an LTS Refresh release.

### Fixed

Removed an artifact registry ping that would delay multi-user.target indefinitely for machines with no external IP address.

### Fixed

Reverted a containerd change which reduced the default soft file descriptor limit for processes in containers to 1024.

### Fixed

Upgraded kubernetes to v1.32.4-gke.200.

### Fixed

Upgraded app-admin/google-guest-configs to v20250516.00.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.3.

### Fixed

Upgraded dev-lang/go to v1.23.9.

### Fixed

Updated dev-python/requests to v2.32.4.

### Fixed

Upgraded virtual/logger to v0-r2.

### Fixed

Upgraded sys-libs/libcap to v2.76.

### Fixed

Upgraded sys-process/procps to v4.0.5-r2.

### Fixed

Upgraded dev-db/sqlite to v3.50.1.

### Fixed

Upgraded sys-libs/libseccomp to v2.6.0-r2.

### Fixed

Upgraded app-arch/unzip to v6.0\_p29.

### Fixed

Upgraded dev-libs/expat to v2.7.1.

### Fixed

Upgraded net-nds/rpcbind to v1.2.7.

### Fixed

Upgraded app-arch/gzip to v1.14.

### Fixed

Fixed an issue where the cpuidle driver selected for some
machine types would cause inflated reports of high CPU usage.

### Security

Added support for Nvidia driver version 535.261.03. This fixes CVE-2025-23286 and CVE-2025-23279.

### Security

Added support for Nvidia driver version 570.172.08. This fixes CVE-2025-23279.

### Security

Upgraded net-misc/netplan to 1.1.2. This fixes
CVE-2022-4968.

### Security

Upgraded dev-libs/glib to 2.82.5. This resolves
CVE-2024-52533.

### Security

Upgraded dev-vcs/git to version 2.49.1. This fixes CVE-2025-48385, CVE-2025-27613, CVE-2025-27614, CVE-2025-48384, CVE-2025-46835.

### Security

Upgraded sqlite to v3.50.2. This resolves CVE-2025-6965.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811826 -> 811817

### cos-117-18613-339-26

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.97](https://cos.googlesource.com/third_party/kernel/+/63cd753c2414d04f689ed02a0630d569b6acf634 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18613.339.26/lakitu/gpu_driver_versions.textproto) |

### Fixed

Fixed an issue where the cpuidle driver selected for some
machine types would cause inflated reports of high CPU usage.

### Fixed

Updated dev-python/requests to v2.32.4.

### Fixed

Upgraded virtual/logger to v0-r2.

### Security

Added support for Nvidia driver version 535.261.03. This fixes CVE-2025-23286 and CVE-2025-23279.

### Security

Added support for Nvidia driver version 570.172.08. This fixes CVE-2025-23279.

### Security

Upgraded net-misc/netplan to 1.1.2. This fixes
CVE-2022-4968.

### Security

Fixed CVE-2024-11584 in cloud-init.

### Security

Fixed CVE-2024-6174 in cloud-init.

### Security

Patched openssl to fix CVE-2023-50782 affecting
dev-python/cryptography.

### Security

Upgraded dev-libs/glib to 2.82.5. This resolves
CVE-2024-52533.

### Security

Upgraded dev-vcs/git to version 2.49.1. This fixes CVE-2025-48385, CVE-2025-27613, CVE-2025-27614, CVE-2025-48384, CVE-2025-46835.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811775 -> 811788

### cos-113-18244-448-20

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.144](https://cos.googlesource.com/third_party/kernel/+/b1a3d1b003be6fec7ba7dea5a6b70bf397c567aa ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.448.20/lakitu/gpu_driver_versions.textproto) |

### Fixed

Updated dev-python/requests to v2.32.4.

### Fixed

Upgraded virtual/logger to v0-r2.

### Fixed

Upgraded sys-process/lsof to v4.99.5.

### Security

Added support for Nvidia driver version 535.261.03. This fixes CVE-2025-23286 and CVE-2025-23279.

### Security

Added support for Nvidia driver version 570.172.08. This fixes CVE-2025-23279.

### Security

Upgraded net-misc/netplan to 1.1.2. This fixes
CVE-2022-4968.

### Security

Fixed CVE-2024-11584 in cloud-init.

### Security

Fixed CVE-2024-6174 in cloud-init.

### Security

Fixed CVE-2024-52533 in dev-libs/glib.

### Security

Upgraded dev-vcs/git to version 2.49.1. This fixes CVE-2025-48385, CVE-2025-27613, CVE-2025-27614, CVE-2025-48384, CVE-2025-46835.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812027 -> 812046

### cos-109-17800-570-23

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.143](https://cos.googlesource.com/third_party/kernel/+/66208798dd21d4ee2d28f8ea8b9b3a2df63e3f42 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/17800.570.23/lakitu/gpu_driver_versions.textproto) |

### Fixed

Updated dev-python/requests to v2.32.4.

### Fixed

Upgraded sys-process/lsof to v4.99.5.

### Security

Added support for Nvidia driver version 535.261.03. This fixes CVE-2025-23286 and CVE-2025-23279.

### Security

Added support for Nvidia driver version 570.172.08. This fixes CVE-2025-23279.

### Security

Upgraded net-misc/netplan to 1.1.2. This fixes
CVE-2022-4968.

### Security

Fixed CVE-2024-11584 in cloud-init.

### Security

Fixed CVE-2024-6174 in cloud-init.

### Security

Patched openssl to fix CVE-2023-50782 affecting
dev-python/cryptography.

### Security

Upgraded dev-vcs/git to version 2.49.1. This fixes CVE-2025-48385, CVE-2025-27613, CVE-2025-27614, CVE-2025-48384, CVE-2025-46835.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812262 -> 812283

---
## 2025-07-30

### cos-dev-125-19175-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.37](https://cos.googlesource.com/third_party/kernel/+/dfb6569157e957816a33d329705284d2ef5a390e ) | v27.5.1 | v2.0.4 | [See List](https://storage.googleapis.com/cos-tools/19175.0.0/lakitu/gpu_driver_versions.textproto) |

### Fixed

Updated app-misc/jq to v1.8.1.

### Fixed

The NFS access cache is no longer cleared on login by default. To use the old behavior, load the NFS module with the `nfs_fasc=1` module parameter.

### Security

Patched openssl to fix CVE-2023-50782 affecting
dev-python/crytography.

### Security

Upgraded sqlite to v3.50.2. This resolves CVE-2025-6965.

### Security

Fixed CVE-2024-26130 in dev-python/cryptography.

### Security

Fixed KCTF-5e28d5a in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811539 -> 811510

---
## 2025-07-28

### cos-117-18613-339-11

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.97](https://cos.googlesource.com/third_party/kernel/+/28b7c5a22b76c6b3f6ee318b28af04c6270cdd0c ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18613.339.11/lakitu/gpu_driver_versions.textproto) |

### Announcement

This is an [LTS Refresh release](https://cloud.google.com/container-optimized-os/docs/concepts/versioning#lts_refresh_releases).

### Fixed

Upgraded app-admin/google-guest-configs to v20250516.00.

### Fixed

Upgraded app-containers/cni-plugins to v1.7.1.

### Fixed

Upgraded dev-lang/go to v1.23.9.

### Fixed

Upgraded sys-process/lsof to v4.99.5.

### Fixed

Updated app-misc/jq to v1.8.1.

### Fixed

Upgraded dev-db/sqlite to v3.50.1.

### Fixed

Upgraded sys-libs/libcap to v2.76.

### Fixed

Upgraded net-fs/cifs-utils to v7.4.

### Fixed

Upgraded sys-process/procps to v4.0.5-r2.

### Fixed

Upgraded app-arch/gzip to v1.14.

### Fixed

Fixed a kernel bug which caused some NVME disk IO errors to be ignored, potentially resulting in dropped writes.

### Fixed

The NFS access cache is no longer cleared on login by default. To use the old behavior, load the NFS module with the `nfs_fasc=1` module parameter.

### Security

Fixed CVE-2024-26130 in dev-python/cryptography.

### Security

Upgraded sqlite to v3.50.2. This resolves CVE-2025-6965.

### Fixed

Upgraded sys-libs/talloc to v2.4.3.

### Security

Fixed KCTF-5e28d5a in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811820 -> 811775

### cos-113-18244-448-6

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.144](https://cos.googlesource.com/third_party/kernel/+/b1a3d1b003be6fec7ba7dea5a6b70bf397c567aa ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.448.6/lakitu/gpu_driver_versions.textproto) |

### Announcement

This is an [LTS Refresh release](https://cloud.google.com/container-optimized-os/docs/concepts/versioning#lts_refresh_releases).

### Fixed

Upgraded app-admin/google-guest-configs to v20250501.00.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.3.

### Fixed

Updated app-misc/jq to v1.8.1.

### Fixed

Upgraded sys-libs/libcap to v2.76.

### Fixed

Upgraded net-fs/cifs-utils to v7.4.

### Fixed

Upgraded sys-process/procps to v4.0.5-r2.

### Fixed

Upgraded dev-db/sqlite to v3.50.1.

### Fixed

Upgraded app-arch/gzip to v1.14.

### Security

Fixed KCTF-5e28d5a in the Linux kernel.

### Security

Patched openssl to fix CVE-2023-50782 affecting
dev-python/crytography.

### Security

Upgraded sqlite to v3.50.2. This resolves CVE-2025-6965.

### Security

Fixed CVE-2024-26130 in dev-python/cryptography.

### Fixed

Upgraded sys-libs/talloc to v2.4.3.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811983 -> 812027

### cos-121-18867-90-106

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.93](https://cos.googlesource.com/third_party/kernel/+/386b92953069741a6a583dd4abce71d299fafa55 ) | v27.5.1 | v2.0.4 | [See List](https://storage.googleapis.com/cos-tools/18867.90.106/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded sys-process/lsof to v4.99.5.

### Fixed

Updated app-misc/jq to v1.8.1.

### Fixed

Fixed a kernel bug which caused some NVME disk IO errors to be ignored, potentially resulting in dropped writes.

### Fixed

The NFS access cache is no longer cleared on login by default. To use the old behavior, load the NFS module with the `nfs_fasc=1` module parameter.

### Security

Patched openssl to fix CVE-2023-50782 affecting
dev-python/crytography.

### Security

Fixed CVE-2024-26130 in dev-python/cryptography.

### Security

Fixed KCTF-5e28d5a in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811784 -> 811826

### cos-109-17800-570-8

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.143](https://cos.googlesource.com/third_party/kernel/+/66208798dd21d4ee2d28f8ea8b9b3a2df63e3f42 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/17800.570.8/lakitu/gpu_driver_versions.textproto) |

### Security

Fixed KCTF-5e28d5a in the Linux kernel.

### Security

Upgraded sqlite to v3.50.2. This resolves CVE-2025-6965.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812234 -> 812262

---
## 2025-07-24

### cos-dev-125-19165-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.12.37](https://cos.googlesource.com/third_party/kernel/+/0ce36d1d9a8a3cab6816b03d67f80f64e582deb7 ) | v27.5.1 | v2.0.4 | [See List](https://storage.googleapis.com/cos-tools/19165.0.0/lakitu/gpu_driver_versions.textproto) |

### Changed

Updated the NVIDIA GPU driver policy for New Feature Branch (NFB) drivers. The LATEST tag has been updated to point to the stable 570.133.20 Production Branch. The 575.57.08 NFB driver remains available for development and testing but must now be selected by its specific version number.Removed 575.57.08 NFB driver support for NVIDIA\_GB200 machine.

### Changed

Upgraded nvidia-container-toolkit to v1.17.8. This fixes CVE-2025-23266.

### Changed

Updated cos-gpu-installer to v2.5.5.

### Changed

Updated the Linux kernel to v6.12.37.

### Feature

Added ARM support for the Lustre 2.14.0 drivers.

### Feature

Remove support for the v2.14.0\_p184 and v2.14.0\_p198 Lustre client drivers.

### Fixed

Upgraded app-admin/google-guest-configs to v20250627.00.

### Fixed

Upgraded chromeos-base/shill-client to v0.0.1-r4875.

### Fixed

Upgraded chromeos-base/google-breakpad to v2025.07.01.161305-r243.

### Fixed

Upgraded uhaul to version 6.12-0.

### Fixed

Upgraded sysram to version 6.12-0.

### Fixed

Fixed an issue where some workloads could cause a full
system hang when running close to their memory limit.

### Security

Fixed CVE-2024-6174 and CVE-2024-11584 in cloud-init.

### Security

Updated app-editors/nano to v8.5. This resolves
CVE-2024-5742.

### Security

Upgraded vim, vim-core to
version 9.1.1500. This fixes CVE-2025-26603, CVE-2025-27423,
CVE-2025-29768, CVE-2025-1215, CVE-2025-24014, CVE-2025-22134.

### Security

Upgraded app-admin/sudo to v1.9.17\_p1. This resolves
CVE-2025-32462 and CVE-2025-32463.

### Changed

Runtime sysctl changes:

* Added: kernel.apparmor\_restrict\_unprivileged\_unconfined: 0
* Added: kernel.core\_file\_note\_size\_limit: 4194304
* Added: kernel.core\_sort\_vma: 0
* Added: net.ipv4.fib\_multipath\_hash\_seed: 0
* Added: net.ipv4.tcp\_pingpong\_thresh: 1
* Added: net.ipv6.conf.all.ra\_honor\_pio\_life: 0
* Added: net.ipv6.conf.all.ra\_honor\_pio\_pflag: 0
* Added: net.ipv6.conf.all.regen\_min\_advance: 2
* Added: net.ipv6.conf.default.ra\_honor\_pio\_life: 0
* Added: net.ipv6.conf.default.ra\_honor\_pio\_pflag: 0
* Added: net.ipv6.conf.default.regen\_min\_advance: 2
* Added: net.ipv6.conf.docker0.ra\_honor\_pio\_life: 0
* Added: net.ipv6.conf.docker0.ra\_honor\_pio\_pflag: 0
* Added: net.ipv6.conf.docker0.regen\_min\_advance: 2
* Added: net.ipv6.conf.eth0.ra\_honor\_pio\_life: 0
* Added: net.ipv6.conf.eth0.ra\_honor\_pio\_pflag: 0
* Added: net.ipv6.conf.eth0.regen\_min\_advance: 2
* Added: net.ipv6.conf.lo.ra\_honor\_pio\_life: 0
* Added: net.ipv6.conf.lo.ra\_honor\_pio\_pflag: 0
* Added: net.ipv6.conf.lo.regen\_min\_advance: 2
* Added: vm.enable\_soft\_offline: 1
* Changed: fs.epoll.max\_user\_watches: 1809007 -> 1808517
* Changed: fs.fanotify.max\_user\_marks: 67544 -> 68412
* Changed: fs.file-max: 811755 -> 811539
* Changed: fs.inotify.max\_user\_watches: 63425 -> 64189
* Changed: kernel.threads-max: 63487 -> 63178
* Changed: net.ipv4.tcp\_mem: 94041 125391 188082 -> 94017 125357 188034
* Changed: net.ipv4.udp\_mem: 188085 250783 376170 -> 188034 250715 376068
* Changed: user.max\_cgroup\_namespaces: 31743 -> 31589
* Changed: user.max\_fanotify\_marks: 67544 -> 68412
* Changed: user.max\_inotify\_watches: 63425 -> 64189
* Changed: user.max\_ipc\_namespaces: 31743 -> 31589
* Changed: user.max\_mnt\_namespaces: 31743 -> 31589
* Changed: user.max\_net\_namespaces: 31743 -> 31589
* Changed: user.max\_pid\_namespaces: 31743 -> 31589
* Changed: user.max\_time\_namespaces: 31743 -> 31589
* Changed: user.max\_user\_namespaces: 31743 -> 31589
* Changed: user.max\_uts\_namespaces: 31743 -> 31589
* Changed: vm.lowmem\_reserve\_ratio: 256 256 32 0 0 -> 256 256 32 0
* Deleted: kernel.sched\_child\_runs\_first: 0

---
## 2025-07-21

### cos-109-17800-570-5

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.143](https://cos.googlesource.com/third_party/kernel/+/934359bdc0f1081eed66a6db8dba3ea7c2948d3c ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/17800.570.5/lakitu/gpu_driver_versions.textproto) |

### Announcement

This is an [LTS Refresh release](https://cloud.google.com/container-optimized-os/docs/concepts/versioning#lts_refresh_releases).

### Changed

Updated the NVIDIA GPU driver policy for New Feature Branch (NFB) drivers. The LATEST tag has been updated to point to the stable 570.133.20 Production Branch. The 575.57.08 NFB driver remains available for development and testing but must now be selected by its specific version number.

### Fixed

Upgraded app-admin/google-guest-configs to v20250516.00.

### Fixed

Upgraded app-containers/docker-credential-helpers to v0.9.3.

### Fixed

Updated app-misc/jq to v1.8.1.

### Fixed

Upgraded net-fs/cifs-utils to v7.4.

### Fixed

Upgraded sys-libs/libcap to v2.76.

### Fixed

Upgraded dev-db/sqlite to v3.50.1.

### Fixed

Upgraded app-arch/unzip to v6.0\_p29.

### Fixed

Upgraded app-arch/gzip to v1.14.

### Fixed

Fixed an issue where some workloads could cause a full
system hang when running close to their memory limit.

### Fixed

Upgraded sys-libs/talloc to v2.4.3.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812258 -> 812234

### Security

Fixed KCTF-103406b in the Linux kernel

### cos-121-18867-90-97

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.93](https://cos.googlesource.com/third_party/kernel/+/24fc21afff6a88ece2f6e5e3163e54e15fb554b5 ) | v27.5.1 | v2.0.4 | [See List](https://storage.googleapis.com/cos-tools/18867.90.97/lakitu/gpu_driver_versions.textproto) |

### Changed

Updated the NVIDIA GPU driver policy for New Feature Branch (NFB) drivers. The LATEST tag has been updated to point to the stable 570.133.20 Production Branch. The 575.57.08 NFB driver remains available for development and testing but must now be selected by its specific version number. Removed 575.57.08 NFB driver support for NVIDIA\_GB200 machine.

### Feature

Added ARM support for the Lustre 2.14.0 drivers.

### Fixed

Fixed an issue where some workloads could cause a full
system hang when running close to their memory limit.

### Security

Fixed CVE-2024-6174 and CVE-2024-11584 in cloud-init.

### Security

Fixed KCTF-103406b in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811807 -> 811784

### cos-117-18613-263-75

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.93](https://cos.googlesource.com/third_party/kernel/+/00c059b5e633ba65a380fed13ae9d1d3503be953 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18613.263.75/lakitu/gpu_driver_versions.textproto) |

### Changed

Updated the NVIDIA GPU driver policy for New Feature Branch (NFB) drivers. The LATEST tag has been updated to point to the stable 570.133.20 Production Branch. The 575.57.08 NFB driver remains available for development and testing but must now be selected by its specific version number. Removed 575.57.08 NFB driver support for NVIDIA\_GB200 machine.

### Feature

Added ARM support for the Lustre 2.14.0 drivers.

### Fixed

Fixed an issue where some workloads could cause a full
system hang when running close to their memory limit.

### Security

Fixed KCTF-103406b in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811784 -> 811820

### cos-113-18244-382-65

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.141](https://cos.googlesource.com/third_party/kernel/+/9fee4f41d85c4575865445d7411310b7f9959ab4 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.382.65/lakitu/gpu_driver_versions.textproto) |

### Changed

Updated the NVIDIA GPU driver policy for New Feature Branch (NFB) drivers. The LATEST tag has been updated to point to the stable 570.133.20 Production Branch. The 575.57.08 NFB driver remains available for development and testing but must now be selected by its specific version number.

### Fixed

Fixed an issue where some workloads could cause a full
system hang when running close to their memory limit.

### Security

Fixed KCTF-103406b in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812031 -> 811983

---
## 2025-07-14

### cos-117-18613-263-66

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.93](https://cos.googlesource.com/third_party/kernel/+/12c0014075ea8438afd8396c473a3895a9c9dc5a ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18613.263.66/lakitu/gpu_driver_versions.textproto) |

### Changed

Upgraded nvidia-container-toolkit to v1.17.8.

### Fixed

Updated google-guest-agent to v20250701.01.

### Security

Updated app-editors/nano to v8.5. This resolves
CVE-2024-5742.

### Security

Upgraded vim, vim-core to
version 9.1.1500. This fixes CVE-2025-26603, CVE-2025-27423,
CVE-2025-29768, CVE-2025-1215, CVE-2025-24014, CVE-2025-22134.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811799 -> 811784

### cos-109-17800-519-47

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.141](https://cos.googlesource.com/third_party/kernel/+/80aa802c8b1dacdfd244bb9931499a2fa4fcd118 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/17800.519.47/lakitu/gpu_driver_versions.textproto) |

### Changed

Upgraded nvidia-container-toolkit to v1.17.8.

### Fixed

Upgraded sys-apps/less to v679.

### Security

Updated app-editors/nano to v8.5. This resolves
CVE-2024-5742.

### Security

Upgraded vim, vim-core to
version 9.1.1500. This fixes CVE-2025-26603, CVE-2025-27423,
CVE-2025-29768, CVE-2025-1215, CVE-2025-24014, CVE-2025-22134.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812201 -> 812258

### cos-121-18867-90-85

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.93](https://cos.googlesource.com/third_party/kernel/+/25875e54e8fcc5831f6572e7bd367a70ef85b37c ) | v27.5.1 | v2.0.4 | [See List](https://storage.googleapis.com/cos-tools/18867.90.85/lakitu/gpu_driver_versions.textproto) |

### Changed

Upgraded nvidia-container-toolkit to v1.17.8.

### Fixed

Updated google-guest-agent to v20250701.01.

### Security

Updated app-editors/nano to v8.5. This resolves
CVE-2024-5742.

### Security

Upgraded vim, vim-core to
version 9.1.1500. This fixes CVE-2025-26603, CVE-2025-27423,
CVE-2025-29768, CVE-2025-1215, CVE-2025-24014, CVE-2025-22134.

### cos-113-18244-382-60

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.141](https://cos.googlesource.com/third_party/kernel/+/436274a3803b4d919d23b19b266c7e95ccdb4e09 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.382.60/lakitu/gpu_driver_versions.textproto) |

### Changed

Upgraded nvidia-container-toolkit to v1.17.8.

### Fixed

Upgraded sys-apps/less to v679.

### Security

Updated app-editors/nano to v8.5. This resolves
CVE-2024-5742.

### Security

Upgraded vim, vim-core to
version 9.1.1500. This fixes CVE-2025-26603, CVE-2025-27423,
CVE-2025-29768, CVE-2025-1215, CVE-2025-24014, CVE-2025-22134.

---
## 2025-07-07

### cos-121-18867-90-77

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.93](https://cos.googlesource.com/third_party/kernel/+/25875e54e8fcc5831f6572e7bd367a70ef85b37c ) | v27.5.1 | v2.0.4 | [See List](https://storage.googleapis.com/cos-tools/18867.90.77/lakitu/gpu_driver_versions.textproto) |

### Security

Upgraded app-admin/sudo to v1.9.17\_p1. This resolves
CVE-2025-32462 and CVE-2025-32463.

### cos-117-18613-263-58

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.93](https://cos.googlesource.com/third_party/kernel/+/12c0014075ea8438afd8396c473a3895a9c9dc5a ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18613.263.58/lakitu/gpu_driver_versions.textproto) |

### Security

Upgraded app-admin/sudo to v1.9.17\_p1. This resolves
CVE-2025-32462 and CVE-2025-32463.

### cos-113-18244-382-54

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.141](https://cos.googlesource.com/third_party/kernel/+/436274a3803b4d919d23b19b266c7e95ccdb4e09 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.382.54/lakitu/gpu_driver_versions.textproto) |

### Security

Upgraded app-admin/sudo to v1.9.17\_p1. This resolves
CVE-2025-32462 and CVE-2025-32463.

### cos-109-17800-519-41

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.141](https://cos.googlesource.com/third_party/kernel/+/80aa802c8b1dacdfd244bb9931499a2fa4fcd118 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/17800.519.41/lakitu/gpu_driver_versions.textproto) |

### Security

Upgraded app-admin/sudo to v1.9.17\_p1. This resolves
CVE-2025-32462 and CVE-2025-32463.

---
## 2025-06-30

### cos-dev-125-19126-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.94](https://cos.googlesource.com/third_party/kernel/+/ffa537805d6bb853cb6baacb2d70fb7fadba42e0 ) | v27.5.1 | v2.0.4 | [See List](https://storage.googleapis.com/cos-tools/19126.0.0/lakitu/gpu_driver_versions.textproto) |

### Changed

Updated nvidia-container-toolkit to v1.17.7.

### Changed

Upgraded sys-apps/ethtool to version 6.11.

### Fixed

Upgraded app-admin/google-guest-configs to v20250605.00.

### Fixed

Added support for the Lustre 2.14.0\_p212 drivers.

### Fixed

drop marvell-pcie-ep-octeon driver

### Fixed

Upgraded chromeos-base/shill-client to v0.0.1-r4872.

### Fixed

Upgraded chromeos-base/google-breakpad to v2025.06.12.121629-r242.

### Fixed

Upgraded chromeos-base/shill-client to v0.0.1-r4871.

### Fixed

Upgraded chromeos-base/chromeos-common-script to v0.0.1-r667.

### Fixed

Upgraded dev-lang/go to v1.23.10.

### Fixed

Upgraded app-admin/sudo to v1.9.17.

### Fixed

Upgraded sys-apps/less to v679.

### Fixed

Upgraded dev-db/sqlite to v3.50.1.

### Fixed

Upgraded sys-process/procps to v4.0.5-r2.

### Fixed

Upgraded sys-libs/libcap to v2.76.

### Security

Upgrade libarchive to version 3.8.1. This fixes CVE-2025-5914.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811773 -> 811755

### cos-117-18613-263-56

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.93](https://cos.googlesource.com/third_party/kernel/+/12c0014075ea8438afd8396c473a3895a9c9dc5a ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18613.263.56/lakitu/gpu_driver_versions.textproto) |

### Fixed

Added support for the Lustre 2.14.0\_p212 drivers.

### Fixed

Upgraded sys-apps/less to v679.

### Fixed

Upgraded dev-libs/libusb to v1.0.29.

### Security

Upgrade libarchive to version 3.8.1. This fixes CVE-2025-5914.

### Security

Upgraded elfutils to version 0.193. This fixes CVE-2025-1365, CVE-2025-1371, CVE-2025-1372, and CVE-2025-1377.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811785 -> 811719

### cos-121-18867-90-75

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.93](https://cos.googlesource.com/third_party/kernel/+/25875e54e8fcc5831f6572e7bd367a70ef85b37c ) | v27.5.1 | v2.0.4 | [See List](https://storage.googleapis.com/cos-tools/18867.90.75/lakitu/gpu_driver_versions.textproto) |

### Fixed

Added support for the Lustre 2.14.0\_p212 drivers.

### Fixed

Upgraded sys-apps/less to v679.

### Security

Upgrade libarchive to version 3.8.1. This fixes CVE-2025-5914.

### Security

Upgraded elfutils to version 0.193. This fixes CVE-2025-1365, CVE-2025-1371, CVE-2025-1372, and CVE-2025-1377.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811798 -> 811807

### cos-113-18244-382-53

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.141](https://cos.googlesource.com/third_party/kernel/+/436274a3803b4d919d23b19b266c7e95ccdb4e09 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.382.53/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded dev-libs/libusb to v1.0.29.

### Security

Upgrade libarchive to version 3.8.1. This fixes CVE-2025-5914.

### Security

Upgraded elfutils to version 0.193. This fixes CVE-2025-1365, CVE-2025-1371, CVE-2025-1372, and CVE-2025-1377.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812041 -> 812035

### cos-109-17800-519-40

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.141](https://cos.googlesource.com/third_party/kernel/+/80aa802c8b1dacdfd244bb9931499a2fa4fcd118 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/17800.519.40/lakitu/gpu_driver_versions.textproto) |

### Fixed

Upgraded dev-libs/libusb to v1.0.29.

### Security

Upgrade libarchive to version 3.8.1. This fixes CVE-2025-5914.

### Security

Upgraded elfutils to version 0.193. This fixes CVE-2025-1365, CVE-2025-1371, CVE-2025-1372, and CVE-2025-1377.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812288 -> 812258

---
## 2025-06-23

### Changed



### cos-125-19115-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.94](https://cos.googlesource.com/third_party/kernel/+/ffa537805d6bb853cb6baacb2d70fb7fadba42e0 ) | v27.5.1 | v2.0.4 | [See List](https://storage.googleapis.com/cos-tools/19115.0.0/csql-arm64-gcp/gpu_driver_versions.textproto) |

### Changed

Updated the Linux kernel to v6.6.94.

### Feature

Added NVIDIA 570.133.20 vGPU driver.

### Feature

Added a kernel patch to address bcache latency.

### Security

Upgraded elfutils to version 0.193. This fixes CVE-2025-1365, CVE-2025-1371, CVE-2025-1372, and CVE-2025-1377.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811736 -> 811773

### Changed



### cos-121-18867-90-67

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.93](https://cos.googlesource.com/third_party/kernel/+/25875e54e8fcc5831f6572e7bd367a70ef85b37c ) | v27.5.1 | v2.0.4 | [See List](https://storage.googleapis.com/cos-tools/18867.90.67/lakitu/gpu_driver_versions.textproto) |

### Security

Updated the Linux kernel to v6.6.93. This includes
mitigations for CVE-2024-28956, which may negatively impact the
performance of Intel machine types.

### Security

Fixed KCTF-d35acc1 in the Linux kernel.

### Feature

Added a kernel patch to address bcache latency.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811824 -> 811798

### Changed



### cos-117-18613-263-49

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.93](https://cos.googlesource.com/third_party/kernel/+/12c0014075ea8438afd8396c473a3895a9c9dc5a ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18613.263.49/lakitu/gpu_driver_versions.textproto) |

### Security

Updated the Linux kernel to v6.6.93. This includes
mitigations for CVE-2024-28956, which may negatively impact the
performance of Intel machine types.

### Security

Fixed KCTF-d35acc1 in the Linux kernel.

### Feature

Added a kernel patch to address bcache latency.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811766 -> 811785

### Changed



### cos-113-18244-382-49

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.141](https://cos.googlesource.com/third_party/kernel/+/436274a3803b4d919d23b19b266c7e95ccdb4e09 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.382.49/lakitu/gpu_driver_versions.textproto) |

### Security

Updated the Linux kernel to v6.1.141. This includes
mitigations for CVE-2024-28956, which may negatively impact the
performance of Intel machine types.

### Security

Fixed KCTF-d35acc1 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812035 -> 812041

### Changed



### cos-109-17800-519-36

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.141](https://cos.googlesource.com/third_party/kernel/+/80aa802c8b1dacdfd244bb9931499a2fa4fcd118 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/17800.519.36/lakitu/gpu_driver_versions.textproto) |

### Security

Updated the Linux kernel to v6.1.141. This includes
mitigations for CVE-2024-28956, which may negatively impact the
performance of Intel machine types.

### Security

Fixed KCTF-d35acc1 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812276 -> 812288

---
## 2025-06-18

### Changed



### cos-dev-125-19104-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.93](https://cos.googlesource.com/third_party/kernel/+/8f1ed7554eff45bf08c26fd7f15bc57a7ffac0b0 ) | v27.5.1 | v2.0.4 | [See List](https://storage.googleapis.com/cos-tools/19104.0.0/lakitu/gpu_driver_versions.textproto) |

### Changed

Upgraded dpdk-kmods to 9b182be2ee4b

### Changed

Updated the Linux kernel to v6.6.93.

### Security

Upgraded app-misc/jq to v1.8.0. This fixes CVE-2025-48060.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811779 -> 811736

### Changed



### cos-121-18867-90-62

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.87](https://cos.googlesource.com/third_party/kernel/+/2b6148ec22df8bd88c829407078577aecc9c764a ) | v27.5.1 | v2.0.4 | [See List](https://storage.googleapis.com/cos-tools/18867.90.62/lakitu/gpu_driver_versions.textproto) |

### Security

Upgraded app-misc/jq to v1.8.0. This fixes CVE-2025-48060.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811798 -> 811824

### Changed



### cos-117-18613-263-45

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.87](https://cos.googlesource.com/third_party/kernel/+/90daf444819d8b8478e6285bdafc25f1fa953e04 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18613.263.45/lakitu/gpu_driver_versions.textproto) |

### Security

Upgraded app-misc/jq to v1.8.0. This fixes CVE-2025-48060.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811775 -> 811766

### Changed



### cos-113-18244-382-47

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.134](https://cos.googlesource.com/third_party/kernel/+/cbd62176e17d3c4d02a624ad951c16f9e6c8d5a4 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.382.47/lakitu/gpu_driver_versions.textproto) |

### Security

Upgraded app-misc/jq to v1.8.0. This fixes CVE-2025-48060.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812031 -> 812035

### Changed



### cos-109-17800-519-32

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.135](https://cos.googlesource.com/third_party/kernel/+/269aea26c0f2e9675236f141e0a182b8c58e8e52 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/17800.519.32/lakitu/gpu_driver_versions.textproto) |

### Security

Upgraded app-misc/jq to v1.8.0. This fixes CVE-2025-48060.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812266 -> 812276

---
## 2025-06-17

### Changed



### cos-117-18613-263-42

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.87](https://cos.googlesource.com/third_party/kernel/+/90daf444819d8b8478e6285bdafc25f1fa953e04 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18613.263.42/lakitu/gpu_driver_versions.textproto) |

### Changed

Updated cos-gpu-installer to v2.5.3.

### Changed

Added support for the Lustre 2.14.0\_p198 drivers.

### Feature

Added support for Nvidia driver version 575.57.08.

### Feature

Fixed CVE-2024-41110 in Docker.

### Security

Fixed CVE-2025-47273 in dev-python/setuptools.

### Security

Updated systemd to v254.26. This resolves CVE-2025-4598.

### Security

Fixed CVE-2025-37800 in the Linux kernel.

### Security

Fixed CVE-2025-37800 in the Linux kernel.

### Security

Fixed CVE-2025-37803 in the Linux kernel.

### Security

Fixed KCTF-ac9fe7d in the kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811818 -> 811775

### Changed



### cos-121-18867-90-59

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.87](https://cos.googlesource.com/third_party/kernel/+/2b6148ec22df8bd88c829407078577aecc9c764a ) | v27.5.1 | v2.0.4 | [See List](https://storage.googleapis.com/cos-tools/18867.90.59/lakitu/gpu_driver_versions.textproto) |

### Changed

Updated cos-gpu-installer to v2.5.3.

### Changed

Added support for the Lustre 2.14.0\_p198 drivers.

### Feature

Added support for Nvidia driver version 575.57.08.

### Security

Fixed CVE-2025-47273 in dev-python/setuptools.

### Security

Updated systemd to v254.26. This resolves CVE-2025-4598.

### Security

Fixed CVE-2025-37800 in the Linux kernel.

### Security

Fixed CVE-2025-37803 in the Linux kernel.

### Security

Fixed KCTF-ac9fe7d in the kernel.

### Security

Fixed CVE-2024-43840 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811741 -> 811798

### Changed



### cos-113-18244-382-43

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.134](https://cos.googlesource.com/third_party/kernel/+/cbd62176e17d3c4d02a624ad951c16f9e6c8d5a4 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.382.43/lakitu/gpu_driver_versions.textproto) |

### Changed

Updated cos-gpu-installer to v2.5.3.

### Feature

Added support for Nvidia driver version 575.57.08.

### Feature

Fixed CVE-2024-41110 in Docker.

### Security

Fixed CVE-2025-47273 in dev-python/setuptools.

### Security

Updated systemd to v254.26. This resolves CVE-2025-4598.

### Security

Fixed KCTF-ac9fe7d in the kernel.

### Security

Fixed CVE-2024-26783 in the Linux kernel.

### Security

Fixed CVE-2024-36903 in the Linux kernel.

### Security

Fixed CVE-2024-43840 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812017 -> 812031

### Changed



### cos-109-17800-519-30

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.135](https://cos.googlesource.com/third_party/kernel/+/269aea26c0f2e9675236f141e0a182b8c58e8e52 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/17800.519.30/lakitu/gpu_driver_versions.textproto) |

### Changed

Updated cos-gpu-installer to v2.5.3.

### Feature

Added support for Nvidia driver version 575.57.08.

### Feature

Fixed CVE-2024-41110 in Docker.

### Security

Updated systemd to v253.33. This resolves CVE-2025-4598.

### Security

Fixed CVE-2025-47273 in dev-python/setuptools.

### Security

Fixed KCTF-ac9fe7d in the kernel.

### Security

Fixed CVE-2024-36927 in the Linux kernel.

### Security

Fixed CVE-2024-43840 in the Linux kernel.

### Security

Fixed CVE-2024-36903 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812283 -> 812266

### Changed



### cos-dev-125-19094-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.92](https://cos.googlesource.com/third_party/kernel/+/8ff56aa9d000fc42d1198f5e46504f60c75f29b2 ) | v27.5.1 | v2.0.4 | [See List](https://storage.googleapis.com/cos-tools/19094.0.0/lakitu/gpu_driver_versions.textproto) |

### Changed

Updated cos-gpu-installer to v2.5.3.

### Changed

Added support for the Lustre 2.14.0\_p198 drivers.

### Feature

Added support for Nvidia driver version 575.57.08.

### Fixed

Upgraded chromeos-base/shill-client to v0.0.1-r4869.

### Fixed

Upgraded dev-db/sqlite to v3.50.0.

### Security

Fixed CVE-2025-47273 in dev-python/setuptools.

### Security

Updated systemd to v254.26. This resolves CVE-2025-4598.

### Security

Fixed KCTF-ac9fe7d in the kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811798 -> 811779

---
## 2025-06-02

### Changed



### cos-dev-125-19071-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.92](https://cos.googlesource.com/third_party/kernel/+/1c5a7e09f4791a79a02ae7d83967cd3e13b12755 ) | v27.5.1 | v2.0.4 | [See List](https://storage.googleapis.com/cos-tools/19071.0.0/lakitu/gpu_driver_versions.textproto) |

### Changed

Upgraded google-guest-agent to 20250327.00. This included
new services like `google-guest-compat-manager.service` and
`google-guest-agent-manager.service` and new binaries like
`google_guest_compat_manager`, `gce_metadata_script_runner`,
`google_guest_agent_manager`, `ggactl_plugin_cleanup` and
`gce_compat_metadata_script_runner`.

### Changed

Updated the Linux kernel to v6.6.92.

### Feature

Supported NVIDIA MFT Tools.

### Feature

Injected IMEX channel char device for GB200 GPUs.

### Fixed

Updated cos-gpu-installer to v2.5.2: Added support for OTHER/NO\_GPU cases to enable GPU driver preloading on the ARM64 architecture and added support for IMEX Driver configuration installation for NVIDIA\_GB200 machine.

### Fixed

Upgraded app-admin/google-guest-configs to v20250516.00.

### Fixed

Fixed docker MTU mismatch.

### Fixed

Upgraded chromeos-base/chromeos-common-script to v0.0.1-r665.

### Fixed

Upgraded chromeos-base/google-breakpad to v2025.05.22.184901-r240.

### Fixed

Upgraded chromeos-base/session\_manager-client to v0.0.1-r2830.

### Fixed

Upgraded chromeos-base/power\_manager-client to v0.0.1-r2969.

### Fixed

Upgraded chromeos-base/shill-client to v0.0.1-r4866.

### Fixed

Upgraded chromeos-base/debugd-client to v0.0.1-r2734.

### Fixed

Upgraded sys-apps/rootdev to v0.0.1-r51.

### Fixed

Upgraded dev-lang/go to v1.23.9.

### Fixed

Upgraded sys-apps/dbus to v1.16.2-r197.

### Fixed

Upgraded sys-apps/less to v678.

### Fixed

Upgraded dev-db/sqlite to v3.49.2.

### Security

Fixed CVE-2024-23337 in app-misc/jq.

### Security

Upgraded net-misc/curl to version 8.12.1. This fixes CVE-2025-0167.

### Security

Fixed CVE-2025-46836 in sys-apps/net-tools

### Security

Fixed CVE-20250-3198 in sys-libs/bintuils-libs.

### Security

Fixed KCTF-3f98113 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811729 -> 811798
* Changed: net.ipv6.conf.docker0.mtu: 1500 -> 1460

### Changed



### cos-117-18613-263-24

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.87](https://cos.googlesource.com/third_party/kernel/+/d7d9a34e59a967bd31420a1a629853632fc7d3a0 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18613.263.24/lakitu/gpu_driver_versions.textproto) |

### Fixed

Updated cos-gpu-installer to v2.5.2: Added support for OTHER/NO\_GPU cases to enable GPU driver preloading on the ARM64 architecture and added support for IMEX Driver configuration installation for NVIDIA\_GB200 machine.

### Fixed

Upgraded sys-apps/less to v678.

### Security

Fixed CVE-2024-23337 in app-misc/jq.

### Security

Fixed CVE-2024-43840 in the Linux kernel.

### Security

Fixed KCTF-3f98113 in the Linux kernel.

### Security

Fixed KCTF-8478a72 in the Linux kernel.

### Changed



### cos-113-18244-382-29

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.134](https://cos.googlesource.com/third_party/kernel/+/e99d24367a9c6985bc9c997c6f3a053c2a7e2eff ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.382.29/lakitu/gpu_driver_versions.textproto) |

### Fixed

Updated cos-gpu-installer to v2.5.2: Added support for OTHER/NO\_GPU cases to enable GPU driver preloading on the ARM64 architecture and added support for IMEX Driver configuration installation for NVIDIA\_GB200 machine.

### Fixed

Upgraded sys-apps/less to v678.

### Security

Fixed CVE-2024-23337 in app-misc/jq.

### Security

Fixed CVE-2024-36927 in the Linux kernel.

### Security

Fixed KCTF-3f98113 in the Linux kernel.

### Security

Fixed KCTF-8478a72 in the Linux kernel.

### Changed



### cos-121-18867-90-38

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.87](https://cos.googlesource.com/third_party/kernel/+/7217e46094ce6bf030248161190afe8b3d8678e8 ) | v27.5.1 | v2.0.4 | [See List](https://storage.googleapis.com/cos-tools/18867.90.38/lakitu/gpu_driver_versions.textproto) |

### Fixed

Updated cos-gpu-installer to v2.5.2: Added support for OTHER/NO\_GPU cases to enable GPU driver preloading on the ARM64 architecture and added support for IMEX Driver configuration installation for NVIDIA\_GB200 machine.

### Fixed

Upgraded sys-apps/less to v678.

### Security

Fixed CVE-2024-23337 in app-misc/jq.

### Security

Fixed KCTF-3f98113 in the Linux kernel.

### Security

Fixed KCTF-8478a72 in the Linux kernel.

### Changed



### cos-109-17800-519-18

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.135](https://cos.googlesource.com/third_party/kernel/+/2e89dc9fc1cfcb0184104491d7f412eee640086b ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/17800.519.18/lakitu/gpu_driver_versions.textproto) |

### Fixed

Updated cos-gpu-installer to v2.5.2: Added support for OTHER/NO\_GPU cases to enable GPU driver preloading on the ARM64 architecture and added support for IMEX Driver configuration installation for NVIDIA\_GB200 machine.

### Fixed

Upgraded sys-apps/less to v678.

### Security

Fixed CVE-2024-26783 in the Linux kernel.

### Security

Fixed KCTF-3f98113 in the Linux kernel.

### Security

Fixed KCTF-8478a72 in the Linux kernel.

---
## 2025-05-27

### Changed



### cos-121-18867-90-32

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.87](https://cos.googlesource.com/third_party/kernel/+/b4264a6c074cc123d9f043b10a6e2653952fdae2 ) | v27.5.1 | v2.0.4 | [See List](https://storage.googleapis.com/cos-tools/18867.90.32/lakitu/gpu_driver_versions.textproto) |

### Feature

Support NVIDIA MFT Tools on COS.

### Feature

Inject IMEX channel char device for GB200 GPUs.

### Security

Fixed CVE-2025-46836 in sys-apps/net-tools.

### Security

Fixed CVE-20250-3198 in sys-libs/bintuils-libs.

### Security

Fixed KCTF-b3bf8f6 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811834 -> 811792

### Changed



### cos-117-18613-263-19

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.87](https://cos.googlesource.com/third_party/kernel/+/e736bf1d9149d0c78e366c270fb44502fca96e9f ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18613.263.19/lakitu/gpu_driver_versions.textproto) |

### Feature

Support NVIDIA MFT Tools on COS.

### Feature

Inject IMEX channel char device for GB200 GPUs.

### Security

Fixed CVE-2025-46836 in sys-apps/net-tools.

### Security

Fixed CVE-20250-3198 in sys-libs/bintuils-libs.

### Security

Fixed KCTF-b3bf8f6 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811793 -> 811830

### Changed



### cos-113-18244-382-22

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.134](https://cos.googlesource.com/third_party/kernel/+/418e1a7f94faec8f2e29f8e2202b06212ad9910b ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.382.22/lakitu/gpu_driver_versions.textproto) |

### Feature

Support NVIDIA MFT Tools on COS.

### Security

Fixed CVE-2025-46836 in sys-apps/net-tools.

### Security

Fixed CVE-20250-3198 in sys-libs/bintuils-libs.

### Security

Fixed KCTF-b3bf8f6 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812054 -> 812045

### Changed



### cos-109-17800-519-12

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.135](https://cos.googlesource.com/third_party/kernel/+/8f41e7ee6fe9b8eb00f95b8b56858a7594b466b7 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/17800.519.12/lakitu/gpu_driver_versions.textproto) |

### Feature

Support NVIDIA MFT Tools on COS.

### Security

Fixed CVE-2025-46836 in sys-apps/net-tools.

### Security

Fixed CVE-20250-3198 in sys-libs/bintuils-libs.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 812270 -> 812274

---
