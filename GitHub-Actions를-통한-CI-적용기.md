# GitHub Actions를 통한 CI 적용기

# CI/CD란?

> 지속적 통합(CI)과 지속적 제공/배포(CD)


CI와 CD는 서로 다른 목표를 가지고 있지만, 현재 상황에서 지속적 배포(CD)까지 구축하는 것은 오버엔지니어링일 수 있다고 생각했습니다. 특히, 앱 출시 단계가 아니기 때문에 iOS의 Fastlane과 같은 도구는 추후에 고려하는 것이 적절할 것 같습니다.

그래서 **CI만을 적용**해보는건 어떨까합니다.

저희는 GitHub Actions를 활용하여 Xcode 빌드와 테스트를 자동화하려는 경험을 추가하고자 합니다.

https://sujinnaljin.medium.com/ci-cd-github-actions-%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-xcode-build-test-%EC%9E%90%EB%8F%99%ED%99%94-73b90a3dcc65

위와 같이 CI를 설정하면, GitHub Actions에서 Xcode를 빌드하고 프로젝트를 실행하기 때문에 다른 사람들의 컴퓨터에서 프로젝트가 정상적으로 열리는지 따로 확인할 필요가 없습니다. 이러한 CI 환경이 구축되어 있다면 더욱 편리할 것이라고 생각했습니다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/d9e67253-c702-4873-aa5e-b2931f38796d/a2ff5343-e473-401d-84b2-f44021af4e89/image.png)

<aside>

💡한 줄 요약: CI를 통해 Xcode 프로젝트의 안정성을 검증하고, 모든 환경에서 원활히 동작하도록 하자!

</aside>

## 프로젝트 문제 예시

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/d9e67253-c702-4873-aa5e-b2931f38796d/ecaa5e39-bf44-42f7-9979-2bbd520e55be/image.png)

현재 저희 팀은 각 기능을 Develop 브랜치에서 가져와 작업을 진행하고 있습니다.

위 사진과 같이

- **이달의 회고 기능**은 monthly 데이터를 **날짜부터 날짜** 형식으로 받고,
- **캘린더 기능**은 monthly 데이터를 **년도와 날짜** 형식으로 받습니다.

이러한 상황에서 Kind 부분의 충돌은 해결할 수 있지만, 실제 사용 코드에서는 형식 차이로 인해 문제가 발생할 수 있습니다.

- 참고
    
    ```swift
    private func loadRetrospects(year: Int, month: Int) {
        guard !loadedMonths.contains(where: { $0 == (year, month) })
        else { return }
        
        Task {
            await retrospectManager.fetchRetrospects(of: [.monthly(year: year, month: month)])
            let fetchRetrospects = await retrospectManager.retrospects
            let newRetrospects = filterNewRetrospects(fetchRetrospects)
            retrospectsSubject.send(newRetrospects)
            loadedMonths.append((year, month))
        }
    }
    ```
    

그렇게 되면 develop이 build가 되지 않기 때문에 **다음 기능을 개발할때 해당 부분을 해결**하고 가야했습니다.

<aside>
⚠️

기능을 병합(Merge)한 후 Develop 브랜치가 정상적으로 빌드되는지 확인합니다.

</aside>

# 💡 해결 과정

## GitHub Action Build CI 도입

GitHub Actions를 도입하는 방법은 두 가지가 있으며, 

기본 템플릿을 사용하거나 .yml 파일을 수정하여 커스터마이징할 수 있습니다. 

<aside>

1. **GitHub 페이지에서 Actions 기능을 활성화**하여 추가하기
2. **.github/workflows** 폴더에 **.yml** 파일을 직접 추가하기
</aside>

이때 yml **파일에서 들여쓰기가 매우 중요합니다.**

Action yml 파일에서 중요한 세 가지 요소는 다음과 같습니다.

<aside>

1. **on**: 트리거 조건을 설정
2. **jobs**: 트리거 발생 시 실행할 작업들을 설정
3. **steps**: 각 job에서 실행할 세부 작업들을 설정
</aside>

## 📜 소스 파일 분석

### 최종 build.yml 소스 코드

```yaml
name: Build Test

on:
  pull_request:
    branches:
      - main
      - develop

jobs:
  Build:
    runs-on: macos-15

    steps:
      # 저장소의 코드를 체크아웃
      - name: Checkout project
        uses: actions/checkout@v4

      - name: Start xcode build 🛠
        run: |
          xcodebuild \
            -project RetsTalk/RetsTalk.xcodeproj \
            -scheme RetsTalk \
            -sdk iphonesimulator \
            -skipPackagePluginValidation \
            clean build
```

