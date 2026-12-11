# gif-serenb

### 색상 방식
| 방식 | 설명 |
|---|---|
| **ic**<br>(indexed color) | 용량 작음, 화질 낮음. 팔레트 색상으로 줄인 방식임. 같은 크기에서 tc의 약 1/3 용량 |
| **tc**<br>(true color) | 용량 큼, 화질 높음. 양자화 전 원본 색상을 그대로 쓰는 방식 |

### 파일 종류
| 파일 | 용도 |
|---|---|
| `128_ic.webp` | 이모지용 |
| `240_ic.png` | 디스코드 스티커용 (apng, 512 KB 제한) |
| `320_ic.webp` | 원본 사이즈 ic |
| `320_tc.webp` | 원본 사이즈 tc |

### 파일명
```
{이름}_{프레임 범위}_{프레임 수}_{재생속도}_{이미지 크기}_{색상 방식}.webp
예) apologize_007-097_54_0.087_320_ic.webp
```
| 항목 | 예 | 뜻 |
|---|---|---|
| 이름 | `apologize` | 포즈 이름 |
| 프레임 범위 | `007-097` | 원본 클립에서 잘라 쓴 프레임 번호 구간 |
| 프레임 수 | `54` | 파일에 실제로 들어간 프레임 수 (ic와 tc는 서로 다를 수 있음) |
| 재생속도 | `0.087` | 프레임 하나가 보이는 시간(초) |
| 이미지 크기 | `320` | 이미지 크기(px) |
| 색상 방식 | `ic` / `tc` | 위 표 참고 |

폴더의 `_config.json`은 그 포즈를 팩킹할 때 확정된 설정값

## discord/seren_b <a href="https://download-directory.github.io/?url=https%3A%2F%2Fgithub.com%2Fkjk-soop%2Fgif-serenb%2Ftree%2Fmaster%2Fdiscord%2Fseren_b%2Fpack" target="_blank" rel="noopener"><img src="assets/icons/download.svg" width="20" alt="⬇️"></a>

|   |   |   |
|:---:|:---:|:---:|
| <img src="discord/seren_b/pack/birthday_cake/birthday_cake_006-121_116_0.038_320_ic.webp" width="160" alt="birthday_cake"><br><a href="https://github.com/kjk-soop/gif-serenb/tree/master/discord/seren_b/pack/birthday_cake" target="_blank" rel="noopener"><img src="assets/icons/folder.svg" width="20" alt="📂"></a>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://download-directory.github.io/?url=https%3A%2F%2Fgithub.com%2Fkjk-soop%2Fgif-serenb%2Ftree%2Fmaster%2Fdiscord%2Fseren_b%2Fpack%2Fbirthday_cake" target="_blank" rel="noopener"><img src="assets/icons/download.svg" width="20" alt="⬇️"></a> |   |   |
