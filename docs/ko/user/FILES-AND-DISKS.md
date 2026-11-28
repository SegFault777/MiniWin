# 파일, 프로그램, 디스크

## 디렉터리, 문서, 프로그램

MiniWin에는 진짜 파일 시스템 **MWFS**가 있습니다. 디렉터리 안의 디렉터리, 만들고 복사하고 옮기고 지울 수 있는 파일, 디스크가 허락하는 만큼의 문서와 프로그램을 둘 수 있습니다
(초기 버전의 "문서 네 개" 제한은 없어졌습니다).

* `/`는 시스템 자신의 디스크입니다. 유닉스처럼 정해진 폴더들이 있습니다.

  | 폴더 | 무엇인가 | 바꿀 수 있는 사람 |
  |---|---|---|
  | `/boot` `/dev` `/etc` `/bin` `/lib` `/sys` `/proc` | 부트 파일, 장치, 설정(`/etc`에 root 암호가 있음), 시스템의 프로그램과 라이브러리, 커널 정보 | **root만** |
  | `/var` | 기록, 캐시, 상태 | **root만** |
  | `/home/docs` | 내 문서(메모장이 저장하고 바탕화면이 보여 주는 것) | 누구나 |
  | `/home/dwns` | 내려받기 | 누구나 |
  | `/home/start` | 시작 메뉴의 바로가기 | 누구나 |
  | `/progs` | 시스템의 프로그램, `.MWP` 파일 | 누구나 |
  | `/tmp` | 임시 파일 | 누구나 |
  | `/mnt` | 다른 디스크를 붙이는 곳(아래 참고) | `part mount` |

  모든 폴더를 **볼** 수는 누구나 있습니다. **MiniFiles, 메모장, 프로그램은 언제나 사용자로 일하므로** root 전용 폴더와 `/` 최상위에서는 보여 주기만 합니다(MiniFiles 상태 줄에 *read-only*).
  그것들을 바꾸려면 **MiniShell**을 열고 `root`를 입력해(처음에는 root 암호를 정합니다) 폴더로 `cd`한 뒤 거기서 일하세요. `user`로 권한을 돌려줍니다. 최상위 폴더 자체의 이름을
  바꾸거나 지우는 일도 사용자는 못 합니다.
* 돌아다니는 곳은 **MiniShell**입니다: `ls`, `cd`, `pwd`, `mkdir`, `cat`, `cp`, `mv`, `rm`, `touch`. 프롬프트가 항상 있는 곳을 보여 줍니다(`/home/docs~#`). [TERMINAL.md](TERMINAL.md)를 보세요.
* 메모장은 `/home/docs`에 저장합니다. 문서는(64개까지 보임) 바탕화면 아이콘과 MiniFiles에 나옵니다. 문서는 4 KB까지, 프로그램은 60 KB까지입니다.
* 프로그램은 디스크 이미지를 시작하기 *전에* `tools/`의 도구로 넣거나([MWP-PROGRAMS.md](../../en/dev/MWP-PROGRAMS.md), 영어) `cp`로 `/progs`에 복사합니다. 바탕화면 아이콘, MiniFiles, `apps`에 나타나며
  더블클릭이나 `run <이름>`으로 — 창에서 — 실행됩니다.
* **이름:** `A-Z a-z 0-9 . _ - ,` 중 31자까지, 점으로 시작하지 않습니다. 이름을 입력할 때 대소문자는 상관없습니다.
* **전원 차단:** 저장은 이름을 바꾸기 전에 새 버전을 완전히 쓰므로, 전원이 나가면 옛 파일이나 새 파일 중 하나가 남고 뒤섞이지 않습니다. 기껏해야 닿을 수 없는 찌꺼기가 남는데
  `part check <id> fix`가 돌려줍니다. 저장한 것과 바이트가 맞지 않는 파일(고장 나는 디스크)은 열지 않고 거부합니다.

## 다른 디스크: `part`

