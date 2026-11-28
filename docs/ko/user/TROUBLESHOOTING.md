# 문제 해결

## 시작할 때의 오류 메시지

MiniWin이 시작하지 못하면 막연한 "디스크 오류" 대신 무엇이 실패했는지를 코드와 이름으로 말합니다. 코드는 `MW-`로 시작하고 **B** = 부트 로더, **C** = 파티션 체인 로더, **K** = 커널입니다.
도움이 되면 BIOS 자체의 오류 코드(`AH=...`), 섹터 번호(`LBA=...`), BIOS 드라이브 번호(`DL=...`; `00`은 플로피, `80`은 첫 하드 디스크)도 함께 보입니다.
파란 화면(`MW-K...`)은 커널이 일부러 멈추고 이유를 알려 주는 것입니다.

| 보이는 것 | 쉬운 말로 | 해 볼 일 |
|---|---|---|
| `MW-B02 STAGE2_READ_FAILED` | 디스크의 맨 처음 섹터들을 읽지 못함 | 이미지가 첫 부팅 디스크(또는 플로피)로 붙어 있고 손상되지 않았는지 확인, `./build.sh`를 다시 실행 |
| `MW-B03 KERNEL_READ_FAILED ... LBA=...` | 그 섹터부터 커널을 읽지 못함 | 디스크가 이미지보다 짧음(잘린 복사본이나 잘못된 변환. 끝 근처의 `AH=04`는 "디스크 끝을 넘음"이라는 뜻) |
| `MW-B04 VBE_INFO_UNAVAILABLE` / `MW-B05 VBE_NO_640x480x32_MODE` | (가상) 그래픽 카드에 쓸 수 있는 VESA 모드가 없음 | 표준 VGA / VESA 어댑터를 쓰세요. 흔한 가상 머신에는 모두 있습니다 |
| `MW-C01`..`MW-C03` | 파티션 안에서 MiniWin을 시작하지 못함(활성 파티션 없음 / 읽을 수 없음 / 부팅 불가) | 설치를 다시 하거나 맞는 파티션을 활성으로 표시 |
| `MW-K01 NOT_ENOUGH_RAM` | 메모리가 너무 적음 | 기계에 64 MB를 주세요 |
| `MW-K02 VBE_PIXEL_FORMAT_UNSUPPORTED` | 그래픽 모드의 색 배치가 특이함 | 다른 그래픽 어댑터 설정을 써 보세요 |
| 파란 화면 `MW-K10 CPU_EXCEPTION_...` | 커널이 예상치 못한 CPU 예외를 만남 | 보이는 예외 이름, `EIP`, 레지스터를 적어서(사진도 됩니다) 알려 주세요: <https://github.com/SegFault777/MiniWin/issues> |
| `MW-B01 BIOS_LBA_UNSUPPORTED` | (옛 빌드만) 이미지를 플로피로 붙였음. 지금 빌드는 플로피에서도 시작합니다 | 최신 빌드로 올리세요 |

옛 메시지 *"MiniWin: DISK READ ERROR"*는 더 이상 없고 위의 코드로 바뀌었습니다.

## 아예 시작하지 않을 때(검은 화면, 재부팅 반복)

* 펌웨어가 **UEFI**일 가능성이 큽니다. MiniWin은 레거시 **BIOS**가 필요합니다(VMware: *Options > Advanced > Firmware type: BIOS*; VirtualBox: *Enable EFI*를 끄세요).
* 그 디스크가 **첫 부팅 장치**가 아닙니다.
* 플로피 이미지: `os-image-floppy.img`(1.44 MB)를 플로피로 쓰고 플로피에서 부팅하세요.

## 네트워크가 안 될 때

* 지원하는 카드를 쓰세요: 인텔 e1000 계열이나 리얼텍 RTL8139([FILES-AND-DISKS.md](FILES-AND-DISKS.md)). VMware의 *vmxnet3*와 *e1000e*, VirtualBox의 *PCnet*은 아직 지원하지 않습니다.
* 네트워크가 DHCP로 주소를 나눠 줘야 합니다(QEMU `-nic user`, VMware NAT, VirtualBox NAT은 그렇게 합니다).
* MiniShell의 `fetch`가 IP 주소 또는 *offline*을 보여 줍니다.

## 다 멀쩡한데 MiniFiles / `os-inst list`에 디스크가 없을 때

* USB 디스크는 지원하지 않습니다. USB 키보드, 마우스, 태블릿은 됩니다(xHCI/EHCI/OHCI). USB 허브 뒤의 장치는 보이지 않고 인텔 UHCI 컨트롤러도 안 됩니다.
* RAID 모드 컨트롤러 뒤의 SATA 디스크는 보이지 않습니다(AHCI만 지원).
* SCSI 디스크는 LSI Logic 컨트롤러에 있어야 합니다. 다른 SCSI 어댑터(BusLogic, VMware Paravirtual, virtio)는 지원하지 않습니다.

## 내 문서가 사라졌어요

문서는 **디스크 이미지 안에** 있습니다. 다시 빌드(`./build.sh`)하면 새 이미지가 만들어지고 `tools/install_all.sh`는 샘플 프로그램과 아이콘을 가리킨 이미지에 씁니다.
다시 빌드하기 전에 이미지 파일을 복사해 두세요.

## 느려요

MiniWin은 모든 것을 CPU로 그리고 절대 쉬지 않습니다. 하드웨어 가속이 없는 에뮬레이터(KVM 없는 QEMU)에서는 무거운 페이지와 큰 창이 더 느립니다. `fetch`가 잰 CPU 속도와 MiniWin 자신의 바쁜 비율을 보여 줍니다.

## 문제 신고

다음을 적어 주세요. 버전(`ver`는 명령이 아니지만 `fetch`가 첫 줄에 출력합니다), 무엇에서 돌렸는지(VMware, VirtualBox, QEMU, 실제 PC), 오류가 났다면 정확한 오류 이름과 숫자, 그리고 — 가능하면 — 직렬 포트 기록
(VMware: 파일로 쓰는 직렬 포트를 추가; VirtualBox: *Serial Ports > COM1 > Raw File*; QEMU: `-serial file:serial.log`). MiniWin이 시작할 때 찾은 모든 것이 `[BOOT]`, `[PCI]`, `[AHCI]`, `[NVMe]`, `[FDC]`, … 로 시작하는 줄로 거기에 적힙니다.
