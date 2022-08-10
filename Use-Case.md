# UseCase
필요한 정책이 추가적으로 생길 수 있습니다.

## Common
- [x] user는 회원가입을 통해 서비스에 가입할 수 있다.
- [ ] user는 회원탈퇴를 할 수 있다.
- [x] user는 로그인을 통해 서비스를 사용할 수 있다.
- [x] user는 로그아웃을 통해 서비스 사용을 종료할 수 있다.

## Member
- [x] Member는 자신의 회원정보를 수정할 수 있다.
- [ ] Member는 사는 지역을 설정할 수 있다.
### Coupon
- [ ] Member는 쿠폰을 포인트로 전환할 수 있다.
- [ ] Member는 유효기간이 지난 쿠폰은 사용할 수 없다.
- [ ] Member는 자신이 가진 쿠폰을 조회할 때 사용기간이 만료된 쿠폰을 조회할 수 없다.
### Ticket
- [x] Member는 티켓을 구매할 수 있다.
- [x] Member는 티켓내역을 조회할 수 있다.
### Payment
- [x] Member는 티켓을 구매할 수 있다.
- [x] Member는 결제내역을 조회할 수 있다.
- [ ] Member는 티켓을 구매할 때 포인트를 사용할 수 있다.
### CollectRequest
- [ ] Member는 티켓을 통해 수거요청을 할 수 있다.
- [ ] Member는 기타 요청사항을 입력할 수 있다.
- [ ] Member는 수거요청을 할 때 상세주소를 입력할 수 있다.
## Cleaner
- [ ] Cleaner는 Member의 수거 요청을 수락할 수 있다.
- [ ] Cleaner는 쓰레기를 수거한 후 수거사진을 찍을 수 있다.
- [ ] Cleaner는 쓰레기를 수거한 후 수거 완료 버튼을 누를 수 있다.

## ADMIN
- [x] Admin은 티켓을 등록할 수 있다.
- [ ] Admin은 쿠폰을 등록할 수 있다.