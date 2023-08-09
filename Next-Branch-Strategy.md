### Branch
브랜치 관리 전략으로 Trunk-based 전략을 이용합니다.
***
- main: 운영 배포 브랜치, 이 브랜치를 기반으로 버전관리가 이루어집니다.
- feat/<issue#>-<issue-summary>: 작은 기능 단위를 개발하는 브랜치, 기능 구현 후에 main 브랜치로 pull request를 올립니다. 코드 리뷰가 이루어지면 main 브랜치에 merge가 이루어집니다.
- fix/<issue#>-<issue-summary>: 기능 수정이 일어나는 브랜치, 기능 수정이 일어난 후에 main 브랜치로 pull request를 올립니다. 코드 리뷰가 이루어지면 main 브랜치에 merge가 이루어집니다.
![trunk-based](https://blog.kakaocdn.net/dn/FGmzv/btqBRvD9fR7/0ZkoNdiids8bfM8OBSBzC0/img.jpg)