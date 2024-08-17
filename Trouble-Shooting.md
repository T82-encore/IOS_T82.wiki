- **Trouble Shooting**
    - 코드 길이를 줄이냐 파일 개수를 줄이냐 고민
    - 프로젝트 진행중 문제 발생
        - 마이페이지 내 티켓 정보에서 처음 티켓을 누를 시 모달 창에 아무것도 나오지 않는 문제 발생
            
            ![처음 티켓 선택시](https://www.notion.so/SwiftUI-57a87645f3724dd782606fba3725845d?pvs=4#e2bbfc1477e1467aa37a5b5442501752)
            
            처음 티켓 선택시
            
            ![티켓창 닫고 다른 티켓 터치 시](https://prod-files-secure.s3.us-west-2.amazonaws.com/578d99c6-61da-4fd5-a963-c6db1036966c/cdd10c71-4884-45e3-a8e9-6e1c3b04895e/Untitled.png)
            
            티켓창 닫고 다른 티켓 터치 시
            
            - 1차 고민: @State 문제인가? → 문제의 원인이 맞았다!
                - 이런식으로 전달하고자하는 데이터를 ObservableObject를 통해 문제를 해결하는 방안으로 진행 해보자 함
                - MyTicketView의 @State private var showModal, @State private var selectedTicket: MyTicket을 MyTicketViewModel에서 @Published를 선언하고 변경하여 뷰에 적용하니 문제가 해결됨
                - 참고 사이트
                    - https://medium.com/swlh/swiftui-sheets-navigation-bars-and-broken-states-312014ed1a3e
                    - https://zest1923.tistory.com/132
    - SwiftUI 토스 페이먼트 연동
        - PaymentMethodWidget이 화면에 나오지 않는 현상
            
            ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/578d99c6-61da-4fd5-a963-c6db1036966c/987601b6-019b-4458-8e01-08a4a9bdcd71/Untitled.png)
            
        - https://docs.tosspayments.com/guides/v2/payment-widget/integration 에서 제공하는 최신화된 테스트용 키를 사용해야 함
        - 또한 서버키(gsk)와 클라이언트키(gck)가 서로 맞아야 결제가 이루어진다는 것도 새로 알게됨
    - 마이페이지 - 내 티켓 상세정보 리뷰 등록 버튼 구현 문제
        - 리뷰 형식에 맞게 팝업뷰가 나오도록 하기 위해 외부 라이브러리를 사용할 생각이었음 (PopUpView)
        - 적용하는 도중에 레이아웃 관련 문제가 발생
            
            ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/578d99c6-61da-4fd5-a963-c6db1036966c/9201e96f-8a5a-4e0b-a579-02e31a438aa9/Untitled.png)
            
        - 해결 : PopUpView가 버튼에 한정되어 적용되는 것이라고 착각함 → 전체 뷰에서 .popup(isPresented:)을 걸어줌
    - AlamofireDynamic 경로 못 찾음 문제
        - 에러 메시지 → clang: error: no such file or directory: '/Users/anhongbeom/Library/Developer/Xcode/DerivedData/T82-fdfftmohxlomnsdnrthunztocucg/Build/Intermediates.noindex/Previews/iphonesimulator/T82/Products/Debug-iphonesimulator/PackageFrameworks/AlamofireDynamic.framework/AlamofireDynamic'
        - 해결 : 버전 다운 (5.9.1 → 5.8.1), 왜 최신 버전은 적용이 안되는지 추후에 알아보기
    - 외부 어플간의 이동 문제
        - 어플의 결제 이동 버튼을 누르면 토스 어플에서 결제 과정이 이루어지고 결제 과정이 끝나면 본 어플로 돌아와 결제 완료 뷰로 이동이 되어야 하는데 처음 작업 시 토스 어플로 이동시킨 화면으로 되돌아오는 문제 발생
        - 해결 : URL Scheme을 이용하여 결제 완료 뷰의 url을 설정하여 서버에 등록한 뒤 어플을 구동시켜 보니 정상적으로 결제 완료 뷰로 이동됨
    - UserDefaults vs KeyChain
        - 유저의 간단한 정보는 UserDefaults에 저장하고 민감한 정보는 KeyChain에 저장해야 할 듯 → 일단 UserDefaults에 유저정보(로그인 정보) 저장하고 고도화할 때 KeyChain에 옮기는 걸로 결정
    - environmentObject 부모 뷰 주입 문제
        - Thread 1: Fatal error: No ObservableObject of type PaymentViewModel found. A View.environmentObject(_:) for PaymentViewModel may be missing as an ancestor of this view. 에러 발생
        - 자식 뷰(NavigationView로 연결된 뷰 포함)에 environmentObject 선언시 부모 뷰에 자식 뷰 컴포넌트 끝에 .environmentObject()를 추가해야 함
    - 토스 결제 완료 후 서버에서 URLScheme 으로 결제 완료 뷰를 리턴해서 다시 어플로 되돌아 올 때 PaymentViewModel 초기화 문제 (결제 금액이 초기값인 0원으로 출력됨)
        - 결제 구조 수정 : 결제 전 뷰 → 결제 진행 뷰 → 토스 결제 → 결제 진행 뷰 → 결제 완료 뷰
        - 즉, 결제 완료 시 결제 완료 뷰가 아닌 결제 진행 중 뷰로 되돌아와서 PayementViewModel을 받은 뒤 결제 완료 뷰로 이어지게 수정하니 정상적으로 결제 가격이 나타나게 됨
    - Push Notification 관련
        - 처음에는 FCM으로 공연 시작 시간이 다가오면 알림을 보낼 계획 → 굳이 서버에서 받은 시간 정보를 다시 서버를 통해 알림을 받아올 필요가 있을까?
        - 처음 구매한 티켓을 받아올 때 UserDefaults로 공연 시작 시간을 저장 → UserNotification(Local Notification) 으로 공연 시간 전에 알림을 띄우는 방식으로 변경
    - FCM 어플을 재실행 할 때 FCM 토큰이 안바뀌는 이슈
        - info.plist에 있는 "FirebaseAppDelegateProxyEnabled" 를 no로 설정하면 swizzling이 disabled이 됨
        - swizzling : 런타임일때 어떤 메서드를 다른 메서드로 바꾸는 것