위와 같이 소스 파일을 넣었다면, **Action Flow**의 이름을 지정하는 부분을 다음과 같이 설정할 수 있습니다.

### 1. **Action Name 설정**

```yaml
name: Build Test
```

이 부분은 Action의 이름을 지정하는 부분입니다. 

아직 1개의 Action Flow만 있지만, `Build Test`, `Lint Test`, `TestPlan Test` 등 여러 가지 Action을 추가할 수 있기 때문에 각 Action을 식별할 수 있는 **명확한 이름**을 설정해야 합니다. 

<aside>
⚠️

예를 들어 release 되거나 할때는 release 테스트 등을 하고 해당 부분만 확인 할 수 있겠죠?

</aside>

`Action Name`을 지정하면 다음과 같이 각 Test들의 동작 여부를 확인할 수 있습니다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/d9e67253-c702-4873-aa5e-b2931f38796d/a63b6434-a696-40dc-9265-72e9ddb3619a/image.png)

### 2. on: Trigger 조건

이 부분은 **어떤 브랜치에서 어떤 작업**을 할 때 **Trigger**가 발생할지를 설정하는 부분입니다. 

예를 들어, push나 pull_request와 같은 이벤트를 기반으로 Action을 트리거할 수 있습니다.

```yaml
on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main
      - develop
```

코드의 설명은 다음과 같습니다.

- push **이벤트**: main 브랜치에서 push 작업이 발생할 때
- pull_request **이벤트**: main과 develop 브랜치로 **PR을 요청**할 때

으로 설정하게 되면 develop에 PR을 요청하게 되면 해당하는 `Action이 실행`됩니다.

### 3. jobs: 실행할 동작들

```yaml
jobs:
  Build:
    runs-on: macos-15

    steps:
      # 저장소의 코드를 체크아웃
      - name: Checkout project
        uses: actions/checkout@v4

      - name: Start xcode build 🛠
        run: |
          xcodebuild \
            -project RetsTalk/RetsTalk.xcodeproj \
            -scheme RetsTalk \
            -sdk iphonesimulator \
            -skipPackagePluginValidation \
            clean build
```

해당 부분은 Trigger 발생시 Action이 실행될 부분입니다.

- Build:

해당 예시에서는 build라는 하나의 job만 실행하게 됩니다.

- runs-on:

job이 실행될 환경을 설정합니다.

많은 iOS CI에서는 `macos-latest`(최신 macos)를 사용하지만

저희 프로젝트에서는 적용을 해보니 **15버전**은 아직 최신 버전으로 업데이트가 되지 않아서 오류가 발생했습니다.

그래서 macos-15로 os 버전을 15로 강제해줬습니다.

### 4. steps: job에서 작동할 Task 들

- steps:

```yaml
steps:
  # 저장소의 코드를 체크아웃
  - name: Checkout project
    uses: actions/checkout@v4

  - name: Start xcode build 🛠
    run: |
      xcodebuild \
        -project RetsTalk/RetsTalk.xcodeproj \
        -scheme RetsTalk \
        -sdk iphonesimulator \
        -skipPackagePluginValidation \
        clean build
```

job 실행될 task들을 나타냅니다

위 코드에서는 각 두개의 테스크가 있는데 아래와 같이 됩니다.

