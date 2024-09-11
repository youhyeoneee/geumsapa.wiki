
## 09.04

### 회의 전 
![image](https://github.com/user-attachments/assets/d495a11d-009e-4997-9ebb-8e812d122a58)

### 회의 후 
![image](https://github.com/user-attachments/assets/d45e8a53-aafb-493a-97e6-31a074bd9abe)

<변경 사항>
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


<변경 사항>
- `~~_timestamp` 를 `~~_at` 으로 컬럼명 변경

<br/>

`user` 테이블

- 원본 repository에 맞게 수정 
   - `email`, `full_name`, `phone_number`, `user_type` 컬럼 추가 

<br/>

`order_history` 테이블

- `seller`, `buyer` 컬럼 제거 -> `order_user` 컬럼 추가 

<br/>

## 09.06

### 세션 후

![금사파 ERD (2)](https://github.com/user-attachments/assets/5f113707-cdd3-44f5-a8b9-a39488da96fc)

<변경 사항>
- 서버별 DB 명시 (`auth.~~`, `resource.~~`)
- `order_history` -> `invoice` 로 테이블명 변경
- `item` -> `product`로 테이블명 변경
- 주식처럼 1번에 주문에 1번의 상품이어서, `order_item` 테이블 삭제
- 가격 변동 기록하기 위한 `product_price` 테이블 추가 

<br/>

`invoice` 테이블 
- `order_user` -> `order_user_id` 로 컬럼명 및 타입 변경 (jwt에서 가져온 user_id 사용 예정)
- `address` -> `delivery_address` 로 컬럼명 변경
- `product`,  `quantity` 컬럼 추가 (본래 `order_item` 테이블에 있었음)

<br/>

`product` 테이블 
- `purity` 컬럼 삭제
- `code` 컬럼 추가 (상품 고유 코드)


## 09.09

![금사파 ERD (6)](https://github.com/user-attachments/assets/e620c8f5-58ef-4bf8-a1d7-0d663b386a59)

<변경 사항>
- 테이블명 변경 `invoice` -> `orders `
- 테이블명 변경 `product` -> `products `
- 테이블명 변경 `product_price` -> `product_prices`

<br/>

`orders` 테이블 
- 컬럼명 변경 `product` -> `product_id` 

<br/>

`product_prices` 테이블
- 컬럼명 변경 `product` -> `product_id` 
- 컬럼명 변경 `price_per_0_01g` -> `price_per_centigramme`
