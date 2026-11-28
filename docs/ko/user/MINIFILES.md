# MiniFiles

*`MINIFILES.MWP`는 1.1-alpha-1에서 들어왔고 1.1-alpha-10에서 탐색기로 다시 만들었습니다. 구현: `kernel/apps/minifiles.h`(상태, 배치, 그리기, 클릭). 창 처리는 `window.h`, `windows.h`,
`icons.h`, `startmenu.h`, `taskbar.h`, `compose.h`, `input.h`, 작은 아이콘은 `ui/icon16.h`.*

MiniFiles는 윈도우 95 탐색기처럼 짠 MiniWin의 파일 관리자입니다. 바탕화면의 **폴더 아이콘**(이름 `MINIFILES`)을 **더블클릭**하거나 **시작 메뉴**(`MiniFiles.mwp`)에서 엽니다.
보통 창이라서 제목 막대로 끌고, 가장자리로 크기를 바꾸고, 최소화(작업표시줄로), 최대화, 닫을 수 있습니다.

```
 File  Edit  View  Tools  Help
 [up][new] [Copy][Cut][Paste] [delete][refresh][disks]
 All Folders          | Contents of /home/docs
 [-] MiniWin          | Name         Size     Type     Modified
   [+] docs           | DOC.TXT      12 B     Text     26-10-25
   [+] mnt            | NOTES.TXT    1 KB     Text     26-10-24
   [+] progs          |
   [+] sys            |
 2 object(s)                         | 1 KB | Free: 149 KB
```

## 두 개의 창틀

* **왼쪽, All Folders:** 루트 파일 시스템의 폴더 트리입니다. `[+]` / `[-]`(또는 이름 더블클릭)로 폴더를 열고 닫고, 이름을 클릭하면 오른쪽에 그 내용이 나옵니다.
  `/mnt` 아래에 붙인 볼륨은 디스크 아이콘으로 나옵니다. 트리에는 자기 스크롤바와 휠 스크롤이 있습니다.
* **오른쪽, Contents of ...:** 고른 폴더의 항목이며 폴더가 먼저입니다. 열: **Name**, **Size**, **Type**(파일 끝에 따라 `Folder`, `Text`, `Prog`, `HTML`, `CSS`, `Script`, `C src`, `Asm`, `File`),
  **Modified**(`YY-MM-DD`; alpha-10 전에 쓴 파일이거나 시계를 읽지 못했으면 줄표). **열 머리글을 클릭하면 정렬**되고 다시 클릭하면 뒤집힙니다. 좁은 창에서는 Type 열이 먼저, 그다음 Modified, 그다음 Size가
  빠집니다. 한 폴더에서 192개 항목까지 보입니다.

**상태 줄**에는 항목 수, 또는 (파일을 골랐을 때) 날짜·시각과 크기가 나오고, 오른쪽에는 볼륨의 **빈 공간**이 나옵니다. 메시지("Deleted.", "That is not a valid name." 등)는 다른 일을 할 때까지 항목 수를 대신합니다.

## 도구 모음과 메뉴

| 단추 | 메뉴 | 하는 일 |
|---|---|---|
| 위 화살표 | | 부모 폴더 |
| 폴더 | File > New Folder | 열린 폴더에 `NewFolder`(그다음 `NewFolder2`, …)를 만들고 이름 바꾸기를 시작 |
| Copy / Cut / Paste | Edit | **파일**을 복사하고(폴더는 Cut으로 옮길 수 있고 복사는 안 됨) 다른 폴더를 열어 거기에 Paste. 이미 쓰는 이름은 덮어쓰지 않고 거부 |
| 휴지통 | File > Delete | 첫 클릭이 준비(*Click DELETE again: NAME*), 두 번째가 삭제. 폴더는 비어 있어야 함. 최상위 폴더와 root 전용 폴더(`/etc`, `/lib` …는 *read-only*로 보임: MiniFiles는 늘 사용자이고, 바꾸려면 MiniShell에서 `root`), 그리고 시스템이 딛고 선 폴더(`/home/docs`, `/progs`, `/mnt`, `/sys`, 볼륨)는 지우거나 이름을 바꿀 수 없음. 메모장에서 열린 문서도 지우거나 이름을 바꿀 수 없음 |
| 새로 고침 | File > Refresh | 디스크를 다시 읽음(목록은 폴더를 열 때와 내 동작 뒤에 만들어지며 계속 갱신되지는 않음) |
| 컴퓨터 | View > Disks | `/mnt`로 가서 디스크 목록을 보임(아래). View > Folders는 `/`로 돌아감 |
| Mount / Unmount / Install | Tools | `/mnt`에서 고른 디스크나 파티션에 적용(단추는 거기서만 보이고, 좁은 창에 안 들어가는 단추는 빠지지만 메뉴에는 늘 있음) |
| | File > Rename | 고른 줄에 이름 입력 상자: 입력, **Enter**로 확정, **Esc**로 취소, 다른 곳을 클릭하면 확정 |
| | File > Open | 폴더는 들어가기, `/progs`의 프로그램은 실행(돌아오면 화면을 다시 그림), `/home/docs`의 문서는 메모장에서 열기 |
| | Tools > MiniShell here | `cd <이 폴더>`가 입력된 MiniShell을 엶(Enter를 누르세요) |

