###  깃허브 push 명령
`git init` <br />
`git add .` <br />
`git commit -m "메시지 내용"` <br />
`(git remote add origin https://github.com/jeongmoon417/DesingPattern.git)` <br />
`git push origin master` <br /><br />
### push 애러 (readme 파일이 있을 때 발생)
To https://github.com/jeongmoon417/ObjectOriented.git <br />
! [rejected]        master -> master (fetch first) <br />
error: failed to push some refs to 'https://github.com/jeongmoon417/ObjectOriented.git' <br />
hint: Updates were rejected because the remote contains work that you do <br />
hint: not have locally. This is usually caused by another repository pushing <br />
hint: to the same ref. You may want to first integrate the remote changes <br />
hint: (e.g., 'git pull ...') before pushing again. <br />
hint: See the 'Note about fast-forwards' in 'git push --help' for details. <br />

해결 :  `git pull origin master --allow-unrelated-histories`

