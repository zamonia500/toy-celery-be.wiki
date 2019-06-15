1. .gitignore에 추가했다고 해도, 이미 tracking 중인 파일들은 자동으로 untrack 되지 않는다.
   .gitignore에 추가한다는 것은 '이 녀석들은 tracking 하지 말고 내버려 둬' 라는 의미이지 '이 녀석들은 tracking 하지 말고 내버려 두고, 혹여나 이미 tracking 중이라면 앞으로는 untrack 하길 바라'라는 소리가 아닌 것이다.
   ```bash
   # untrack a tracking file
   git rm --cached FILE_PATH
   # untrack a tracking dir
   git rm -r --cached DIR_PATH
   ```