`/home/docs`와 `/progs`가 아닌 곳의 파일은 아직 여기서 열 수 없습니다(*Only files in /home/docs open in Notepad.*, *Programs run from /progs.*). MiniShell의 `cat`과 `cp`는 어느 경로든 됩니다.
`/home/docs`와 `/progs` 아래의 변경은 바탕화면 아이콘도 갱신합니다.

고를 때 CRC-32 검사에 실패하는 파일(작은 파일만)은 **DAMAGED**로 표시되고 열기를 거부합니다([DISK-LAYOUT.md](../../en/dev/DISK-LAYOUT.md), 영어).

## 디스크(`/mnt` 폴더)

1.1-alpha-12부터 디스크는 `/mnt`가 보여 주는 것입니다(따로 디스크 보기는 없고, 왼쪽에는 폴더 트리가 남으며 붙인 볼륨은 트리에서도 `/mnt`의 자식입니다). 디스크와 그 파티션이 나오고, `os-inst`에서
부르는 **ID**([STORAGE-IDS.md](../../en/dev/STORAGE-IDS.md), 영어)가 함께 나옵니다. 파티션을 **더블클릭**하면, 아직 붙어 있지 않으면 MiniFiles가 (`part mount <id>`처럼) 붙이고 `/mnt/<id>`를 엽니다.
**Mount**와 **Unmount**는 열지 않고 같은 일을 하며, **Install**은 MiniShell에 `os-inst <id>`를 입력해 줍니다.

```
[disk icon] ide100     1 MB   Disk  RUNNING     <- MiniWin이 돌아가는 디스크
[disk icon] ide200    16 MB   Disk
   [partition icon] ide201     2 MB   Part
   [partition icon] ide202     4 MB   Part
```

표시: `MOUNTED`(그 MWFS 볼륨이 `/mnt/<id>`에 열려 있음), `RUNNING`(MiniWin이 거기서 돌고 있음, 설치 불가), `EXTENDED`(그릇이므로 안의 논리 파티션을 고르세요), `TOO SMALL`(1440 KB 미만).

**Install**(단추, 또는 줄에서 Enter / 더블클릭)은 스스로 설치하지 *않습니다*. `os-inst <id>`가 이미 입력된 MiniShell을 열 뿐이고, Enter를 누르고 요약을 읽고 `YES`를 입력해야 합니다
([INSTALLING.md](INSTALLING.md)). 설치할 수 없는 줄은 이유를 상태 줄에 알려 줍니다.

## 마우스와 키보드

| | |
|---|---|
| 줄 / 트리 이름 클릭 | 선택 / 그 폴더 보기 |
| 줄 더블클릭 | 열기(폴더, 프로그램, 문서) |
| 트리 이름 더블클릭 | 열고 닫기 |
| 위 / 아래 | 선택 이동 |
| Enter 또는 오른쪽 | 선택한 것 열기 |
| Backspace 또는 왼쪽 | 한 폴더 위로 |
| 휠 | 포인터 밑 창틀 스크롤 |

## 한계(알파)

* Paste에서 덮어쓰기나 "Copy of" 이름 붙이기가 없고, 폴더 복사, 여러 개 선택, 끌어 놓기, 되돌리기가 없습니다.
* 열 순서와 트리 너비는 고정입니다(트리가 창의 30%).
* 창의 이름표는 두 언어이고 메시지는 영어뿐입니다.