MiniWin이 볼 수 있는 파티션이나 디스크 전체에는 자기 MWFS 볼륨을 만들어 `/mnt` 아래에 붙일 수 있습니다.

    part list                  # 어떤 디스크와 파티션이 있는지
    part format ide202         # 빈 MWFS 볼륨(YES를 물음: 그 위의 모든 것이 지워짐)
    part mount ide202          # 이제 /mnt/ide202로 보임
    cp /home/docs/NOTE.TXT /mnt/ide202
    part unmount ide202

`part`는 파티션을 볼 수도(`info`), 볼륨을 점검할 수도(`check`, `check ... fix`) 있고, MBR 디스크에서는 파티션을 만들고 지우고 부팅 표시나 종류를 바꾸고 합칠 수 있습니다.
자세한 것은 [TERMINAL.md](TERMINAL.md)에 있습니다. 파티션 표는 MBR 디스크의 주 파티션 1-4에만 쓰고, MiniWin이 돌아가는 시스템과 겹치는 것에는 절대 쓰지 않습니다.

## MiniWin이 아는 디스크

MiniWin은 아래 어느 것에서든 시작할 수 있고 자기가 시작한 디스크를 스스로 찾습니다.

| 종류 | 예 |
|---|---|
| IDE 하드 디스크(`ide1`..`ide4`) | QEMU 기본 디스크, VMware/VirtualBox "IDE" |
| SATA / AHCI(`sata1`...) | VirtualBox "SATA", VMware "SATA", QEMU `-device ich9-ahci` |
| SCSI, LSI Logic(`scsi1`...) | VMware "LSI Logic" / "LSI Logic SAS", VirtualBox "LsiLogic" |
| NVMe SSD(`nvme1`...) | VMware 17 NVMe, QEMU `-device nvme` |
| 플로피(`fd1`) | 1.44 MB 플로피 이미지(MiniWin을 거기서 시작했을 때) |
| CD/DVD(`cd1`...) | 디스크가 들어 있는 IDE CD/DVD 드라이브(읽기 전용) |

USB **키보드, 마우스, 태블릿**은 됩니다(아래 참고). USB 메모리와 USB 드라이브는 아직 **지원하지 않습니다**. **ID**(`sata2`, `nvme1`, …)는 디스크 하나를 가리키고, 숫자 두 개를 더하면 파티션입니다
(`sata203` = 두 번째 SATA 디스크의 3번 파티션, `sata200` = 디스크 전체). 전체 규칙은 [STORAGE-IDS.md](../../en/dev/STORAGE-IDS.md)(영어)에 있습니다.

## USB 입력

MiniWin은 USB 호스트 컨트롤러 세 종류를 구동합니다: **xHCI**(USB 3), **EHCI**(USB 2), **OHCI**(USB 1.1; EHCI 컨트롤러 뒤의 저속·전속 장치가 넘겨지는 보조 컨트롤러이기도 함).
거기에 붙은 키보드, 마우스(휠 포함), "USB 태블릿"(절대 좌표 포인터)을 지원합니다. 시작할 때 찾고 꽂고 뽑는 것도 알아챕니다. `lsusb`가 찾은 것을 보여 줍니다.
지원하지 않는 것: USB 허브(뒤에 붙은 장치는 보이지 않음), 인텔 UHCI 컨트롤러, USB 대용량 저장 장치, 키보드나 포인터가 아닌 모든 것.

## MiniWin을 다른 디스크에 설치하기

[INSTALLING.md](INSTALLING.md)를 보세요. **대상에 있는 것을 지웁니다**(`YES`를 입력한 뒤에), 그러니 `os-inst list`를 꼼꼼히 읽으세요.

## 네트워크 카드

인텔 **e1000** 계열(QEMU의 `e1000`, VMware "e1000", VirtualBox "Intel PRO/1000" 카드)과 **리얼텍 RTL8139**. 네트워크는 자동으로(DHCP) 설정됩니다.
지원하지 않는 것: VMware vmxnet3와 e1000e, VirtualBox PCnet과 virtio-net.
