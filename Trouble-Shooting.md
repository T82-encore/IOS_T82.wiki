### - 티켓 상세정보 처음 접근 시 데이터 불러오기 이슈

<img src="https://github.com/user-attachments/assets/379a9577-c1f4-4fc7-b8db-44f3cbd1cba8" alt="" width="200" style="height:auto;"> 티켓 상세정보 처음 접근 시 -> 아무 정보가 불러와지지 않는다

<img src="https://github.com/user-attachments/assets/fc0b31e2-526e-496a-8c96-b84bb85bea6e" alt="" width="200" style="height:auto;"> 티켓창 닫고 다른 티켓 터치 -> 정상적인 티켓 정보가 보인다


- 1차 고민: @State 문제인가? → 문제의 원인이 맞았다!

    - 이런식으로 전달하고자하는 데이터를 ObservableObject으로 대체해보기로 했다.
    - MyTicketView의 `@State private var showModal`, `@State private var selectedTicket: MyTicket`을 `MyTicketViewModel`에서 `@Published`를 선언하고 변경하여 뷰에 적용하니 문제가 해결되었다.
    - 참고 사이트
        - [SwiftUI Sheets, Navigation Bars and Broken States](https://medium.com/swlh/swiftui-sheets-navigation-bars-and-broken-states-312014ed1a3e)
        - [SwiftUI 상태 관리](https://zest1923.tistory.com/132)

### - SwiftUI 토스 페이먼트 연동 관련 이슈

- PaymentMethodWidget이 화면에 나오지 않는 현상

<img src="https://github.com/user-attachments/assets/0dbd06a1-38ae-41e3-a546-3faca58c36ab" alt="" width="200" style="height:auto;">

- [Toss Payments Integration Guide](https://docs.tosspayments.com/guides/v2/payment-widget/integration)에서 제공하는 최신화된 테스트용 키를 사용해야 정상적으로 동작되었다.
- 또한 서버키(gsk)와 클라이언트키(gck)가 서로 맞아야 결제가 이루어진다는 것도 새로 알게되었다.
- 토스 결제 완료 후 서버에서 URLScheme 으로 결제 완료 뷰를 리턴해서 다시 어플로 되돌아 올 때 PaymentViewModel 초기화 문제 (결제 금액이 초기값인 0원으로 출력됨)
    - 결제 구조 수정 : 결제 전 뷰 → 결제 진행 뷰 → 토스 결제 → 결제 진행 뷰 → 결제 완료 뷰
    - 즉, 결제 완료 시 결제 완료 뷰가 아닌 결제 진행 중 뷰로 되돌아와서 PayementViewModel을 받은 뒤 결제 완료 뷰로 이어지게 수정하니 정상적으로 결제 가격이 나타나게 되었다.

### - 내 티켓 상세정보 리뷰 등록 버튼 구현 문제

- 리뷰 형식에 맞게 팝업 뷰가 나오도록 하기 위해 외부 라이브러리를 사용할 생각이었다. (PopUpView 사용)
- 그러나 적용하는 도중에 레이아웃 관련 문제가 발생했다.

<img src="https://github.com/user-attachments/assets/5eafc579-304c-4875-9c80-fec0ca73ae74" alt="" width="200" style="height:auto;">

- 해결 : PopUpView가 버튼에 한정되어 적용되는 것이라고 착각했다 → MyTicketDetailView에서 리뷰 버튼이 아닌 ZStack View에서 `.popup(isPresented:)`을 걸어주니 레이아웃 충돌문제가 해결되었다.

```swift
        ZStack {
            Image("myticketDetail")
                .resizable()
                .scaledToFit()
                .shadow(radius: 6, x: 0, y: 5)
                .padding()
            VStack {
                
                AsyncImage(url: URL(string: ticket.qrCodeUrl ?? ""))
                    .frame(width: 300, height: 300)
                    .foregroundColor(.white)
                    .padding()
                
                Text(ticket.sectionName + "구역")
                    .font(.title2)
                    .padding()
                
                Text("\(ticket.rowNum)열 \(ticket.columnNum)번")
                    .font(.title2)
                    .padding()
                
                HStack {
                    Button(
                        action: {
                            myTicketViewModel.reviewAlert.toggle()
                        },
                        label: {
                            Text("리뷰 등록")
                                .font(.title3)
                                .foregroundColor(.white)
                                .padding()
                        }
                    )
                    .background(Color.customRed)
                    .clipShape(Capsule())
                    .padding()
                    
                    Button(
                        action: {
                            myTicketViewModel.refundAlert.toggle()
                        },
                        label: {
                            Text("환불 신청")
                                .font(.title3)
                                .foregroundColor(.white)
                                .padding()
                        }
                    )
                    .background(Color.customRed)
                    .clipShape(Capsule())
                    .padding()
                }
            }
        }
        
        // 리뷰 팝업
        .popup(isPresented: $myTicketViewModel.reviewAlert) {
            MyReviewFloatingView(
                myTicketViewModel: myTicketViewModel,
                reviewViewModel: reviewViewModel,
                isPresented: $myTicketViewModel.reviewAlert,
                eventInfoId: ticket.eventInfoId)
        } customize: {
            $0
                .type(.toast)
                .position(.center)
                .appearFrom(.leftSlide)
                .animation(.spring)
                .closeOnTap(false)
        }
```

### - AlamofireDynamic 경로 못 찾음 문제

- 에러 메시지 → `clang: error: no such file or directory: '/Users/anhongbeom/Library/Developer/Xcode/DerivedData/T82-fdfftmohxlomnsdnrthunztocucg/Build/Intermediates.noindex/Previews/iphonesimulator/T82/Products/Debug-iphonesimulator/PackageFrameworks/AlamofireDynamic.framework/AlamofireDynamic'`

- 해결 : 버전 다운 (5.9.1 → 5.8.1), 왜 최신 버전은 적용이 안되는지 추후에 알아보기
- 참조 깃허브 이슈: https://github.com/Alamofire/Alamofire/issues/3807 

### - 외부 어플간의 이동 관련 이슈

- 어플의 결제 이동 버튼을 누르면 토스 어플에서 결제 과정이 이루어지고 결제 과정이 끝나면 본 어플로 돌아와 결제 완료 뷰로 이동이 되어야 하는데 기존 뷰로 다시 되돌아오는 문제가 발생했다.
- 해결 : URL Scheme을 이용하여 결제 완료 뷰의 url을 설정하여 서버에 등록한 뒤 어플을 구동시켜 보니 정상적으로 결제 완료 뷰로 이동되었다.
- 이후 : ContentView에 ViewRouter를 설정해서 결제 완료 뷰의 url을 설정했다.

### - UserDefaults vs KeyChain 고민 이슈

- 유저의 간단한 정보는 UserDefaults에 저장하고 민감한 정보는 KeyChain에 저장해야 할 듯 
  → 일단 UserDefaults에 유저정보(로그인 정보) 저장하고 고도화할 때 KeyChain에 옮기는 걸로 결정했다

### - environmentObject 부모 뷰 주입 관련 이슈

- 에러 메시지 → `Thread 1: Fatal error: No ObservableObject of type PaymentViewModel found. A View.environmentObject(_:) for PaymentViewModel may be missing as an ancestor of this view.`
- 자식 뷰(NavigationView로 연결된 뷰 포함)에 environmentObject 선언시 부모 뷰에 자식 뷰 컴포넌트 끝에 `.environmentObject()`를 추가해야 한다.

### - FCM 어플을 재실행 할 때 FCM 토큰이 안바뀌는 이슈

- `info.plist`에 있는 `"FirebaseAppDelegateProxyEnabled"` 를 `no`로 설정하면 swizzling이 disabled 되면서 어플을 재설치하면 FCM 토큰이 재설정된다.
- swizzling : 런타임일때 어떤 메서드를 다른 메서드로 바꾸는 것

### - 비밀번호 정책 관련 이슈

- 특수문자 기준은 단순하게 `.isSymbol` 유무로 설정하였으나 여러 특수문자 중 하나인 '@'가 Symbol에 포함되지 않아서 '@'을 입력해도 비밀번호 경고문이 사라지지 않는 이슈가 발생했다.
```swift
import Foundation

struct Validation {
    
    static func validatePassword(_ password: String) -> String {
        if password.count < 8 {
            return "비밀번호는 최소 8자 이상이어야 합니다."
        }
        else if !password.contains(where: { $0.isLetter }) {
            return "비밀번호는 하나 이상의 문자를 포함해야 합니다."
        }
        else if !password.contains(where: { $0.isNumber }) {
            return "비밀번호는 하나 이상의 숫자를 포함해야 합니다."
        }
        else if !password.contains(where: { $0.isSymbol }) {
            return "비밀번호는 하나 이상의 특수문자를 포함해야 합니다."
        } else {
            return ""
        }
    }
    
    static func validatePasswordCheck(password: String, passwordCheck: String) -> String {
        if password != passwordCheck {
            return "비밀번호가 일치하지 않습니다."
        }else{
            return ""
        }
    }
}
```
- 해결: 다른 어플 회원가입 과정을 살펴보니 (!,@,#,$,%,^,&) 문자만 가능하게 설정한 것을 보고 이와 같이 정책을 수정하기로 결정했다.
```swift
import Foundation

struct Validation {
    
    static func validatePassword(_ password: String) -> String {
        if password.count < 8 {
            return "비밀번호는 최소 8자 이상이어야 합니다."
        }
        else if !password.contains(where: { $0.isLetter }) {
            return "비밀번호는 하나 이상의 문자를 포함해야 합니다."
        }
        else if !password.contains(where: { $0.isNumber }) {
            return "비밀번호는 하나 이상의 숫자를 포함해야 합니다."
        }
        else if !password.contains(where: { $0 == "!" || $0 == "@" || $0 == "#" || $0 == "$" || $0 == "%" || $0 == "^" || $0 == "&"}) {
            return "비밀번호는 하나 이상의 특수문자(!,@,#,$,%,^,&)를 포함해야 합니다."
        } else {
            return ""
        }
    }
    
    static func validatePasswordCheck(password: String, passwordCheck: String) -> String {
        if password != passwordCheck {
            return "비밀번호가 일치하지 않습니다."
        }else{
            return ""
        }
    }
}
```


### - 버전 업데이트 알림 이슈

- 현재 버전과 TestFilght에 올라와 있는 최신버전과 비교해서 업데이트 알림을 띄우는 기능을 고안
- TestFlight에서는 어플의 최신 버전을 App Store Connect Api를 이용해서 가져오지 못함
- 어플의 최신 빌드 번호를 불러오는 것은 가능해서 현재 어플의 빌드 번호를 비교해서 업데이트 알림을 띄우게끔 설정했다.
```java
    @Override
    public Boolean handleVersionCheck(VersionRequest versionRequest) {
        try {
            Version version = checkAndSaveVersion(versionRequest);
            if (versionRequest.currentVersion().compareTo(version.getLatestVersion()) < -3) {
                return false; // 강제 업데이트 필요
            } else if (versionRequest.currentVersion().compareTo(version.getLatestVersion()) <= -1) {
                return true; // 선택 업데이트 필요
            } else {
                return null; // 업데이트 필요 없음
            }
        } catch (Exception e) {
            throw new RuntimeException("최신 버전을 불러올 수 없습니다.", e);
        }
    }

    private Version checkAndSaveVersion(VersionRequest versionRequest) throws UnsupportedEncodingException {
        try {
            String latestVersion = getLatestTestFlightVersion(versionRequest.appId());
            boolean forceUpdate = versionRequest.currentVersion().compareTo(minimumSupportedVersion) < 0;

            Version version = Version.builder()
                    .latestVersion(latestVersion)
                    .minimumSupportedVersion(minimumSupportedVersion)
                    .forceUpdate(forceUpdate)
                    .build();

            return saveVersionInfo(version);
        } catch (Exception e) {
            log.info("버전 확인 및 저장 중 오류 발생: " + e.getMessage());
            throw e;
        }
    }

    public String getLatestTestFlightVersion(String appId) throws UnsupportedEncodingException {
        String token = jwtTokenProvider.createToken();

        String url = "https://api.appstoreconnect.apple.com/v1/builds?filter[app]=" + appId + "&sort=-uploadedDate";

        HttpHeaders headers = new HttpHeaders();
        headers.set("Authorization", "Bearer " + token);
        headers.set("Content-Type", "application/json");

        HttpEntity<String> entity = new HttpEntity<>(headers);

        try {
            ResponseEntity<String> response = restTemplate.exchange(url, HttpMethod.GET, entity, String.class);
            log.info("Response Status Code: " + response.getStatusCode());
            log.info("Response Body: " + response.getBody());
            return extractLatestAppVersion(response.getBody());
        } catch (HttpClientErrorException e) {
            log.info("HTTP Status Code: " + e.getStatusCode());
            log.info("Response Body: " + e.getResponseBodyAsString());
            throw e;
        } catch (Exception e) {
            log.info("예상치 못한 오류 발생: " + e.getMessage());
            throw e;
        }
    }

    private String extractLatestAppVersion(String responseBody) {
        ObjectMapper objectMapper = new ObjectMapper();
        try {
            JsonNode rootNode = objectMapper.readTree(responseBody);
            JsonNode dataNode = rootNode.path("data");
            if (dataNode.isArray() && dataNode.size() > 0) {
                JsonNode firstBuild = dataNode.get(0);
                return firstBuild.path("attributes").path("version").asText();
            }
        } catch (IOException e) {
            log.info("오류 발생: " + e.getMessage());
        }
        return null;
    }

    private Version saveVersionInfo(Version version) {
        return versionRepository.save(version);
    }
```


### - 어플 내 LifeCycle 고민

- 좌석 선택 뷰에서 다른 유저가 이미 선택한(결제는 안 한 상태) 좌석을 고를 때 경고 alert처리 시점 고민
  - 자리 선택 다음 뷰인 결제 정보 확인 뷰가 onAppear일때 좌석의 선택여부를 확인해서 이미 선택한 좌석이면 선택 실패 alert를 띄우고 이전 뷰로 되돌아가게 끔 설정했다.
- 어플을 처음 설치 시 Push 알림 권한 요청 시점 설정
  - 다른 어플들을 살펴보니 어플 실행 시 권한 요청을 불러오는데 T82어플은 로그인 성공이 되어야 서비스를 이용할 수 있는 구조이다.
  - 따라서 알림 권한 요청을 로그인 화면이 아닌 로그인 성공 시 이동하는 메인 뷰에서 onAppear상태일 때 알림 권한을 요청하도록 구현했다.





