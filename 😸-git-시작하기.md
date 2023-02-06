### git시작하기 

#### git 공부하기 
- [쉽게 깃 시작하기](https://learngitbranching.js.org/?locale=ko)

**commit**

- 커밋은 **Git 저장소에 여러분의 디렉토리에 있는 모든 파일에 대한 스냅샷을 기록**하는 것입니다.
- 커밋할 때마다 디렉토리 전체를 복사하진 않습니다. 각 커밋은 저장소의 이전 버전과 다음 버전의 변경내역("delta"라고도 함)을 저장합니다. 그래서 대부분의 커밋이 그 커밋 위의 부모 커밋을 가리킵니다.
- 실습
![image](https://user-images.githubusercontent.com/56033943/216928105-25b6fbef-a638-4b99-9dd7-a336315f357b.png)

    
    ```sql
    git commit
    ```
    
- 우리는 방금 저장소 내용을 변경해서 하나의 커밋으로 저장했습니다. 방금 만든 커밋은 부모는 `C1` 이고, 어떤 커밋을 기반으로 변경된 것인지를 가리킵니다.

**branch**

- 브랜치란 **독립적으로 어떤 작업을 진행하기 위한 개념**입니다. 필요에 의해 만들어지는 각각의 브랜치는 다른 브랜치의 영향을 받지 않기 때문에, 여러 작업을 동시에 진행할 수 있습니다. ⇒ 각자 독립적인 작업 영역안에서 마음대로 소스코드를 변경할 수 있다.

```bash
#브랜치 생성 
git branch [브랜치명] 

#현재 내가 위치한 브랜치 확인
git branch 

#브랜치 삭제
git branch -d [브랜치명] 
```

- master branch : 저장소를 처음 생성하게 되면 자동으로 생성되는 브랜치
    
   

**깃 시작하기**

```sql
//브랜치 생성
git branch jihi

//헤드 변경
git checkout jihi

//리모트 url 확인
//url 키워드 확인 (origin)
git remote
//url 주소 키워드 매치 확인
git remote -v

//remote와 로컬 동기화? 
git fetch

//수정사항(commit, add) 확인
git status

//add (커밋할 내용 장바구니)
git add .

//처음 커밋할 때 설정해줘야 함
git config --global user.email "이메일주소"

git config --global user.name "성함"

git commit
```

![image](https://user-images.githubusercontent.com/56033943/216928219-63faedca-be06-4bd0-aa97-07026fd0eff8.png)

**깃 시작하기2**

```powershell
새로운 feature 개발
	: 최신 develop의 변경사항을 local에 반영시킨 후, 새로운 브랜치를 생성하여 작업한다.

$ git checkout develop 
	: develop 브랜치로 checkout

$ git pull 
	: develop 브랜치의 최신 변경사항을 로컬로 가져온다.

$ git checkout -b <feature branch 명> 
	:명령어를 통해 브랜치 생성 후 checkout한다

...코드작성...
$ git add <file 명>
	: git add . 를 통해 모든 파일을 staging area에 추가할 수 있다.

$ git commit -m "커밋메세지"

$ git push origin <feature branch>
	: origin(원격 저장소)의 feature branch로 로컬 변경 내역을 pushgithub에서 develop branch <- feature branch 방향으로  Pull Request 진행리뷰가 종료되고 모두 Approve 된다면 Merge한다.
```

```powershell
//다른 사람 코드 가져오기
git pull origin [브랜치명]
```