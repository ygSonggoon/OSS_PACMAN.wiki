# Welcome to the OSS_PACMAN wiki!

[**Describe**]

This is OSS_PACMAN wiki, and you can learn about functions inside OSS_PACMAN project.

OSS_PACMAN 프로젝트 내 구성된 함수를 설명하는 Wiki Docs 입니다.

## [Initialize Part]

### init_game

[**Describe**]

게임 초기화를 위한 함수입니다.

## [Object Checking Part]

### has_coin_in_position

[**Describe**]

팩맨이 움직이기 전에 예정된 위치가 코인 인지 확인하는 기능을 합니다.

### has_enemy_in_position

[**Describe**]

팩맨이 움직이기 전에 예정된 위치가 적 인지 확인하는 기능을 합니다.

### check_coin_collision

[**Describe**]

팩맨과 코인의 좌표가 충돌했을 때 상황 처리를 하는 함수입니다.

### check_enemy_collision

[**Describe**]

팩맨과 적의 좌표가 충돌했을 때 상황 처리를 하는 함수입니다.

### collision_wall_check

[**Describe**]

팩맨/적이 움직이기 전에 예정된 위치가 벽인지 확인하는 기능을 합니다.

## [Rendering Part]

### render_pipeline

**[Describe]**

화면 출력에 관하여 총 관할을 하는 함수입니다.

### init_scene

**[Describe]**

화면 버퍼를 생성해주는 함수입니다.

### flip_scene

**[Describe]**

화면 버퍼를 교체해주는 함수입니다.

### release_scene

**[Describe]**

화면 버퍼를 해제(삭제) 하는 함수입니다.

### print_scene

**[Describe]**

draw_scene에서 받아온 문자열을 출력 및 버퍼에 저장하는 함수 입니다.

### draw_scene

**[Describe]**

현재 게임의 그래픽적 요소를 화면에 출력해주는 함수 입니다.

### set_color

**[Describe]**

문자의 색상값을 변경하는 함수입니다.

## [Game Function Part]

### move_enemies

[**Describe**]

적이 움직이는 기능을 하는 함수 입니다.

### move_pacman

[**Describe**]

팩맨(플레이어)이(가) 움직이는 기능을 하는 함수 입니다.

### change_direction

**[Describe]**

방향키 입력을 통해 플레이어의 방향을 조정하는 함수입니다.