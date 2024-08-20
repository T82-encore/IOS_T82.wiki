# **Trouble Shooting**

### - 티켓 상세정보 처음 접근 시 데이터 불러오기 이슈

<img src="https://github.com/user-attachments/assets/379a9577-c1f4-4fc7-b8db-44f3cbd1cba8" alt="처음 티켓 선택 시" width="200" style="height:auto;"> 티켓 상세정보 처음 접근 시

![티켓창 닫고 다른 티켓 터치 시](https://prod-files-secure.s3.us-west-2.amazonaws.com/578d99c6-61da-4fd5-a963-c6db1036966c/cdd10c71-4884-45e3-a8e9-6e1c3b04895e/Untitled.png)

- 1차 고민: @State 문제인가? → 문제의 원인이 맞았다!

    - 이런식으로 전달하고자하는 데이터를 ObservableObject으로 대체해보기로 했다.
    - MyTicketView의 `@State private var showModal`, `@State private var selectedTicket: MyTicket`을 `MyTicketViewModel`에서 `@Published`를 선언하고 변경하여 뷰에 적용하니 문제가 해결되었다.
    - 참고 사이트
        - [SwiftUI Sheets, Navigation Bars and Broken States](https://medium.com/swlh/swiftui-sheets-navigation-bars-and-broken-states-312014ed1a3e)
        - [SwiftUI 상태 관리](https://zest1923.tistory.com/132)

### - SwiftUI 토스 페이먼트 연동 관련 이슈

- PaymentMethodWidget이 화면에 나오지 않는 현상

![동의체크 위에 위젯이 안나온다!](https://prod-files-secure.s3.us-west-2.amazonaws.com/578d99c6-61da-4fd5-a963-c6db1036966c/987601b6-019b-4458-8e01-08a4a9bdcd71/Untitled.png)

- [Toss Payments Integration Guide](https://docs.tosspayments.com/guides/v2/payment-widget/integration)에서 제공하는 최신화된 테스트용 키를 사용해야 정상적으로 동작되었다.
- 또한 서버키(gsk)와 클라이언트키(gck)가 서로 맞아야 결제가 이루어진다는 것도 새로 알게되었다.
- 토스 결제 완료 후 서버에서 URLScheme 으로 결제 완료 뷰를 리턴해서 다시 어플로 되돌아 올 때 PaymentViewModel 초기화 문제 (결제 금액이 초기값인 0원으로 출력됨)
    - 결제 구조 수정 : 결제 전 뷰 → 결제 진행 뷰 → 토스 결제 → 결제 진행 뷰 → 결제 완료 뷰
    - 즉, 결제 완료 시 결제 완료 뷰가 아닌 결제 진행 중 뷰로 되돌아와서 PayementViewModel을 받은 뒤 결제 완료 뷰로 이어지게 수정하니 정상적으로 결제 가격이 나타나게 되었다.

### - 마이페이지 - 내 티켓 상세정보 리뷰 등록 버튼 구현 문제

- 리뷰 형식에 맞게 팝업뷰가 나오도록 하기 위해 외부 라이브러리를 사용할 생각이었다. (PopUpView)
- 그러나 적용하는 도중에 레이아웃 관련 문제가 발생했다.

![티켓 상세정보 뷰](https://prod-files-secure.s3.us-west-2.amazonaws.com/578d99c6-61da-4fd5-a963-c6db1036966c/9201e96f-8a5a-4e0b-a579-02e31a438aa9/Untitled.png)

- 해결 : PopUpView가 버튼에 한정되어 적용되는 것이라고 착각했다 → 전체 뷰에서 `.popup(isPresented:)`을 걸어주니 해결되었다.

### - AlamofireDynamic 경로 못 찾음 문제

- 에러 메시지 → `clang: error: no such file or directory: '/Users/anhongbeom/Library/Developer/Xcode/DerivedData/T82-fdfftmohxlomnsdnrthunztocucg/Build/Intermediates.noindex/Previews/iphonesimulator/T82/Products/Debug-iphonesimulator/PackageFrameworks/AlamofireDynamic.framework/AlamofireDynamic'`
- 해결 : 버전 다운 (5.9.1 → 5.8.1), 왜 최신 버전은 적용이 안되는지 추후에 알아보기

### - 외부 어플간의 이동 관련 이슈

- 어플의 결제 이동 버튼을 누르면 토스 어플에서 결제 과정이 이루어지고 결제 과정이 끝나면 본 어플로 돌아와 결제 완료 뷰로 이동이 되어야 하는데 기존 뷰로 다시 되돌아오는 문제가 발생했다.
- 해결 : URL Scheme을 이용하여 결제 완료 뷰의 url을 설정하여 서버에 등록한 뒤 어플을 구동시켜 보니 정상적으로 결제 완료 뷰로 이동되었다.
- 이후 : ContentView에 ViewRouter를 설정해서 결제 완료 뷰의 url을 설정했다.

### - UserDefaults vs KeyChain 고민 이슈

- 유저의 간단한 정보는 UserDefaults에 저장하고 민감한 정보는 KeyChain에 저장해야 할 듯 
  → 일단 UserDefaults에 유저정보(로그인 정보) 저장하고 고도화할 때 KeyChain에 옮기는 걸로 결정했다

### - environmentObject 부모 뷰 주입 관련 이슈

- `Thread 1: Fatal error: No ObservableObject of type PaymentViewModel found. A View.environmentObject(_:) for PaymentViewModel may be missing as an ancestor of this view.` 에러 발생
- 자식 뷰(NavigationView로 연결된 뷰 포함)에 environmentObject 선언시 부모 뷰에 자식 뷰 컴포넌트 끝에 `.environmentObject()`를 추가해야 한다.

### - FCM 어플을 재실행 할 때 FCM 토큰이 안바뀌는 이슈

- `info.plist`에 있는 `"FirebaseAppDelegateProxyEnabled"` 를 `no`로 설정하면 swizzling이 disabled 되면서 어플을 재설치하면 FCM 토큰이 재설정된다.
- swizzling : 런타임일때 어떤 메서드를 다른 메서드로 바꾸는 것

### - 비밀번호 정책 관련 이슈

- 특수문자 기준은 단순하게 `.isSymbol` 유무로 설정 → 여러 특수문자 중 하나인 '@'가 Symbol에 포함되지 않아서 '@'을 입력해도 비밀번호 경고문이 사라지지 않는 이슈가 발생했다.
- 다른 어플 회원가입 과정을 살펴보니 (!,@,#,$,%,^,&) 문자만 가능하게 설정한 것을 보고 이와 같이 정책을 수정하기로 결정했다.

### - 버전 업데이트 알림 이슈

- 현재 버전과 TestFilght에 올라와 있는 최신버전과 비교해서 업데이트 알림을 띄우는 기능을 고안
- TestFlight에서는 어플의 최신 버전을 App Store Connect Api를 이용해서 가져오지 못함
- 어플의 최신 빌드 번호를 불러오는 것은 성공해서 현재 어플의 빌드 번호를 비교해서 업데이트 알림을 띄우게끔 설정했다.

### - 어플 생명주기 고민 이슈
- 좌석 선택 뷰에서 다른 유저가 이미 선택한(결제는 안 한 상태) 좌석을 고를 때 경고 alert처리 시점 고민
> - 자리 선택 다음 뷰인 결제 정보 확인 뷰가 onAppear일때 좌석의 선택여부를 확인해서 이미 선택한 좌석이면 선택 실패 alert를 띄우고 이전 뷰로 되돌아가게 끔 설정했다.



