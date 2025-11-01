# Clip Suite for Visual Studio Code

[![Visual Studio Marketplace](https://img.shields.io/visual-studio-marketplace/v/utocode.clipsuite?style=for-the-badge&label=VS%20Marketplace&logo=visual-studio-code)](https://marketplace.visualstudio.com/items?itemName=utocode.clipsuite)
[![Installs](https://img.shields.io/visual-studio-marketplace/i/utocode.clipsuite?style=for-the-badge)](https://marketplace.visualstudio.com/items?itemName=utocode.clipsuite)
[![License](https://img.shields.io/github/license/utocode/jenkins-suite?style=for-the-badge&logo=)](https://github.com/utocode/jenkins-suite/blob/master/LICENSE)

여러분의 코딩 생산성을 한 단계 업그레이드할 준비가 되셨나요? **ClipSuite**는 Visual Studio Code에서 클립보드 관리와 협업 기능을 혁신적으로 개선하는 올인원 확장 프로그램입니다. 복잡한 코딩 작업을 단순화하고, 팀원들과의 협업을 원활하게 하며, 여러 디바이스 간 동기화까지 지원하는 강력한 도구를 경험해보세요.

![usage](images/guide/basic.png)

## 📋 목차

- [주요 기능](#주요-기능)
- [설치 방법](#설치-방법)
- [사용 방법](#사용-방법)
- [상세 설정 가이드](#상세-설정-가이드)
- [피드백 및 지원](#피드백-및-지원)

## 🎯 주요 기능

![Main](images/guide/clipsuite.png)

### 1. 다중 클립보드 (Multiple Clipboards)

하나의 클립보드로는 부족하셨나요? ClipSuite는 여러 개의 독립적인 클립보드를 동시에 관리할 수 있게 해줍니다.

**주요 장점:**
- 프로젝트의 여러 섹션 간 복사/붙여넣기 작업이 훨씬 간편해집니다
- 각 클립보드마다 고유한 이름과 설명을 설정할 수 있습니다
- 플랫폼별(Windows/Mac) 경로 설정을 통해 크로스 플랫폼 작업을 지원합니다
- JSON 파일로 클립보드 데이터를 저장하여 영구적으로 보관할 수 있습니다

**사용 예시:**
- API 엔드포인트를 한 클립보드에, 테스트 데이터를 다른 클립보드에 저장
- 자주 사용하는 코드 스니펫을 각각의 클립보드로 분류하여 관리
- 프론트엔드와 백엔드 코드를 별도의 클립보드로 구분

### 2. ActionClip: JavaScript 기반 문자열 조작

반복적인 문자열 작업에 지치셨나요? ClipSuite의 내장 JavaScript 엔진을 활용하여 복잡한 문자열 변환 작업을 간단하게 처리할 수 있습니다.

**주요 기능:**
- 텍스트 변환 및 포맷팅 자동화
- JavaScript 표현식을 사용한 강력한 문자열 조작
- 우클릭 컨텍스트 메뉴를 통한 빠른 접근
- 사용자 정의 변환 규칙 설정 가능

**활용 사례:**
- JSON 데이터 포맷팅 및 변환
- 대소문자 변환, 공백 제거 등 일반적인 텍스트 처리
- 정규표현식을 활용한 복잡한 텍스트 패턴 변환
- 데이터 클렌징 및 정규화 작업

### 3. Telegram 통합 기능

팀원들과의 실시간 협업을 위한 Telegram 봇 통합 기능을 제공합니다.

**주요 기능:**
- 클립보드 내용을 Telegram으로 즉시 전송
- 이미지 파일과 일반 파일도 전송 가능
- Telegram 봇을 통한 자동화된 워크플로우 구성
- 전송 후 자동 실행할 작업(Post Actions) 설정 가능

**활용 방법:**
- 코드 스니펫을 팀 채팅방으로 빠르게 공유
- 스크린샷이나 다이어그램을 즉시 전송
- 로그 파일이나 설정 파일을 팀원들과 공유
- 자동화된 알림 시스템 구축

### 4. GitHub를 통한 클립보드 동기화

어디서든 작업을 이어갈 수 있도록 GitHub 저장소를 통한 클립보드 동기화 기능을 제공합니다.

**주요 특징:**
- GitHub 저장소에 클립보드 데이터를 안전하게 저장
- 여러 디바이스 간 자동 동기화
- 주기적인 자동 동기화 간격 설정 가능
- 버전 관리를 통한 클립보드 히스토리 추적

**장점:**
- 집과 사무실, 또는 여러 컴퓨터 간 작업 연속성 유지
- 팀원들과 클립보드 콘텐츠 공유
- Git을 통한 변경 이력 관리
- 클라우드 백업을 통한 데이터 보호

![Github](images/guide/clipsync.png)

### 5. 스니펫 지원 (Snippet Support)

자주 사용하는 코드 패턴을 재사용하여 개발 속도를 높이세요.

**기능:**
- 언어별 코드 스니펫 관리
- 빠른 단축키를 통한 스니펫 삽입
- 컨텍스트 메뉴를 통한 접근
- JSON 파일로 스니펫을 관리하여 팀 간 공유 가능

**지원 언어:**
- Java, JavaScript, TypeScript, Python 등 모든 언어 지원
- 확장자 기반 자동 언어 감지
- 사용자 정의 템플릿 생성 가능

## 📥 설치 방법

ClipSuite를 설치하고 강력한 기능들을 바로 사용해보세요:

### Visual Studio Code Marketplace를 통한 설치

1. Visual Studio Code를 실행합니다
2. 좌측 사이드바의 확장(Extensions) 아이콘을 클릭하거나 `Ctrl+Shift+X` (Mac: `Cmd+Shift+X`)를 누릅니다
3. 검색창에 "**ClipSuite**"를 입력합니다
4. 검색 결과에서 ClipSuite를 찾아 **설치(Install)** 버튼을 클릭합니다
5. 설치가 완료되면 VSCode를 재시작합니다
6. 이제 모든 준비가 완료되었습니다!

### 명령줄을 통한 설치

```bash
code --install-extension utocode.clipsuite
```

## 🚀 사용 방법

### 다중 클립보드 사용하기

1. 에디터 상단 툴바에 표시되는 클립보드 아이콘을 확인하세요
2. 각 클립보드 아이콘을 클릭하여 활성화할 클립보드를 선택합니다
3. 텍스트를 선택하고 복사(`Ctrl+C`)하면 활성화된 클립보드에 저장됩니다
4. 붙여넣기(`Ctrl+V`)로 해당 클립보드의 내용을 사용할 수 있습니다

### 스니펫 활용하기

1. 코드 에디터에서 우클릭하여 컨텍스트 메뉴를 엽니다
2. "ClipSuite Snippets" 메뉴를 선택합니다
3. 원하는 스니펫을 선택하면 자동으로 삽입됩니다

또는 사전에 정의한 단축키를 사용하여 빠르게 삽입할 수 있습니다.

### Telegram으로 전송하기

1. 전송하고 싶은 텍스트나 파일을 선택합니다
2. 우클릭 메뉴에서 "Send to Telegram"을 선택합니다
3. 설정한 Telegram 봇이 자동으로 메시지를 전송합니다

### 문자열 조작 기능 사용하기

1. 변환하고 싶은 텍스트를 선택합니다
2. 우클릭하여 컨텍스트 메뉴를 엽니다
3. "String Operations" 또는 "ActionClip" 메뉴를 찾습니다
4. 원하는 변환 작업을 선택하면 즉시 적용됩니다

### GitHub 동기화 사용하기

설정을 완료하면 자동으로 동기화가 시작됩니다:
- 클립보드 내용이 변경되면 자동으로 GitHub에 커밋됩니다
- 설정한 간격(`intervalSyncTime`)마다 자동으로 동기화됩니다
- 수동 동기화는 명령 팔레트(`Ctrl+Shift+P`)에서 "ClipSuite: Sync"를 실행합니다

## ⚙️ 상세 설정 가이드

ClipSuite는 Visual Studio Code의 `settings.json` 파일을 통해 설정합니다.

### 설정 파일 열기

1. `Ctrl+Shift+P` (Mac: `Cmd+Shift+P`)를 눌러 명령 팔레트를 엽니다
2. "Preferences: Open Settings (JSON)"을 입력하고 선택합니다
3. `settings.json` 파일이 열립니다

### 1. 다중 클립보드 설정 (`clipsuite.clips`)

각 클립보드는 독립적인 JSON 파일로 저장되며, 이름, 경로, 설명을 설정할 수 있습니다.

```json
{
  "clipsuite.clips": {
    "MyClipboard": {
      "name": "MyClipboard",
      "filepath": "c:\\GitHubHome\\myClipboard.json",
      "mac": {
        "filepath": "/Users/{YOUR_ACCOUNT}/workspace/myclips/myClipboard.json"
      },
      "description": "개인용 클립보드 - API 엔드포인트 저장용"
    },
    "TeamClipboard": {
      "name": "TeamClipboard",
      "filepath": "c:\\GitHubHome\\teamClipboard.json",
      "mac": {
        "filepath": "/Users/{YOUR_ACCOUNT}/workspace/myclips/teamClipboard.json"
      },
      "description": "팀 공유 클립보드",
      "template": "team_template_1"
    },
    "TestData": {
      "name": "TestData",
      "filepath": "c:\\GitHubHome\\testData.json",
      "description": "테스트용 데이터 저장소"
    }
  }
}
```

**설정 항목 설명:**
- `name`: 클립보드의 고유 식별자 (필수)
- `filepath`: Windows에서의 저장 경로 (필수)
- `mac.filepath`: macOS에서의 저장 경로 (선택사항, 크로스 플랫폼 작업 시 필요)
- `description`: 클립보드에 대한 설명 (선택사항)
- `template`: 사용할 템플릿 ID (선택사항)

### 2. GitHub 동기화 설정 (`clipsuite.gitConfig`)

GitHub 저장소를 통해 클립보드와 파일을 여러 디바이스 간 동기화할 수 있습니다.

```json
{
  "clipsuite.gitConfig": {
    "gitHub": {
      "repoPath": "git@github.com:{YOUR_ACCOUNT}/clip-repo.git",
      "localHome": "c:\\GitHubHome",
      "token": "__YOUR_GITHUB_TOKEN__",
      "userName": "{YOUR_ACCOUNT}_win",
      "userEmail": "{YOUR_ACCOUNT}@gmail.com",
      "intervalSyncTime": 25,
      "mac": {
        "localHome": "/Users/{YOUR_ACCOUNT}/workspace/myclips",
        "userName": "{YOUR_ACCOUNT}_mac",
        "intervalSyncTime": 20
      }
    },
    "gitHub-file": {
      "repoPath": "git@github.com:{YOUR_ACCOUNT}/clip-file-repo.git",
      "localHome": "c:\\GitHubFile",
      "token": "__YOUR_GITHUB_TOKEN__",
      "userName": "{YOUR_ACCOUNT}_win",
      "userEmail": "{YOUR_ACCOUNT}@gmail.com",
      "intervalSyncTime": 35,
      "mac": {
        "localHome": "/Users/{YOUR_ACCOUNT}/workspace/myclips_file",
        "userName": "{YOUR_ACCOUNT}_mac",
        "intervalSyncTime": 30
      }
    }
  }
}
```

**설정 항목 설명:**
- `repoPath`: GitHub 저장소 URL (SSH 또는 HTTPS 형식)
- `localHome`: 로컬 저장소가 클론될 디렉토리 경로
- `token`: GitHub Personal Access Token (저장소에 대한 읽기/쓰기 권한 필요)
- `userName`: Git 커밋에 사용될 사용자 이름
- `userEmail`: Git 커밋에 사용될 이메일 주소
- `intervalSyncTime`: 자동 동기화 주기(분 단위)
- `mac.*`: macOS에서 사용할 설정 (Windows 설정을 오버라이드)

**GitHub Token 생성 방법:**
1. GitHub 웹사이트에서 Settings > Developer settings > Personal access tokens로 이동
2. "Generate new token (classic)" 클릭
3. 토큰 이름 설정 (예: "ClipSuite Sync Token")
4. `repo` 스코프 전체 선택 (저장소 읽기/쓰기 권한)
5. "Generate token" 클릭 후 생성된 토큰을 안전하게 복사
6. 위 설정의 `token` 필드에 붙여넣기

### 3. 스니펫 설정 (`clipsuite.snippets`)

언어별로 자주 사용하는 코드 스니펫을 관리할 수 있습니다.

```json
{
  "clipsuite.snippets": {
    "Java": {
      "name": "Java",
      "filepath": "c:\\GitHubHome\\java.json",
      "description": "Java 코드 스니펫 모음",
      "extension": "java"
    },
    "TypeScript": {
      "name": "TypeScript",
      "filepath": "c:\\GitHubHome\\typescript.json",
      "description": "TypeScript 유틸리티 함수들",
      "extension": "ts"
    },
    "React": {
      "name": "React",
      "filepath": "c:\\GitHubHome\\react.json",
      "description": "React 컴포넌트 템플릿",
      "extension": "tsx"
    }
  }
}
```

**설정 항목 설명:**
- `name`: 스니펫 컬렉션의 이름 (필수)
- `filepath`: 스니펫이 저장된 JSON 파일 경로 (필수)
- `description`: 스니펫 컬렉션에 대한 설명 (선택사항)
- `extension`: 스니펫이 적용될 파일 확장자 (필수)

**스니펫 JSON 파일 형식 예시:**
```json
{
  "Logger Function": {
    "prefix": "logfn",
    "body": [
      "console.log('${1:message}:', ${2:variable});"
    ],
    "description": "콘솔 로그 출력"
  },
  "React Functional Component": {
    "prefix": "rfc",
    "body": [
      "import React from 'react';",
      "",
      "const ${1:ComponentName} = () => {",
      "  return (",
      "    <div>",
      "      ${2:content}",
      "    </div>",
      "  );",
      "};",
      "",
      "export default ${1:ComponentName};"
    ],
    "description": "React 함수형 컴포넌트 템플릿"
  }
}
```

### 4. Telegram 봇 설정 (`clipsuite.telegrams`)

Telegram 봇을 통해 파일과 메시지를 전송할 수 있습니다.

```json
{
  "clipsuite.telegrams": {
    "telegram1": {
      "enabled": true,
      "token": "__YOUR_BOT_TOKEN__",
      "chatId": "your_chat_id",
      "dataDir": "c:\\GitHubFile",
      "mac": {
        "enabled": true,
        "dataDir": "/Users/{YOUR_ACCOUNT}/workspace/myclips_file"
      },
      "description": "개인용 Telegram 봇",
      "postActions": [
        {
          "actionClipId": "actionClip7",
          "action": "copyClip",
          "clip": "MyClipboard"
        }
      ]
    },
    "teamBot": {
      "enabled": true,
      "token": "__TEAM_BOT_TOKEN__",
      "chatId": "team_chat_id",
      "dataDir": "c:\\GitHubFile\\team",
      "description": "팀용 공유 봇"
    }
  }
}
```

**설정 항목 설명:**
- `enabled`: 봇 활성화 여부 (true/false)
- `token`: Telegram 봇 토큰 (BotFather에서 발급)
- `chatId`: 메시지를 전송할 대상 채팅 ID
- `dataDir`: 전송할 파일이 저장된 디렉토리
- `description`: 봇에 대한 설명
- `postActions`: 메시지 전송 후 자동으로 실행할 작업 목록
  - `actionClipId`: 실행할 ActionClip의 ID
  - `action`: 수행할 동작 (예: `copyClip`, `pasteClip`)
  - `clip`: 대상 클립보드 이름

**Telegram 봇 설정 방법:**
1. Telegram에서 @BotFather를 검색하여 대화 시작
2. `/newbot` 명령어로 새 봇 생성
3. 봇 이름과 사용자명 설정
4. 발급받은 토큰을 `token` 필드에 입력
5. 봇과 대화를 시작하고 채팅방에 초대
6. Chat ID 확인 (웹 검색: "get telegram chat id")
7. 확인한 Chat ID를 `chatId` 필드에 입력

## 🔧 고급 설정 팁

### 팁 1: 프로젝트별 클립보드 구성

여러 프로젝트를 동시에 작업할 때는 프로젝트별로 클립보드를 구성하면 편리합니다:

```json
{
  "clipsuite.clips": {
    "Project_A_Frontend": {
      "name": "Project_A_Frontend",
      "filepath": "c:\\Projects\\ProjectA\\clips\\frontend.json",
      "description": "프로젝트 A - 프론트엔드 코드"
    },
    "Project_A_Backend": {
      "name": "Project_A_Backend",
      "filepath": "c:\\Projects\\ProjectA\\clips\\backend.json",
      "description": "프로젝트 A - 백엔드 API"
    }
  }
}
```

### 팁 2: 동기화 주기 최적화

- 개인 작업: 25-30분 간격 권장
- 팀 협업: 10-15분 간격으로 설정하여 실시간성 향상
- 대용량 파일: 간격을 늘려 네트워크 부하 감소

### 팁 3: 플랫폼별 경로 활용

집에서는 Mac을, 회사에서는 Windows를 사용한다면:

```json
{
  "clipsuite.clips": {
    "SharedClip": {
      "name": "SharedClip",
      "filepath": "c:\\Work\\clips\\shared.json",
      "mac": {
        "filepath": "/Users/myname/work/clips/shared.json"
      },
      "description": "집과 회사 공유 클립보드"
    }
  }
}
```

## 🤝 팀 협업 활용 시나리오

### 시나리오 1: 코드 리뷰 워크플로우

1. 리뷰어가 코드 스니펫을 "Review" 클립보드에 복사
2. GitHub 동기화를 통해 팀원 모두에게 공유
3. Telegram 봇으로 리뷰 요청 알림 전송
4. 팀원들이 동일한 클립보드에서 코드 확인 및 수정

### 시나리오 2: 실시간 페어 프로그래밍

1. 드라이버가 코드를 "Pair" 클립보드에 저장
2. 짧은 동기화 주기(5분)로 실시간 공유
3. 네비게이터가 다른 디바이스에서 즉시 확인
4. Telegram으로 특정 부분에 대한 의견 전달

### 시나리오 3: 지식 공유 시스템

1. 팀 스니펫 저장소를 GitHub에 구성
2. 각 개발자가 유용한 코드 패턴을 스니펫으로 등록
3. 자동 동기화로 팀 전체가 최신 스니펫 사용
4. 월간 리뷰를 통해 스니펫 품질 관리

## 🐛 문제 해결 (Troubleshooting)

### Q1: GitHub 동기화가 작동하지 않아요

**해결 방법:**
- GitHub Token의 권한을 확인하세요 (`repo` 스코프 필요)
- `localHome` 디렉토리가 존재하는지 확인하세요
- Git이 시스템에 설치되어 있는지 확인하세요 (`git --version`)
- SSH 키가 설정되어 있는지 확인하세요 (SSH URL 사용 시)

### Q2: 클립보드가 저장되지 않아요

**해결 방법:**
- `filepath`에 지정된 디렉토리가 존재하는지 확인하세요
- 해당 디렉토리에 쓰기 권한이 있는지 확인하세요
- JSON 파일 형식이 올바른지 확인하세요

### Q3: Telegram 메시지가 전송되지 않아요

**해결 방법:**
- 봇 토큰이 정확한지 확인하세요
- Chat ID가 올바른지 확인하세요
- 봇을 채팅방에 초대했는지 확인하세요
- 인터넷 연결 상태를 확인하세요

### Q4: macOS에서 경로가 인식되지 않아요

**해결 방법:**
- `mac.filepath` 설정이 올바른지 확인하세요
- 홈 디렉토리 경로는 `/Users/사용자명/` 형식이어야 합니다
- 상대 경로 대신 절대 경로를 사용하세요

## 📚 추가 리소스

### 유용한 링크

- [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=utocode.clipsuite)
- [GitHub Token 발급 가이드](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)
- [Telegram Bot 생성 가이드](https://core.telegram.org/bots#creating-a-new-bot)

### 권장 워크플로우

1. **초기 설정**: 기본 클립보드 1-2개로 시작
2. **점진적 확장**: 필요에 따라 클립보드와 기능 추가
3. **팀 공유**: GitHub 동기화로 팀원들과 설정 공유
4. **자동화**: Telegram PostActions로 반복 작업 자동화

## 💡 피드백 및 지원

ClipSuite를 사용하시면서 문제가 발생하거나 개선 아이디어가 있으시다면 언제든지 의견을 보내주세요!

### 버그 리포트 및 기능 제안

- [GitHub Issues](https://github.com/utocode/clipsuite/issues)에서 이슈를 등록해주세요
- 버그 리포트 시 다음 정보를 포함해주시면 도움이 됩니다:
  - 운영체제 및 버전 (Windows 10, macOS 13.0 등)
  - VS Code 버전
  - ClipSuite 버전
  - 재현 가능한 단계
  - 에러 메시지 (있는 경우)

### 기여하기

ClipSuite는 오픈소스 프로젝트입니다. 여러분의 기여를 환영합니다!

- 코드 기여
- 문서 개선
- 번역 작업
- 버그 수정

### 커뮤니티

- 질문과 답변을 공유하세요
- 사용 팁과 노하우를 나눠주세요
- 다른 사용자들과 설정을 공유하세요

## 📄 라이선스

이 프로젝트는 [GNU General Public License v2.0](LICENSE) 라이선스 하에 배포됩니다.

---

**ClipSuite로 여러분의 코딩 효율성을 한 단계 업그레이드하세요!**

생산성 향상의 새로운 경험을 지금 바로 시작하세요. 설치부터 고급 기능까지, ClipSuite는 여러분의 개발 워크플로우를 혁신할 것입니다.

---

*Made with ❤️ by utocode*
