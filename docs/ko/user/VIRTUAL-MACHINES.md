# VMware, VirtualBox와 다른 가상 머신에서 MiniWin 돌리기

MiniWin은 **QEMU**에서 개발하고 시험합니다. 아래 VMware와 VirtualBox에 관한 내용은 모두 그쪽의 공개된 하드웨어 설명과 QEMU가 흉내 내는 *같은 장치 모델*을 돌려 본 것에서 나왔으며,
개발자가 VMware Workstation/Player나 VirtualBox에서 실제로 돌려 본 것은 **아닙니다**. 여기 적힌 것이 보이는 것과 다르면, 고치는 데 필요한 것은 부팅 오류 이름과 숫자입니다
([BOOT-PROCESS.md](../../en/dev/BOOT-PROCESS.md)의 "Error codes", 영어).

## 부팅이 되느냐를 정하는 세 가지

1. **UEFI가 아니라 레거시 BIOS.** MiniWin은 부트 섹터에서 BIOS INT 13h 호출로 올라옵니다. UEFI로 설정된 가상 머신(VirtualBox: "Enable EFI"에 표시; VMware: Options > Advanced >
   Firmware type = UEFI, 윈도우 11 같은 일부 새 게스트 종류의 기본값)은 부팅 가능한 디스크를 찾지 못합니다. **BIOS / Legacy**를 고르세요.
2. **이미지를 하드 디스크(권장) 또는 플로피로 붙이세요.** 하드 디스크로는 `os-image.img`(원시 1440 KB 디스크)를 아래처럼 변환해서 씁니다. **플로피**로는(VMware: Floppy > "Use a floppy image file";
   VirtualBox: 이미지를 넣은 플로피 컨트롤러) `build/os-image-floppy.img`를 쓰고 플로피에서 부팅하세요. 같은 이미지를 1.44 MB로 채운 것이며, 로더가 CHS로 읽고 커널은 플로피 드라이버로 그 위에서
   돕니다(alpha-7 이후. 그전에는 이것이 `MW-B01 BIOS_LBA_UNSUPPORTED (BIOS AH=01 DL=00)` 오류였습니다). CD/DVD는 아닙니다. 하드 디스크용 변환:
   * VMware: `qemu-img convert -f raw -O vmdk os-image.img MiniWin.vmdk` 후 기존 가상 디스크로 추가.
   * VirtualBox: `VBoxManage convertfromraw os-image.img MiniWin.vdi --format VDI` 후 컨트롤러에 붙이기.
3. **RAM 약 16 MB 이상**(커널은 약 9.2 MB 미만이면 `MW-K01 NOT_ENOUGH_RAM`으로 거부하고, 64 MB면 넉넉함)과 **640x480 32비트 VESA 모드**를 주는 화면(모든 화면이 줍니다).

## 어떤 가상 하드웨어가 되나

| 무엇 | 됨 | 안 됨 |
|---|---|---|
| 디스크 컨트롤러 | **플로피(1.44 MB, 부팅 플로피)**, IDE, **SATA(AHCI)**(VirtualBox 기본, VMware "SATA"), **LSI Logic / LSI Logic SAS**(VMware SCSI 기본, VirtualBox "LsiLogic"), **NVMe**(VMware 17+, VirtualBox 6.1+) | BusLogic, VMware Paravirtual SCSI, virtio-blk/virtio-scsi, USB 저장 장치 |
| USB 컨트롤러 | **xHCI**(VMware "USB 3.x", VirtualBox "USB 3.0"), **EHCI**("USB 2.0"), **OHCI**(VirtualBox "USB 1.1")와 하이퍼바이저가 내놓는 키보드, 마우스(휠 포함), "USB 태블릿" | 인텔 UHCI(VMware "USB 1.1"), USB 허브, USB 저장 장치 |
| 네트워크 카드 | **인텔 e1000** 계열: VMware "e1000", VirtualBox "Intel PRO/1000 MT Desktop / MT Server / T Server"; RTL8139 | VMware e1000e와 vmxnet3, VirtualBox PCnet-FAST III / virtio-net |
| 입력 | PS/2 키보드와 마우스(휠 포함), USB 키보드/마우스/태블릿 | |
| 끄기 | ACPI 전원 끄기: 가상 머신이 정말로 꺼짐 | |

MiniWin은 어느 버스에서든 자기가 부팅한 디스크를 스스로 찾으므로(BOOT-PROCESS.md 참고) 컨트롤러 종류를 어디에도 설정할 필요가 없습니다. 지원하는 종류의 두 번째 디스크는 `os-inst`의 대상이나
`part format` / `part mount`의 데이터 디스크가 될 수 있습니다.

**포인터와 키보드:** VirtualBox와 최근 VMware의 기본 포인터 장치는 *절대 좌표* "USB 태블릿"입니다(포인터가 호스트와 정확히 같이 움직이고 붙잡기가 없음). MiniWin은 USB 드라이버로 처리합니다.
어느 USB 컨트롤러를 켤지는 가상 머신 설정입니다. xHCI나 OHCI/EHCI는 되고 UHCI는 안 됩니다. USB 드라이버는 QEMU의 xHCI/EHCI/OHCI 모델에서만 검증했으며 실제 하드웨어와 VMware/VirtualBox 모델은 다를 수 있습니다.
PS/2 컨트롤러가 없는 기계에서 키보드가 죽어 있다면 `lsusb`(셸에 닿을 수 있을 때)와 직렬 `[USB]` 기록이 무엇을 찾았는지 알려 줍니다.

## 부팅이 안 될 때

화면의 오류를 읽으세요. 모든 부트 오류에는 코드와 이름이 있고, 해당하면 BIOS 자체의 오류 코드, 섹터(LBA), 드라이브 번호도 나옵니다.

| 보이는 것 | 뜻, 먼저 해 볼 일 |
|---|---|
| `MW-B01 BIOS_LBA_UNSUPPORTED` | alpha-7에서 없어짐(이제 플로피로 부팅됨). 이미지를 플로피로 붙인 옛 빌드에서 보였음 |
| `MW-B02 STAGE2_READ_FAILED (BIOS AH=04...)` | 섹터 1을 읽을 수 없음: 이미지가 온전한가, 첫 부팅 디스크인가? |
| `MW-B03 KERNEL_READ_FAILED ... LBA=...` | 디스크가 커널이 필요로 하는 것보다 짧음(`AH=04`와 끝에 가까운 LBA: 잘렸거나 잘못 변환된 이미지) |
| `MW-B04` / `MW-B05` | 가상 그래픽 카드에 VESA 모드 목록이 없거나 640x480 32비트 모드가 없음 |
| 파란 화면 `MW-K10 CPU_EXCEPTION_...` | 커널이 죽음. 이름, 벡터, 오류 코드, EIP를 알려 주세요 |
| BIOS 직후 검은 화면 / 재부팅 반복 | 펌웨어가 UEFI(위 참고), 또는 그 디스크가 첫 부팅 장치가 아님 |

그 밖에, 직렬 포트(VMware: 직렬 포트를 파일로 추가; VirtualBox: Serial Ports > COM1 > Raw File)는 커널이 어떤 컨트롤러와 디스크를 찾았는지 보여 주는
`[BOOT]`, `[PCI]`, `[AHCI]`/`[MPT]`/`[NVMe]` 기록을 받습니다.
