<html>
<body>
<!--StartFragment--><h1>📈 GitHub Rule</h1>
<h2>✏️ Git Flow 개념 정리</h2>
<img src="https://miro.medium.com/v2/resize:fit:1400/format:webp/1*3-0EDzE63S_UZx2KbIz_dg.png" />
<ul>
<li>
<p><strong>main 브랜치</strong></p>
<ul>
<li>
<p><strong>[Description]</strong></p>
<p>출시 가능한 프로덕션 코드를 모아두는 브랜치입니다. 배포된 각 버전을 Tag를 사용하여 표시해둡니다. Tag Naming은 <code>v1.0.1</code>과 같이 표시합니다.</p>
</li>
</ul>
</li>
<li>
<p><strong>hotfix 브랜치</strong></p>
<ul>
<li>
<p><strong>[Description]</strong></p>
<p>이미 배포된 버전에 문제가 발생했을 때, 해당 브랜치를 사용하여 문제를 해결합니다. main 브랜치에서 생성하며, 문제가 해결될 경우 main 브랜치와 develop 브랜치에 merge합니다.</p>
</li>
<li>
<p><strong>[Naming]</strong></p>
<p><code>hotfix/v1.0.1</code></p>
</li>
</ul>
</li>
<li>
<p><strong>release 브랜치</strong></p>
<ul>
<li>
<p><strong>[Description]</strong></p>
<p>소프트웨어 배포를 준비하기 위해 사용하는 브랜치입니다. 다음 출시 버전을 준비하기 위해 사용합니다. develop 브랜치에서 생성하며, 배포 준비가 완료되었을 경우 main 브랜치와 develop 브랜치에 merge합니다.</p>
</li>
<li>
<p><strong>[Naming]</strong></p>
<p><code>release/v1.1.0</code></p>
</li>
</ul>
</li>
<li>
<p><strong>develop 브랜치</strong></p>
<ul>
<li>
<p><strong>[Description]</strong></p>
<p>다음 버전 개발을 위한 코드를 모아두는 브랜치입니다. 개발이 완료된 경우 main 브랜치로 merge합니다.</p>
</li>
</ul>
</li>
<li>
<p><strong>feature 브랜치</strong></p>
<ul>
<li>
<p><strong>[Description]</strong></p>
<p>하나의 기능을 개발하기 위해 사용하는 브랜치입니다. develop 브랜치에서 생성하며, 기능 개발이 완료될 경우 develop브랜치에 merge합니다.</p>
</li>
<li>
<p><strong>[Naming]</strong></p>
<p><code>feature/기능-이름</code></p>
</li>
</ul>
</li>
</ul>
<br />

<h2>📔 Git Branch Rule</h2>

![web12_git_branch_rule drawio (1)](https://github.com/user-attachments/assets/e8cb5acf-2f2f-4d38-a078-3c572d50b737)


Branch | Description | Naming Examples | CI/CD
-- | -- | -- | --
main | 출시 가능한 프로덕션 코드를 모아두는 브랜치입니다. 배포된 각 버전을 Tag를 사용하여 표시해둡니다. Tag Naming은 v1.0.1과 같이 표시합니다. | v1.0.1 | develop 브랜치에서 main 브랜치로 merge 시 적용
develop | 다음 버전 개발을 위한 코드를 모아두는 브랜치입니다. 개발이 완료된 경우 main 브랜치로 merge 합니다. |   |  
FE_develop | 다음 버전 개발과 관련해서 Front-end 코드를 모아두는 브랜치입니다. develop 브랜치에서 생성하며, 개발이 완료된 경우 develop 브랜치로 merge 합니다. |   | FE_feature 브랜치에서 FE_develop 브랜치로 merge 시 FE 코드에 대해서 적용
FE_feature/기능 | 하나의 Front-end 기능을 개발하기 위해 사용하는 브랜치입니다. FE_develop 브랜치에서 생성하며, 기능 개발이 완료될 경우 FE_develop 브랜치에 merge합니다. | FE_feature/login |  
BE_develop | 다음 버전 개발과 관련해서 Back-end 코드를 모아두는 브랜치입니다. develop 브랜치에서 생성하며, 개발이 완료된 경우 develop 브랜치로 merge 합니다. | BE_feature/login | BE_feature 브랜치에서 BE_develop 브랜치로 merge 시 BE 코드에 대해 적용
BE_feature/기능 | 하나의 Back-end 기능을 개발하기 위해 사용하는 브랜치입니다. BE_develop 브랜치에서 생성하며, 기능 개발이 완료될 경우 BE_develop 브랜치에 merge합니다. |   |  
hotfix/기능 | 이미 배포된 버전에 문제가 발생했을 때, 해당 브랜치를 사용하여 문제를 해결합니다. main 브랜치에서 생성하며, 문제가 해결될 경우 main 브랜치와 develop 브랜치에 merge합니다. | hotfix/login |  

<br />

<html>
<body>
<!--StartFragment--><h2>💬 Git Commit Message Rule</h2>

태그 이름 | 설명
-- | --
Feat | 새로운 기능을 추가한 경우
Fix | 버그를 고친 경우
UI | UI 관련 작업을 수행한 경우
Refactor | 기능 변경 없이 코드 리팩토링을 수행한 경우
Comment | 주석을 작성하거나 변경한 경우
Docs | 문서를 추가하거나, 삭제, 또는 변경한 경우
Test | 테스트를 추가하거나 테스트 리팩토링을 수행한 경우 (프로덕션 코드 변경 X)
Chore | 빌드 설정, 의존성 업데이트 등의 사소한 작업을 수행한 경우
Rename | 파일 또는 폴더명을 수정하거나 파일을 옮기는 작업을 수행한 경우
Remove | 파일 또는 폴더를 삭제한 경우


<!-- notionvc: 1ecf883a-96e5-4f26-a2cf-2a91941b04a9 --><!--EndFragment-->
</body>
</html>

<!-- notionvc: 5ec4f51d-9f9a-4ec3-9b95-62c5d1d61cd3 --><!--EndFragment-->
</body>
</html>