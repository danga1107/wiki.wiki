이 기능은 Ubuntu 16.04, 18.04 에서 테스트 되었습니다.
아래의 함수를 ~/.bashrc 파일 하단에 추가합니다.

```
# function to set terminal title
function set-title(){
  if [[ -z "$ORIG" ]]; then
    ORIG="$PS1"
  fi
  TITLE="\[\e]2;$*\a\]"
  PS1="${ORIG}${TITLE}"
}
```
추가 후 source 명령으로 수정 내용을 반영합니다.
anders@AndersNoteLinux:~$ source ~/.bashrc

터미널에서 사용합니다.

![](https://user-images.githubusercontent.com/73334596/102960931-6cb7f100-4526-11eb-8275-0b801fbcdeb3.png)