![이미지 출처: [[https://sujinnaljin.medium.com/ci-cd-github-actions-를-이용한-xcode-build-test-자동화-73b90a3dcc65](https://sujinnaljin.medium.com/ci-cd-github-actions-%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-xcode-build-test-%EC%9E%90%EB%8F%99%ED%99%94-73b90a3dcc65)](https://sujinnaljin.medium.com/ci-cd-github-actions-%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-xcode-build-test-%EC%9E%90%EB%8F%99%ED%99%94-73b90a3dcc65)](https://prod-files-secure.s3.us-west-2.amazonaws.com/d9e67253-c702-4873-aa5e-b2931f38796d/f372ebea-b8b0-43fa-a476-3a32c5efce64/image.png)

이미지 출처: [https://sujinnaljin.medium.com/ci-cd-github-actions-를-이용한-xcode-build-test-자동화-73b90a3dcc65](https://sujinnaljin.medium.com/ci-cd-github-actions-%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-xcode-build-test-%EC%9E%90%EB%8F%99%ED%99%94-73b90a3dcc65)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/d9e67253-c702-4873-aa5e-b2931f38796d/a7ad1dfa-587f-4a5d-a332-29e7f5fa45f9/image.png)

- Checkout

우선 저장소 코드를 Checkout해서 가져옵니다.

- Start xcode build

run을 동작하게 됩니다.

여러 action 명령어는 `x-man-page://xcodebuild`에서 확인 가능합니다.

- xcode build
Xcode 프로젝트 및 workpsace의 build, query, analyze, test, archive 작업을 수행할 수 있는 command
- project
테스트할 프로젝트 지정
xcodeproj 파일 경로를 지정
- scheme
빌드할 Scheme
- sdk
실행할 시뮬레이터
- `-destination 'platform=iOS Simulator,name=iPhone 16,OS=18.0’`
와 같이 사용할 플랫폼, 기기, iOS 버전을 정확히 넣을 수도 있습니다.
- skipPackagePluginValidation
SPM 명령 검증 프롬프트 건너뛰기

## ⚠️ 문제 상황

### build시 macos 버전 에러

build를 하게 되면 아래와 같이 macos 버전 에러가 나왔습니다.

```yaml
Run xcodebuild \
  
Command line invocation:
    /Applications/Xcode_15.4.app/Contents/Developer/usr/bin/xcodebuild -project RetsTalk/RetsTalk.xcodeproj -scheme RetsTalk -configuration Debug -sdk iphonesimulator clean build
User defaults from command line:
    IDEPackageSupportUseBuiltinSCM = YES
Build settings from command line:
    SDKROOT = iphonesimulator17.5
2024-12-03 05:54:10.090 xcodebuild[3802:23334] Writing error result bundle to /var/folders/5q/zcc7tkt11f13mhczs1yfd4qc0000gn/T/ResultBundle_2024-03-12_05-54-0010.xcresult
xcodebuild: error: Unable to read project 'RetsTalk.xcodeproj' from folder '/Users/runner/work/iOS01-Ret-s-Talk/iOS01-Ret-s-Talk/RetsTalk'.
	Reason: The project ‘RetsTalk’ cannot be opened because it is in a future Xcode project file format (77). Adjust the project format using a compatible version of Xcode to allow it to be opened by this version of Xcode.
Error: Process completed with exit code 74.
```

위 에러에서 핵심은

`The project ‘RetsTalk’ cannot be opened because it is in a future Xcode project file format (77)`

이었습니다.

해당 에러는 Xcode 버전과 프로젝트 파일 포맷이 맞지 않아 발생한 문제였습니다.

macos-latest에서는 최신 Xcode 버전이 적용되지만, 이 버전에서는 **Xcode 프로젝트 파일 포맷**이 호환되지 않는 경우가 있었습니다. 따라서, **macOS 15**에서 **Xcode 버전 15**로 강제로 지정하여 해당 문제를 해결할 수 있었습니다.

### Swift Lint에러

저희는 SwiftLint를 적용할 때 모든 패키지를 가져오는 `SwiftLint` 는 불필요하다고 생각하였고, SwiftLint에 필요한 패키지만 가져오는 `SwiftLintPlugins`를 사용하였습니다. ([SwiftLintPlugins](https://github.com/lukepistrol/SwiftLintPlugin))

이 경우, GitHub Action을 실행하게 되면 아래와 같이 에러가 발생했습니다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/d9e67253-c702-4873-aa5e-b2931f38796d/70b028dc-bf8b-4ee4-aa31-38bdc76f0154/image.png)

주요한 문제점은 `Validate plug-in “SwiftLintBuildToolPlugin” in package “swiftlintplugins”`입니다.

그래서 확인해보니 아래와 같이 Target에 있는 부분을 CI가 검증을 못하고 있었습니다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/d9e67253-c702-4873-aa5e-b2931f38796d/f18edf39-b83b-4598-8384-590c66202c82/image.png)

해결책은 역시 공식 문서에 있었습니다.

https://github.com/lukepistrol/SwiftLintPlugin#run-on-ci

공식 문서를 살펴보니

GitHub Actions에 CI를 제공할때는 `-skipPackagePluginValidation` 을 추가해서 검증을 skip하라고 나와있었습니다.

# 참고 자료

https://www.redhat.com/ko/topics/devops/what-is-ci-cd