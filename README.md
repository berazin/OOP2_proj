# 은행 이체 및 금융상품 계산

Java 17 이상에서 실행되는 OOP 수업용 Swing 앱입니다. 샘플 계좌 간 이체와 정기예금·적금의 예상 수령액 계산을 시연할 수 있습니다. 계좌 잔액은 실행 중에 메모리에 저장되며 재시작하면 초기 금액으로 돌아갑니다.

## 시작하기

IDE에서 `src/main`를 소스 루트로 지정하고 `bank.BankApp`을 실행합니다. Windows PowerShell에서는 프로젝트 폴더에서 다음 명령을 실행할 수 있습니다.

```powershell
New-Item -ItemType Directory -Force out/main | Out-Null
$bankSources = (Get-ChildItem -Path src/main -Recurse -Filter *.java).FullName
javac --release 17 -encoding UTF-8 -d out/main $bankSources
if ($LASTEXITCODE -eq 0) { java -cp out/main bank.BankApp }
```

## 시연 순서

1. **계좌 이체**에서 홍길동 계좌의 100,000원 중 10,000원을 김지수 계좌로 이체하면 두 잔액이 90,000원과 60,000원이 됩니다.
2. 같은 방향으로 100,000원을 이체하면 잔액 부족 안내가 표시되고 두 잔액이 그대로 유지됩니다.
3. **상품 계산**에서 납입액 100,000원을 입력합니다. 연 3%, 12개월 기준으로 정기예금의 일시납 만기 예상액은 103,000원이고, 적금의 월 납입 만기 예상액은 1,219,500원입니다. 이자는 단리로 계산하고 최종 세전 이자는 원 단위로 반올림합니다.

## 구조

| 타입 | 역할 |
| --- | --- |
| `Account` | 잔액을 캡슐화하고 금액과 잔액을 검증하는 불변 객체 |
| `TransferService` | 이체를 검증하고 두 계좌의 출금·입금을 조정 |
| `AccountRepository` | 계좌 조회와 두 계좌의 원자적 갱신을 정의하는 인터페이스 |
| `InMemoryAccountRepository` | 양쪽 계좌의 새 잔액을 준비해 성공할 때만 함께 반영하는 메모리 구현 |
| `FinancialProduct` | 금리·기간과 공통 입력 검증을 제공하는 추상 클래스 |
| `Deposit`, `InstallmentSavings` | 공통 계산 계약을 따르고 각 상품의 계산식을 오버라이드 |
| `MainFrame`, `TransferPanel`, `ProductPanel` | 화면 전환, 입력 수집, 결과 표시 |

상품 화면은 모든 상품에 같은 `estimate()`를 호출합니다. 같은 입력·결과 계약을 따르는 상품을 추가할 때 화면의 계산 로직을 수정할 필요가 없습니다. 이체 서비스는 두 메서드만 가진 `AccountRepository`에 의존하고, `BankApp`이 메모리 구현을 주입합니다.
