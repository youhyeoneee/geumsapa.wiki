
## 09.04

### 회의 전 
![image](https://github.com/user-attachments/assets/d495a11d-009e-4997-9ebb-8e812d122a58)

### 회의 후 
![image](https://github.com/user-attachments/assets/d45e8a53-aafb-493a-97e6-31a074bd9abe)

- 테이블명 변경 `order` -> `order_history `
- timestamp로 타입 통일 및 `~~_datetime` → `~~_timestamp` 로 컬럼명 변경

<br/>

`order_history` 테이블 

- `order_type`, `total_price` 컬럼 추가
- `order_user` 컬럼 제거 -> `seller`, `buyer` 컬럼 추가
- `order_number` 제약조건 unique 제거

<br/>

`order_item` 테이블
- 1번에 주문에 여러개의 품목 넣었을 경우 대비하여 다대다 테이블 `order_item` 추가
    - `quantity`, `price` > `order_item` 으로 이동

<br/>


## 09.05

### 회의 후 

![image](https://github.com/user-attachments/assets/66e32d2f-2eeb-455f-aa7f-284615d74f5d)


- `~~_timestamp` 를 `~~_at` 으로 컬럼명 변경

<br/>

`user` 테이블

- 원본 repository에 맞게 수정 
   - `email`, `full_name`, `phone_number`, `user_type` 컬럼 추가 

<br/>

`order` 테이블

- `seller`, `buyer` 컬럼 제거 -> `order_user` 컬럼 추가 

<br/>

