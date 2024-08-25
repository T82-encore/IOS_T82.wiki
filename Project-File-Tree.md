```swift
.
├── App
│   ├── AppDelegate.swift
│   ├── ContentView.swift
│   ├── T82App.swift
│   ├── LaunchScreen.storyboard
│   └── ViewRouter.swift
├── Component
│   ├── Button
│   │   └── TicketingProcessBtn.swift
│   ├── NavigationBar
│   │   ├── CustomNavigationBar.swift
│   │   └── NavigationBtnType.swift
│   ├── TabView
│   │   ├── CustomTabBarBtn.swift
│   │   └── CustomTabBarView.swift
│   └── WebView
│       └── WebView.swift
├── Core
│   ├── Extension
│   │   ├── Color+extensions.swift
│   │   ├── Date+Extensions.swift
│   │   └── Format+Extensions.swift
│   ├── Network
│   │   ├── Api
│   │   │   ├── ContentsApi.swift
│   │   │   ├── ContentsDetailApi.swift
│   │   │   ├── PaymentApi.swift
│   │   │   ├── ReviewApi.swift
│   │   │   ├── SeatApi.swift
│   │   │   ├── TicketApi.swift
│   │   │   ├── UserApi.swift
│   │   │   └── VersionCheckApi.swift
│   │   ├── Config.swift
│   │   └── Dto
│   │       ├── LoginResponse.swift
│   │       ├── SignUpResponse.swift
│   │       ├── VersionResponse.swift
│   │       └── WaitingStatusResponse.swift
│   └── Service
│       ├── FaceIDAuthenticator.swift
│       ├── PasswordValidation.swift
│       └── SocialLogin.swift
├── Feature
│   ├── Event
│   │   ├── EventTabInfo.swift
│   │   ├── EventTabView.swift
│   │   ├── EventView.swift
│   │   ├── FirstComesEvent
│   │   │   ├── FirstEventCouponView.swift
│   │   │   └── FirstEventCouponViewModel.swift
│   │   └── PedometerEvent
│   │       ├── PedometerEventView.swift
│   │       └── PedometerEventViewModel.swift
│   ├── Login
│   │   ├── LoginBtn.swift
│   │   ├── LoginView.swift
│   │   ├── LoginViewModel.swift
│   │   ├── SignUpBtn.swift
│   │   └── VersionCheckViewModel.swift
│   ├── Main
│   │   ├── Genre.swift
│   │   ├── GenreRankingSectionView.swift
│   │   ├── MainView.swift
│   │   ├── MainViewModel.swift
│   │   └── SectionView.swift
│   ├── MyPage
│   │   ├── MyFavorite
│   │   │   ├── MyFavoriteView.swift
│   │   │   └── MyFavoriteViewModel.swift
│   │   ├── MyInfoEdit
│   │   │   ├── MyInfoEditingView.swift
│   │   │   └── MyInfoEditingViewModel.swift
│   │   ├── MyPageTabInfo.swift
│   │   ├── MyPageTabView.swift
│   │   ├── MyPageView.swift
│   │   ├── MyReview
│   │   │   ├── MyReviewView.swift
│   │   │   └── MyReviewViewModel.swift
│   │   └── MyTicket
│   │       ├── MyRefundFloatingView.swift
│   │       ├── MyReviewFloatingView.swift
│   │       ├── MyTicketDetailView.swift
│   │       ├── MyTicketView.swift
│   │       └── MyTicketViewModel.swift
│   ├── Payment
│   │   ├── BeforePayment
│   │   │   ├── CouponList
│   │   │   │   ├── CouponListView.swift
│   │   │   │   └── CouponListViewModel.swift
│   │   │   ├── PaymentInProgressView.swift
│   │   │   ├── PaymentPerTicket.swift
│   │   │   ├── PaymentPrice.swift
│   │   │   ├── PaymentSelection.swift
│   │   │   └── PaymentView.swift
│   │   ├── CompletePayment
│   │   │   ├── CompletePrice.swift
│   │   │   ├── PaymentCompleteView.swift
│   │   │   └── PaymentFailureView.swift
│   │   └── PaymentViewModel.swift
│   ├── Reservation
│   │   ├── EventComments
│   │   │   ├── EventCommentReplyView.swift
│   │   │   ├── EventCommentView.swift
│   │   │   └── EventCommentViewModel.swift
│   │   ├── ReservationView.swift
│   │   └── ReservationViewModel.swift
│   ├── Search
│   │   ├── SearchResultsView.swift
│   │   └── SearchViewModel.swift
│   ├── SeatSelect
│   │   ├── SeatsInfo.swift
│   │   ├── SeatsPrice.swift
│   │   ├── SeatsViewModel.swift
│   │   ├── SelectSeatView.swift
│   │   └── WaitingQueueView.swift
│   ├── SignUp
│   │   ├── ImagePicker.swift
│   │   ├── SignUpView.swift
│   │   └── SignUpViewModel.swift
│   └── SubCategory
│       ├── SubCategoryView.swift
│       └── SubCategoryViewModel.swift
├── Model
│   ├── Auth
│   │   └── User.swift
│   ├── Contents
│   │   ├── ContentsDetail.swift
│   │   ├── DiscountedContents.swift
│   │   ├── EventsByDate.swift
│   │   └── MainContents.swift
│   ├── Event
│   │   ├── CouponEvent.swift
│   │   └── Pedometer.swift
│   ├── MyPage
│   │   ├── MyFavorites.swift
│   │   ├── MyInfo.swift
│   │   └── MyTicket.swift
│   ├── Payment
│   │   ├── Coupons.swift
│   │   ├── Payments.swift
│   │   └── Refund.swift
│   ├── Reviews
│   │   ├── EventInfoReviews.swift
│   │   └── MyReview.swift
│   └── Seats
│       ├── Seat.swift
│       └── Sections.swift
└── Preview Content
    └── Preview Assets.xcassets
```