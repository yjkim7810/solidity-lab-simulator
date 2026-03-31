# 🚀 Solidity Lab Simulator: HelloWorld & HelloNumber

블록체인 수업 5주차 실습용으로 제작된 **웹 기반 Solidity 시뮬레이터**입니다. Remix IDE의 핵심 기능을 브라우저 환경에서 재현하여, 별도의 설치 없이 Solidity 코딩, 컴파일, 배포 및 트랜잭션 과정을 체험할 수 있습니다.

## 🌟 주요 기능

- **실시간 코드 에디터**: Solidity 구문 하이라이팅, 줄 번호, 자동 저장 기능.
- **가상 블록체인 엔진(VM)**: 5개의 테스트 계정(각 100 ETH), 가스비 소모, 블록 생성 시뮬레이션.
- **정규식 기반 코드 파서**: 작성한 코드를 분석하여 변수와 함수를 동적으로 인터랙션 패널에 생성.
- **상태 변수 시각화**: 컨트랙트 저장소(Storage)의 데이터 변화를 실시간 모니터링 및 애니메이션 효과 제공.
- **고급 콘솔 시스템**: 모든 액션에 대한 타임스탬프와 상세 로그 제공 (컴파일 성공, 트랜잭션 해시 등).
- **진행률 추적**: 각 실습 단계(탭)의 완료 여부를 브라우저 로컬 저장소에 기록.

## 📚 실습 커리큘럼 (Lab 1)

1. **HelloWorld (기본)**: `public` 키워드를 사용한 상태 변수 선언과 자동 getter 함수 이해.
2. **HelloWorld (확장)**: `private` 변수 캡슐화와 `view` 함수를 통한 데이터 읽기/쓰기 제어.
3. **HelloNumber (도전)**: `int` 타입 활용 및 직접 getter/setter 함수를 설계하는 도전과제 수행.

## ⌨️ 키보드 단축키

| 단축키 | 기능 |
|--------|------|
| `1` | Lab 1 실습 페이지로 즉시 이동 |
| `Escape` | 런처(메인) 페이지로 복귀 / 모달 닫기 |
| `Ctrl + Enter` | 현재 작성 중인 코드 컴파일 |
| `Ctrl + Shift + D` | 컴파일된 컨트랙트 가상 배포 |
| `Ctrl + \`` | 하단 터미널 콘솔 토글 |
| `Ctrl + /` | 단축키 도움말 모달 표시 |

## 🛠 기술 스택

- **Frontend**: HTML5, CSS3 (Neon Dark Theme)
- **Script**: Vanilla JavaScript (ES6+)
- **Graphics**: HTML5 Canvas API (배경 파티클 시스템)
- **Data**: Browser LocalStorage API

## 🚀 시작하기

1. 이 저장소를 클론(Clone)합니다.
   ```bash
   git clone [https://github.com/yjkim7810/solidity-lab-simulator.git](https://github.com/yjkim7810/solidity-lab-simulator.git)