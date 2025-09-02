## 🧭 도입 배경

실시간 면접 연습 서비스를 개발하면서 WebSocket을 통한 **실시간 통신이 핵심 기능**이었습니다. 하지만 실제 사용자 테스트를 진행하면서 예상치 못한 문제들이 발생했습니다.

사용자가 연결이 끊기면 **면접을 처음부터 다시 시작해야 했습니다.**
이 문제는 새 탭 접근이나 페이지 새로고침뿐 아니라, Wi-Fi 불안정, 네트워크 변경 및 장애 등 다양한 상황에서 발생했습니다.

특히 면접 도중 이런 문제가 발생하면 **진행 상황이 모두 초기화**되어 **사용자 경험이 크게 저하**되었고, 이를 해결하기 위해 **안정적인 재연결 시스템**을 도입할 필요가 있었습니다.


## 🎯 고민: 재연결 시 상태 복구 문제    

<img width="1849" height="1253" alt="1" src="" />
<img width="1856" height="850" alt="2" src="" />
<img width="1849" height="1365" alt="3" src="" />
<img width="1849" height="1275" alt="4" src="" />


<img src="https://github.com/user-attachments/assets/ba1e2245-83d3-4fdd-9a92-2c4eb6799b98" width="80%" />

<img src="https://github.com/user-attachments/assets/0ad25900-babe-4122-b6cb-726fdf017e81" width="80%" />

사용자가 **새로고침, 네트워크 장애, 새 탭 접근** 등으로 재접속했을 때 **"어디까지 진행했는지"** 알려줘야 면접을 이어갈 수 있습니다.

기존에는 연결이 끊어지면 모든 진행 상황이 초기화되어 처음부터 다시 시작해야 했습니다.    

또한 같은 사용자가 **새 탭을 열어서 접속**하면 기존 사용자가 방에 있다는 이유로 **새로운 연결을 차단**하도록 구현되어 있어서, **기존 연결이 예상치 못하게 끊어져서 새로운 탭으로 재연결**해야 하는 상황에서도 문제가 발생했습니다.    

이를 해결하기 위해 **상태 저장과 중복 접속 관리 메커니즘**을 도입했습니다.

## 🛠️ 해결 방법    

<img src="https://github.com/user-attachments/assets/46b6b8a3-2413-4289-8e48-56f6f1c17968" width="80%" />

<img src="https://github.com/user-attachments/assets/ca535bcc-26ad-4217-9cfa-689dfb2c24bc" width="80%" />

### 1. 사용자 상태 저장소
- 각 사용자의 **마지막 중요 이벤트**를 메모리에 저장
- 재연결 시 저장된 이벤트를 **재전송하여 끊어진 지점부터 면접을 이어갈 수 있도록** 구현
- 메모리 효율을 위해 "답변 녹음 시작", "답변 제출 중" 같은 **임시 상태는 필터링**하고 **핵심 이벤트만 선별적으로 저장**

### 2. 중복 접속 우선 처리
- 중복 접속 감지 시 **새 연결을 우선시하는 로직** 추가
- **새로운 접속이 발생**하더라도 사용자가 **이전 세션의 상태를 그대로 유지하며 서비스를 계속 이용** 가능

## 📱 개선 결과

### 새로고침
<div align="center" style="margin: 20px 0;">
  <h4 style="color: #e74c3c; margin-bottom: 10px;">🔴 Before</h4>
  <img src="uploads/824fd552753c85634b46807c4b1ec64d/Adobe_Express_-_새로고침_최종__online-video-cutter.com_.gif" width="60%" style="border-radius: 8px; margin-bottom: 30px;" />

<h4 style="color: #27ae60; margin-bottom: 10px;">🟢 After</h4>
<img src="uploads/f9ec032c79d52d8095571e05860c3fe0/Adobe_Express_-_새로고침__online-video-cutter.com_.gif" width="60%" style="border-radius: 8px;" />
</div>

### 네트워크 변경
<div align="center" style="margin: 20px 0;">
  <h4 style="color: #e74c3c; margin-bottom: 10px;">🔴 Before</h4>
  <img src="uploads/030119432ec7600ce000cd66ab7e98bf/Adobe_Express_-_네트워크_변경_최종.gif" width="60%" style="border-radius: 8px; margin-bottom: 30px;" />

<h4 style="color: #27ae60; margin-bottom: 10px;">🟢 After</h4>
<img src="uploads/36dfd84ef2bb551a100b4b3bfe4db0aa/Adobe_Express_-_네트워크_변경__online-video-cutter.com_.gif" width="60%" style="border-radius: 8px;" />
</div>

### 중복 탭 접근
<div align="center" style="margin: 20px 0;">
  <h4 style="color: #e74c3c; margin-bottom: 10px;">🔴 Before</h4>
  <img src="uploads/22ea9cb4651ca8b9e19b736880bd4376/Adobe_Express_-_동시에_두_탭_최종-uwriomb6iibcumf3gwhtkutdxa.gif" width="60%" style="border-radius: 8px; margin-bottom: 30px;" />

<h4 style="color: #27ae60; margin-bottom: 10px;">🟢 After</h4>
<img src="uploads/5a0c0f2ecfcdf7f786f83f8910d2aed4/Adobe_Express_-_중복_탭__online-video-cutter.com_.gif" width="60%" style="border-radius: 8px;" />
</div>


## 🚀 향후 개선 방향

### 단일 세션 보장 메커니즘
현재는 중복 접속 감지만 구현되어 있지만, 향후에는 **기존 탭에 명시적으로 연결 해제 메시지**를 전송하는 기능을 추가할 예정입니다.

이를 통해 **사용자별 단일 세션 보장**과 **면접 진행 탭의 명확한 구분**이 가능해지며, 최종적으로 **하나의 탭에서만 면접이 진행되는 환경**을 구축할 수 있습니다.

### 서버 다중화 대응
현재는 단일 서버 환경이지만, 향후 서비스 확장 시에는 **Redis를 통한 세션 정보 공유**를 고려할 수 있습니다.

사용자가 재연결할 때 다른 서버로 라우팅되어도 동일한 상태를 유지할 수 있도록 해야 하며, 서버 간 실시간 상태 동기화를 위한 **메시지 브로커** 도입도 고려해볼 수 있습니다.

이를 통해 실시간 면접 데이터가 모든 서버에서 일관되게 관리되어 **어느 서버에 접속하더라도 끊김없는 서비스**를 제공할 수 있습니다.

### 더 정교한 상태 관리
현재는 핵심 이벤트만 저장하지만, **"답변 녹음 중", "AI 분석 대기", "질문 선택 중" 같은 세부 상태까지 추적**하면 더 정밀한 재연결이 가능합니다.

이를 통해 사용자가 정확히 어느 단계에서 끊어졌는지 파악할 수 있고, **타임스탬프 기반 상태 만료** 기능으로 오래된 세션을 자동 정리할 수도 있습니다.    
   